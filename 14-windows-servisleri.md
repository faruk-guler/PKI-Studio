# Modül 14: Windows Servisleri — RDP, WinRM, IPPS, S/MIME, EFS, Code Signing

## Hedef

Bu modülün sonunda:
- RDP listener'ına kurumsal CA sertifikası bağlanmasını (WMI/registry) ve geri alma kalıbını,
- WinRM'in HTTPS'e taşınmasını ve listener doğrulamasını,
- IPPS yazdırmanın sertifika gereksinimini,
- S/MIME ve code signing sertifikalarının doğru EKU ile üretimini ve kullanımını,
- EFS şifreleme/yedek/kurtarma döngüsünün vaka (boz-onar) üzerinden işleyişini

öğrenmiş olacaksın.

---

## Kavram

### 1. Servis-Sertifika Eşlemesi: Tek Kural, Altı Binding

Her serviste aynı üçlü aranır (Modül 09): **sertifika + private key + ad eşleşmesi**. Fark, bağlama mekanizmasındadır:

| Servis | Depo | Binding mekanizması | EKU | Port |
| :--- | :--- | :--- | :--- | :--- |
| RDP | `LocalMachine\My` | WMI `Win32_TSGeneralSetting.SSLCertificateSHA1Hash` | serverAuth | 3389 |
| WinRM HTTPS | `LocalMachine\My` | `winrm` listener (thumbprint) | serverAuth | 5986 |
| IPPS | `LocalMachine\My` | Print server IIS/HTTP.sys HTTPS binding | serverAuth | 443 |
| S/MIME | `CurrentUser\My` | E-posta istemcisi seçimi | secureEmail (`1.3.6.1.5.5.7.3.4`) | — |
| EFS | `CurrentUser\My` | Dosya sistemi otomatik kullanır | EFS (`1.3.6.1.4.1.311.10.3.4`) | — |
| Code signing | `CurrentUser\My` | `Set-AuthenticodeSignature` / `signtool` | codeSigning (`1.3.6.1.5.5.7.3.3`) | — |

### 2. RDP: Self-Signed'dan Kurumsal Sertifikaya

RDP varsayılan olarak self-signed sertifika üretir → istemcide "kimlik doğrulanamıyor" uyarısı (Modül 09 C sınıfı). Kurumsal sertifika `LocalMachine\My` deposunda olmalı ve thumbprint WMI'ye yazılmalıdır; depo dışı sertifikada **Invalid Parameter** hatası alınır.

- WMI yolu (güncel Learn, WS2025/Win11): `Get-WmiObject ... | Set-WmiInstance -Arguments @{SSLCertificateSHA1Hash="..."}`. Eski `wmic` yolu da belgelenmiştir.
- Registry alternatifi: `HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp` altında `SSLCertificateSHA1Hash` (**REG_BINARY**). RDP servisi NETWORK SERVICE hesabında çalıştığı için private key'e **NETWORK SERVICE Read** izni gerekir (Manage Private Keys).
- Sertifika CN/SAN'ı, istemcinin bağlandığı adla eşleşmelidir (Modül 09 B sınıfı).

### 3. WinRM: 5985'ten 5986'ya

WinRM HTTP (5985) varsayılan olarak Kerberos ile kimlik doğrular — parola ağda gitmez ama **veri şifrelenmez**. HTTPS (5986) listener'ı için: `LocalMachine\My` içinde CN/SAN'ı hostname ile eşleşen, **serverAuth** EKU'lu, süresi geçmemiş, iptal edilmemiş ve **self-signed olmayan** sertifika zorunludur. Uygun sertifika yoksa `0x80338115` hatası alınır.

