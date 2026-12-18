# Modül 08: İzleme, Güvenlik ve Savunma

## Giriş

CA ve sertifikaların **izlenmesini ve güvenliğini** anlatır: süre dolmasını önceden yakalamak, `certutil`'in saldırganlarca kötüye kullanımını tespit etmek ve AD CS'teki yaygın yanlış yapılandırmaları (ESC) denetlemek.

**Ne zaman bu modüle gelirsin:**
- Sertifika veya CRL süresinin dolmasından kesinti yaşamak istemiyorsan,
- AD CS'in güvenliğini denetliyorsan,
- SIEM'e hangi sertifika olaylarını göndereceğini belirliyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **LOLBin** | Sistemde zaten var olan ve saldırganların kötüye kullandığı araç (örn. `certutil.exe` ile dosya indirme) |
| **ESC1/4/6/8** | AD CS'te kimlik taklidine yol açan yaygın yanlış yapılandırma sınıfları |
| **`AuditFilter`** | CA'nın hangi olayları denetim günlüğüne yazacağını belirleyen ayar |
| **SIEM** | Olay günlüklerini toplayan ve analiz eden merkezi sistem |
| **CRL süre izleme** | Sertifika sağlam olsa bile CRL süresi dolarsa doğrulama bozulur; ikisi ayrı izlenir |

**Önkoşul:** Modül 05 ve 06.

---

## Hedef

Bu modülün sonunda:
- Sunucu sertifikaları ve CRL dosyaları için proaktif süre izleme kontrollerinin nasıl yazıldığını,
- Saldırganların `certutil.exe` aracını **LOLBin** (Living off the Land Binary) olarak nasıl kötüye kullandığını ve SIEM/Event Log üzerinden nasıl tespit edileceğini,
- AD CS ortamlarında sık görülen kritik yanlış yapılandırmaları (**ESC1**, **ESC4**, **ESC6**, **ESC8**) ve denetim yöntemlerini,
- CA denetim günlüklerini (`AuditFilter`) ve temel sıkılaştırma adımlarının uygulanmasını

öğrenmiş olacaksın.

---

## Kavram

### 1. İki Katmanlı İzleme: Sertifika + CRL
Sertifikaların son kullanma tarihini izlemek tek başına yeterli değildir. Bir CA'nın yayımladığı **CRL dosyasının süresi (`NextUpdate`)** dolarsa, yaprak sertifikanın süresi bitmemiş olsa bile istemciler iptal kontrolü yapamadığı için bağlantı kesilir.

Bu modüldeki komutlar ilkeyi gösterir. Üretimde tek tek betik yerine mevcut izleme sistemine (Zabbix, Nagios `check_ssl_cert`, PRTG, Prometheus `blackbox`/`ssl_exporter`) süre ve CRL `NextUpdate` kontrolü eklenir; uyarı eşiği otomasyon takvimiyle (Modül 18) uyumlu seçilir.

### 2. `certutil.exe` Neden LOLBin Olarak Kullanılır?
`certutil.exe` Microsoft imzalı yerleşik bir sistem aracıdır. Saldırganlar ek araç indirmeden şu amaçlarla kötüye kullanır:
- `-urlcache` veya `-verifyctl` ile uzaktan zararlı dosya indirmek,
- `-encode` / `-decode` (Base64) veya `-encodehex` / `-decodehex` ile zararlı yükleri gizlemek.

### 3. Kritik AD CS Saldırı Yüzeyleri (ESC Özeti)

| Kod | Yanlış Yapılandırma | Risk |
| :--- | :--- | :--- |
| **ESC1** | Şablonda `EnrolleeSuppliesSubject` açık + düşük yetkili gruba `Enroll` izni + `ClientAuth` EKU | Standart bir kullanıcı kendini Domain Admin gibi gösteren SAN yazıp sertifika alabilir |
| **ESC4** | Düşük yetkili kullanıcıların şablon üzerinde `Write` / `WriteDacl` yetkisi olması | Saldırgan şablon ayarlarını değiştirip ESC1'e çevirebilir |
| **ESC6** | CA genelinde `EDITF_ATTRIBUTESUBJECTALTNAME2` bayrağının açık olması | Herhangi bir şablondan talep gönderilirken rastgele SAN enjekte edilebilir |
| **ESC8** | HTTP üzerinden AD CS Web Enrollment (`/certsrv`) veya EPA'sız HTTPS açık olması | NTLM Relay ile DC/sunucu kimliği CA'ya aktarılıp sertifika alınabilir |

> **Kapsam notu:** Tablo özettir; ESC2, ESC3, ESC5, ESC7, ESC9/10 (zayıf eşleme, Modül 13'teki KB5014754 ile ilişkili), ESC11 (RPC enrollment'ta şifreleme zorunluluğu kapalı) gibi başka sınıflar da vardır. AD CS'i toplu denetlemek için savunma amaçlı Locksmith (PowerShell Gallery) veya PSPKIAudit gibi araçlar kullanılır; bu modüldeki kontroller yalnızca başlangıç noktasıdır.