- Yenileme tuzağı: listener thumbprint'e sabitlenir; CA sertifikası yenilendiğinde listener eski thumbprint'te kalırsa HTTPS erişimi kopar (Modül 07/18 yenileme checklist'ine "WinRM listener güncelle" maddesi eklenir).

### 4. IPPS: Yazdırma da TLS İster

IPP (`http://sunucu/printers`) yazdırma trafiği şifresizdir; **IPPS** aynı trafiği TLS üzerinden taşır (`https://sunucu/printers`). Windows print server'da Internet Printing özelliği kurulur ve HTTPS binding'i makine sertifikasıyla yapılır; istemci printer'ı `https://print01.lab.local/printers/...` URL'siyle ekler. Binding ayrıntıları sürüme göre değişebilir; Örnek 4'te doğrulama komutlarıyla teyit edilir.

### 5. S/MIME: İmza ve Şifreleme Farklı İşlerdir

- **İmza:** Gönderenin secureEmail sertifikası + private key'i ile mesaj imzalanır; alıcı gönderenin public anahtarıyla doğrular.
- **Şifreleme:** Mesaj, **alıcının** sertifikasına şifrelenir. Alıcının sertifikası gönderende yoksa şifreli mesaj gönderilemez — önce imzalı bir e-posta alışverişiyle sertifika değişimi yapılır.
- Sertifikada secureEmail EKU ve SAN'da e-posta adresi (RFC822) bulunmalıdır; yalnız CN yetmez.

### 6. EFS ve Code Signing

- **EFS:** Dosya başına FEK (File Encryption Key) üretilir, FEK kullanıcının EFS sertifikasıyla şifrelenir. Sertifika/anahtar kaybı = **veri kaybı**; bu yüzden (a) `cipher /x` ile sertifika+anahtar yedeği, (b) domain'de **Data Recovery Agent (DRA)** politikası zorunlu tasarım öğeleridir. EFS Recovery Agent şablonu KRA şablonundan farklıdır (Modül 13).
- **Code signing (Authenticode):** Betik/EXE imzalanır; dahili CA imzası yalnızca kuruma güvenen makinelerde doğrulanır (public güven/SmartScreen ayrı konudur — Modül 10). **RFC 3161 timestamp** imzaya zaman damgası gömer: sertifika süresi dolsa bile imza, damga anında geçerli olduğu için doğrulanmaya devam eder. Timestamp'siz imza, sertifika süresiyle birlikte ölür.

---

## Çözümlü örnekler

Örnekler `C:\lab\pki\14-win-servis\` dizini ve Modül 06'daki temsilî AD topolojisi (`SUBCA01`, `IIS01`, `PRINT01`, `CLIENT01`) varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Modül 06'nın CA'sı ve Modül 05'in depo/PFX bilgisi ön kabul edilir.

### Örnek 1: Sunucu Sertifikası Üretimi (SUBCA01 + IIS01)

Modül 06 CA'sında `Computer` şablonundan `LabServerAuth` çoğaltılır: serverAuth EKU, SAN desteği, Read/Enroll yalnızca örnek sunucu grubuna. `IIS01` üzerinde (Yönetici PowerShell) akış:

`server.inf`:
```ini
[NewRequest]
Subject = "CN=iis01.lab.local"
MachineKeySet = True
KeyLength = 2048
Exportable = True
RequestType = PKCS10

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "dns=iis01.lab.local&"
_continue_ = "dns=iis01&"

[RequestAttributes]
CertificateTemplate = LabServerAuth
```

```powershell
certreq -new server.inf server.req
certreq -submit -config "SUBCA01\PKI-Lab-Issuing-CA-01" server.req server.cer
certreq -accept server.cer
certutil -store My
```

**Beklenen (Örnek 1):** `My` deposunda `iis01.lab.local` sertifikası; `certutil -dump server.cer` SAN'da iki DNS ve EKU'da Server Authentication gösterir. Thumbprint kaydedilir (Örnek 2-3'te kullanılır).

### Örnek 2: RDP Binding (IIS01 — konsol üzerinden)

**1) Eski durumu kaydet (geri alma için):**
```powershell
$ts = Get-WmiObject -class Win32_TSGeneralSetting -Namespace root\cimv2\terminalservices
$ts.SSLCertificateSHA1Hash
```
Bu değer (veya boşsa "self-signed varsayılan" notu) tutanağa yazılır.

**2) Yeni sertifikayı bağla** (thumbprint'te boşluk/görünmez karakter olmamalı):
```powershell
Get-WmiObject -class "Win32_TSGeneralSetting" -Namespace root\cimv2\terminalservices |
  Set-WmiInstance -Arguments @{SSLCertificateSHA1Hash="<Örnek1-thumbprint>"}
```

**3) Doğrulama:** `CLIENT01`'den `mstsc /v:iis01.lab.local` ile bağlanılır.

> **Tahmin et:** Kök CA, CLIENT01'in Trusted Root deposunda değilse uyarı devam eder mi? (Modül 06 GPO dağıtımı.)

**Beklenen (Örnek 2):** Kök dağıtımı yapılmış istemcide sertifika uyarısı kaybolur; bağlantıda sertifika ayrıntıları `iis01.lab.local` ve issuer `PKI-Lab-Issuing-CA-01` gösterir.

**Geri alma:** Eski thumbprint aynı `Set-WmiInstance` kalıbıyla geri yazılır (veya boş değer → self-signed varsayılana dönüş). Binding hatasında RDP erişimi kesilebileceği için işlem konsol üzerinden yapılır.

### Örnek 3: WinRM HTTPS (IIS01)

```powershell
winrm quickconfig -transport:https
winrm enumerate winrm/config/listener
```

Belirli sertifikayı sabitlemek için açık listener (CMD sözdizimi; PowerShell'de `@{...}` tek tırnak içine alınır):
```powershell
winrm create 'winrm/config/Listener?Address=*+Transport=HTTPS' '@{Hostname="iis01.lab.local";CertificateThumbprint="<Örnek1-thumbprint>"}'
```

İstemci testi (`CLIENT01`, kök güveni dağıtılmış):
```powershell
Test-WSMan -ComputerName iis01.lab.local -UseSSL
```

**Beklenen (Örnek 3):** `enumerate` çıktısında `Transport = HTTPS`, `Port = 5986` ve doğru `CertificateThumbprint`; `Test-WSMan` yanıt döner. `0x80338115` alınırsa sertifika gereksinimlerini kontrol et (Kavram §3: ad eşleşmesi, serverAuth, self-signed olmaması).

**Geri alma:**
```powershell
winrm delete 'winrm/config/Listener?Address=*+Transport=HTTPS'
```
HTTP listener (5985) yerinde kalır; yönetim erişimi kesilmez.

### Örnek 4: IPPS Yazdırma (PRINT01)

> **Not:** Print rolü ayrı bir sunucuda (`PRINT01`) ya da aynı Windows sunucusunda (`IIS01`) kurulabilir. CA sunucusuna (`SUBCA01`) print rolü kurulmaz — rol ayrımı ilkesi (Modül 12).

**1) Rol keşfi ve kurulum** (özellik adı sürüme göre doğrulanır):
```powershell
Get-WindowsFeature *Print*
Install-WindowsFeature Print-Server -IncludeManagementTools
```
Internet Printing sunucu özelliğini listedeki adıyla ekle (ortam notu: özellik adı sürüme göre değişebilir; `Get-WindowsFeature` çıktısı esastır).

**2) Sertifika ve HTTPS binding:** `print01.lab.local` SAN'lı sunucu sertifikası Örnek 1 kalıbıyla üretilir (rol aynı sunucudaysa kendi adıyla, ör. `iis01.lab.local`); IIS Manager'da **Default Web Site** → Bindings → HTTPS (443) binding'ine bu sertifika seçilir (Modül 07 Senaryo B kalıbı). Internet Printing'in `/printers` sanal dizini bu site altında yaşar.

**3) Doğrulama (CLIENT01):** Tarayıcıda `https://print01.lab.local/printers` — kilit simgesi ve printer listesi. Printer ekleme URL'si `https://print01.lab.local/printers/<printer>/.printer` biçimindedir.

**Beklenen (Örnek 4):** Liste TLS uyarısı olmadan açılır. Binding ayrıntısı sürüm farklılığı gösterirse `netsh http show sslcert` ile HTTP.sys binding'ini incele.

### Örnek 5: S/MIME + Code Signing (CLIENT01)

**1) S/MIME:** `User` şablonundan `LabSecureEmail` çoğaltılır: secureEmail EKU, SAN'da e-posta (RFC822), Read/Enroll test kullanıcısında. Test kullanıcısıyla enroll edilir (certmgr.msc → Personal → Request New Certificate). Doğrulama:
```powershell
certutil -user -store My
```
**Beklenen:** EKU'da Secure Email; SAN'da `testuser@lab.local`. İmza/şifreleme akışı Kavram §5'teki gibi istemcide (Outlook/Thunderbird) prova edilir; şifreleme için önce imzalı posta ile alıcı sertifikası alınır.