---

## Çözümlü örnekler

Örnekler izole test ortamı (`C:\lab\pki\08-guvenlik\` ve temsilî DC/SubCA) varsayımıyla yazılmıştır; komutlar referans niteliğindedir.

### Örnek 1: Sertifika ve CRL Süre İzleme Komutları

**Windows yerel makinede 30 gün içinde dolacak sertifikaları listele (PowerShell):**
```powershell
Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.NotAfter -lt (Get-Date).AddDays(30) } |
  Select-Object Subject, Thumbprint, NotAfter
```

**Uzak TLS portunu OpenSSL ile kontrol et (30 gün = `2592000` saniye; izleme betiklerinde çıkış kodu `0` = sorun yok, `1` = yakında doluyor/dolmuş **veya** bağlantı/okuma hatası; ikisi ayırt edilemez, bu yüzden üretim betiğinde önce sertifikanın alınıp alınmadığını ayrıca denetle, bkz. Modül 24):**
```bash
openssl s_client -connect app01.lab.local:443 -servername app01.lab.local </dev/null 2>/dev/null | \
  openssl x509 -noout -enddate -checkend 2592000
echo "Cikis kodu: $?"
```

**Issuing CA (`SUBCA01`) üzerinde son verilen sertifikaları ve CRL geçerlilik süresini kontrol et (ortam notu: tarih/filtre biçimi yerel ayarlara göre değişebilir):**
```cmd
certutil -view -restrict "Disposition=20" -out "RequestID,CommonName,NotAfter,CertificateTemplate"
```
```bash
openssl crl -in /lab/pki/04-ca/inter-ca/crl/inter-ca.crl -noout -lastupdate -nextupdate
```

### Örnek 2: `certutil` LOLBin Davranışını ve Günlük İzini İncele

Zararsız bir test metni üzerinde encode/decode çalıştırıldığında komut satırı günlüklerinin nasıl oluştuğu görülür:
```powershell
"PKI Savunma Lab" | Out-File -FilePath C:\lab\pki\08-guvenlik\test.txt -Encoding ascii
certutil -encode C:\lab\pki\08-guvenlik\test.txt C:\lab\pki\08-guvenlik\test.b64
certutil -decode C:\lab\pki\08-guvenlik\test.b64 C:\lab\pki\08-guvenlik\test-out.txt
```

**Mavi Takım (Blue Team) Tespit Kuralları:**
1. GPO üzerinden **Audit Process Creation** ve **Include command line in process creation events** ayarlarını aç (Event ID **4688**; Sysmon varsa **Event ID 1**, ağ bağlantısı için **Event ID 3**).
2. Security günlüğünde `certutil` komut satırlarını tara:
```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} -MaxEvents 50 |
  Where-Object { $_.Message -match 'certutil' } |
  Select-Object TimeCreated, Message
```
3. SIEM alarmı için yüksek öncelikli `certutil.exe` parametreleri: `-urlcache`, `-verifyctl`, `-split`, `-decode`, `-decodehex` ile birlikte `http://` veya `https://` kullanımı (normal CRL/AIA indirmeleri `certutil.exe` prosesiyle değil, CryptoAPI/svchost üzerinden yapılır!).

### Örnek 3: AD CS Güvenlik Denetimi (ESC1 / ESC6 / ESC8)