**2) Code signing:** `Code Signing` şablonundan `LabCodeSigning` çoğaltılır, test kullanıcısına enroll edilir. Betik imzalanır:
```powershell
$cert = Get-ChildItem Cert:\CurrentUser\My\<code-signing-thumbprint>
Set-AuthenticodeSignature -FilePath .\test.ps1 -Certificate $cert
Get-AuthenticodeSignature .\test.ps1 | Format-List Status, SignerCertificate
```
**Beklenen:** `Status : Valid` (kök güveni olan makinede). Timestamp için halka açık bir TSA (`-TimestampServer`) gerekir; örnek ortamda TSA yoktur → imza sertifika süresiyle sınırlıdır (Kavram §6).

### Örnek 6: Vaka (boz-onar) — EFS Anahtar Kaybı ve Kurtarma (CLIENT01)

**1) Test dosyası şifrelenir ve yedeği alınır:**
```powershell
"lab gizli veri" > test.txt
cipher /e test.txt
cipher /c test.txt
cipher /x
```
**Beklenen:** `cipher /c` sertifikayı ve (varsa) recovery agent'ları listeler; `cipher /x` parola sorar ve EFS sertifika+anahtar yedeğini `.pfx` olarak dışa aktarır. Yedek dosyası `C:\lab\pki\14-win-servis\` altına taşınır.