**1) CA `EditFlags` kontrolü (ESC6):**
`SUBCA01` üzerinde çalıştır ve çıktıda `EDITF_ATTRIBUTESUBJECTALTNAME2` olup olmadığına bak:
```cmd
certutil -getreg policy\EditFlags
```
Eğer `EDITF_ATTRIBUTESUBJECTALTNAME2` etkinse kaldırılır ve servis yeniden başlatılır:
```cmd
certutil -setreg policy\EditFlags -EDITF_ATTRIBUTESUBJECTALTNAME2
net stop certsvc && net start certsvc
```
*(PowerShell'de `;` ile ayır: `Restart-Service certsvc`.)*

**2) `EnrolleeSuppliesSubject` açık şablonları listele (ESC1 adayları):**
Domain üyesi makinede `ActiveDirectory` modülü ile kontrol et (şablonların `Security` ACL'lerinde kimlerin `Enroll` hakkına sahip olduğu ayrıca `certtmpl.msc` veya `Get-Acl` ile incelenmelidir):
```powershell
Import-Module ActiveDirectory
$configNC = (Get-ADRootDSE).configurationNamingContext
Get-ADObject -SearchBase "CN=Certificate Templates,CN=Public Key Services,CN=Services,$configNC" `
  -Filter * -Properties "msPKI-Certificate-Name-Flag","pKIExtendedKeyUsage" |
  Where-Object { $_."msPKI-Certificate-Name-Flag" -band 1 } |
  Select-Object Name, "msPKI-Certificate-Name-Flag", "pKIExtendedKeyUsage"
```
*(Bayrak `1` (`CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT`) aktif olan bir şablonda aynı anda `Client Authentication (1.3.6.1.5.5.7.3.2)` varsa ve düşük yetkili gruplar `Enroll` yapabiliyorsa kritik ESC1 riski vardır.)*

**3) Web Enrollment kontrolü (ESC8):**
`SUBCA01` üzerinde `ADCS-Web-Enrollment` kurulu mu kontrol et:
```powershell
Get-WindowsFeature ADCS-Web-Enrollment
```
*(Kullanılmıyorsa kaldır: `Uninstall-WindowsFeature ADCS-Web-Enrollment`. Kullanılması zorunluysa yalnızca HTTPS + **Extended Protection for Authentication (EPA)** ile sınırla.)*

### Örnek 4: AD CS Denetim Günlüklerini (Audit Logging) Aktif Et

`SUBCA01` üzerinde hem Windows güvenlik ilkesini hem AD CS `AuditFilter` değerini aç (Türkçe/farklı dildeki Windows'ta kategori adı yerine GUID `{0CCE9221-69AE-11D9-BED3-505054503030}` kullanmak dil bağımsızdır; GUID, MS-GPAC belgesinde Certification Services alt kategorisi olarak tanımlıdır):
```cmd
auditpol /set /subcategory:"{0CCE9221-69AE-11D9-BED3-505054503030}" /success:enable /failure:enable
certutil -setreg CA\AuditFilter 127
```
PowerShell'de CA servisini yeniden başlat:
```powershell
Restart-Service certsvc
```

---

## Beklenen çıktı (toplu özet)

1. **`openssl x509 -checkend 2592000` (`Örnek 1`)**: Sertifika 30 günden uzun süre geçerliyse çıkış kodu `0` (`Certificate will not expire`), 30 gün içindeyse çıkış kodu `1` (`Certificate will expire`) olur.
2. **`certutil -getreg policy\EditFlags` (`Örnek 3`)**: Güvenli bir CA'da `EDITF_ATTRIBUTESUBJECTALTNAME2` ifadesinin **bulunmaması** (veya başında `-` ile devre dışı olması) gerekir.
3. **`AuditFilter 127` sonrası (`Örnek 4`)**: Güvenlik günlüğünde sertifika talebi/onayı sırasında Event ID `4886` (talep alındı) ve `4887` (sertifika verildi) kayıtları oluşmaya başlar.

---

## Sık hatalar

- **`AuditFilter` açıp `auditpol` açmamak (veya tersi):** AD CS yalnızca hem `CA\AuditFilter` kayıt defteri ayarı hem de Windows `Certification Services` denetim ilkesi birlikte açık olduğunda `4886/4887` olaylarını yazar.
- **`-checkend` birimini gün sanmak:** `openssl x509 -checkend` değeri **saniye** cinsindendir (`30` yazarsan 30 gün değil 30 saniye kontrol edilir).
- **Web Server şablonunda `EnrolleeSuppliesSubject` ile `ClientAuth` bırakmak:** Web sunucular için manuel SAN girilen bir şablonda yanlışlıkla `Client Authentication` EKU'su bırakılır ve tüm kullanıcılara `Enroll` yetkisi verilirse farkında olmadan ESC1 açılmış olur.
- **Offline Root CA veya Issuing CA yedeğini almamak:** CA veritabanı ve private key yedeği (`certutil -backupDB` / `-backupKey`) olmadan donanım kaybında PKI kurtarılamaz.

İzleme ve savunma katmanı bu modülle tamamlanır: süre/CRL kontrolleri, LOLBin tespiti, ESC denetimi ve CA denetim günlükleri. Modül 09'da (Teşhis Ağacı) önceki modüllerin tüm doğrulama komutları tek bir karar ağacında birleşir: kanıt topla → beş kontrol → sınıf → onar.

---

## Kaynaklar

- Microsoft Learn — *certutil (`-getreg`, `-setreg`, `-view`)*: `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil`
- Microsoft Learn — *auditpol*: `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol`
- Microsoft Learn — *Security auditing overview*: `https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/security-auditing-overview`
- Microsoft Open Specifications — *MS-GPAC: Subcategory and SubcategoryGUID* (Certification Services GUID): `https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpac/77878370-0712-47cd-997d-b07053429f6d`
- SpecterOps — *Certified Pre-Owned: Abusing Active Directory Certificate Services (ESC sınıflandırması)*: `https://posts.specterops.io/certified-pre-owned-d95910965cd2`