**2) Bozuk durum — EFS sertifikası depodan silinir:**
```powershell
certutil -user -store My
certutil -user -delstore My "<EFS-sertifika-seri-numarası>"
```
Dosya açılmaya çalışıldığında → **erişim reddedilir** (anahtar yok).

> **Tahmin et:** Yedek alınmamış olsaydı bu noktadan dönüş var mıydı? DRA politikası neyi kurtarırdı?

**3) Onarım — yedekten geri yükleme:**
```powershell
certutil -user -importpfx C:\lab\pki\14-win-servis\<efs-yedek>.pfx
```
Dosya yeniden açılır. **Geri alma kuralı:** Bozuk durum yalnızca yedek doğrulandıktan sonra oluşturulur; yedek yoksa sertifika silinmez.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** `My` deposunda SAN'lı serverAuth sertifikası.
2. **Örnek 2:** RDP uyarısız bağlantı; eski thumbprint kayıt altında.
3. **Örnek 3:** HTTPS listener 5986 + doğru thumbprint; `Test-WSMan -UseSSL` başarılı.
4. **Örnek 4:** `https://print01.lab.local/printers` TLS uyarısız açılır.
5. **Örnek 5:** secureEmail EKU doğrulandı; `Get-AuthenticodeSignature` `Valid`.
6. **Örnek 6:** Şifreli dosya → sertifika silindi → erişim yok → PFX import → erişim var.

---

## Sık hatalar

- **RDP thumbprint'ini boşluklu/görünmez karakterli yapıştırmak:** MMC'den kopyalanan thumbprint'te görünmez ASCII karakter kalabilir; komut Invalid Parameter verir. Değeri komut satırında doğrula.
- **NETWORK SERVICE key iznini atlamak:** Registry yönteminde private key'e NETWORK SERVICE Read verilmezse RDP sertifikayı kullanamaz.
- **WinRM'de self-signed sertifika kullanmak:** HTTPS listener self-signed sertifikayı reddeder (`0x80338115`); kurumsal CA sertifikası zorunludur.
- **IPPS'i IPP sanmak:** `http://.../printers` şifresizdir; istemci URL'si `https` olmalı ve binding doğru sertifikaya bağlanmalıdır.
- **EFS yedeği almadan sertifika silmek:** Geri dönüşü olmayan veri kaybı; vaka sırası yedek → bozuk durum → onarım'dır.
- **Code signing'i public güven sanmak:** Dahili CA imzası yalnızca kuruma güvenen makinelerde geçerlidir; internet dağıtımı için public CA + itibar süreçleri gerekir (Modül 10).
- **Timestamp'siz imzayı uzun ömürlü sanmak:** Sertifika bitince imza doğrulaması düşer; üretim imzalarında TSA zorunludur.

Windows servislerinin sertifika tarafı bu modülle tamamlanır. Aynı disiplinin Linux karşılığı Modül 15'te (Linux Servisleri ve Güven Deposu) ele alınır: Nginx/Apache TLS, sistem güven deposu (`update-ca-certificates` / `update-ca-trust`) ve istemci tarafı doğrulama.

---

## Kaynaklar

- Microsoft Learn — *Remote Desktop listener certificate configurations* (WMI/registry, NETWORK SERVICE izni; güncelleme 2026-02-19): `https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/remote-desktop-listener-certificate-configurations`
- Microsoft Learn — *How to configure WINRM for HTTPS* (gereksinimler, `quickconfig -transport:https`, `0x80338115`): `https://learn.microsoft.com/en-us/troubleshoot/windows-client/system-management-components/configure-winrm-for-https`
- Microsoft Learn — *Installation and configuration for Windows Remote Management* (listener, 5985/5986): `https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management`
- Microsoft Learn — *cipher* (`/e /c /x` EFS komutları): `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cipher`
- Microsoft Learn — *Set-AuthenticodeSignature*: `https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-authenticodesignature`
- Microsoft Q&A — *How to Configure IPPS Printing on Windows Server 2022 Core* (binding yaklaşımı; topluluk içeriği — üretimde resmî belgelerle doğrulanır): `https://learn.microsoft.com/en-ie/answers/questions/5600523/how-to-configure-ipps-printing-on-windows-server-2`
