# Modül 13: AD CS Yaşam Döngüsü — Yedek, Yenileme, Migration, Key Archival, KB5014754

## Giriş

Çalışan bir **AD CS ortamının yaşam döngüsünü** anlatır: yedekleme ve geri yükleme, CA sertifikasının yenilenmesi, sunucu taşıma, anahtar arşivleme ve Windows'un yeni güçlü eşleme kuralı.

**Ne zaman bu modüle gelirsin:**
- CA sertifikasının süresi yaklaşıyorsa,
- CA'yı yeni sunucuya taşıyacaksan,
- KB5014754 sonrası sertifikayla giriş sorunları yaşıyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **`Backup-CARoleService`** | CA veritabanı ve anahtarını yedekleyen PowerShell komutu |
| **`ReuseKeys`** | CA sertifikası yenilenirken aynı anahtar çiftinin kullanılması |
| **Migration** | CA'nın yeni bir sunucuya taşınması |
| **KRA / key archival** | Kullanıcı özel anahtarının CA'da saklanıp gerektiğinde kurtarılması |
| **KB5014754** | Sertifika ile AD hesabı eşlemesini sıkılaştıran Microsoft güncellemesi |
| **Güçlü eşleme** | Sertifikadaki SID uzantısı veya açık eşleme ile hesaba bağlama |

**Önkoşul:** Modül 05 ve 06.

---

## Hedef

Bu modülün sonunda:
- CA'nın `certutil` ve `Backup-CARoleService` ile yedeklenmesini ve geri yükleme akışını,
- Issuing CA sertifikasının `ReuseKeys` ile yenilenmesini ve yeni CA sertifikasının AIA/AD'ye yayınlanmasını,
- Migration checklist'inin doğru sırasını,
- KRA rol ayrımıyla key archival/recovery akışını,
- KB5014754 güçlü eşleme kurallarını ve zayıf eşlemelerin tespitini

öğrenmiş olacaksın.

---

## Kavram

### 1. CA Yaşam Döngüsü ve Yedek Bileşenleri

```text
Kurulum (Modül 06) → İşletim (issuance/iptal/CRL) → Yenileme (CA cert)
      → Migration (sunucu değişimi) → Emeklilik (arşiv + iptal + güven kaldırma)
```

Yedek üç bileşeni kapsamalıdır:

| Bileşen | İçerik | Araç |
| :--- | :--- | :--- |
| CA veritabanı | Issuance kayıtları, iptal durumu, arşivlenmiş anahtarlar (`*.edb`, loglar) | `certutil -backupdb` |
| CA anahtarı + sertifikası | `CAName.p12` (parola korumalı) | `certutil -backupkey` |
| Konfigürasyon | Şablon listesi, CA ayarları, `CAPolicy.inf` | `certutil -catemplates`, kayıt/doküman |

- PowerShell karşılığı: `Backup-CARoleService -Path <dizin> -Password <SecureString>` veritabanı + anahtarı birlikte yedekler; `.p12` ve veritabanı klasörü üretir.
- Yedek parolası **ayrı kanaldan** saklanır (Modül 12 kuralı). Geri yükleme yılda en az bir kez **izole kurtarma sisteminde** test edilir; üretim CA'sının üzerine denenmez.
- Anahtar HSM'deyse yedek HSM prosedürüyle alınır; import sonrası anahtar ilişkisi `certutil -repairstore My "{SerialNumber}"` ile onarılır.

### 2. CA Sertifika Yenileme: İki Yol

| Komut | Anahtar | Sonuç |
| :--- | :--- | :--- |
| `certutil -renewCert` | **Yeni** anahtar çifti | Yeni CA kimliği; eski sertifikalar eski anahtarla doğrulanmaya devam eder, yeni issuance yeni anahtarla |
| `certutil -renewCert ReuseKeys` | **Mevcut** anahtar | Aynı anahtar, yeni süre/seri; zincir anahtarı değişmez |

- **Issuing CA** yenilemesinde her iki yol da kullanılır; yeni anahtar uzun vadede daha sağlıklıdır (anahtar ömrü sınırlama ilkesi). Örneklerde az etkili olduğu için `ReuseKeys` seçilir.
- **Subordinate (Issuing) CA'da sertifikayı üst CA imzalar:** `certutil -renewCert` yeni sertifikayı kendisi üretmez, bir yenileme isteği (`.req`) üretir. Bu istek offline Root'a taşınıp imzalatılır (Modül 06 Örnek 4 akışı: `certreq -submit` → `certutil -resubmit` → `certreq -retrieve`) ve `certutil -installcert` ile kurulur. Yalnızca self-signed Root yenilemesinde sertifika doğrudan üretilir. Bu yüzden Issuing CA yenilemesi, Root'un açılacağı bir bakım penceresi ve geçerli Root CRL'i ister.
- **Root CA** yenilemesi bir **key ceremony**'dir (Modül 12): offline açılış, tanık, tutanak; yeni root sertifikası tüm güven noktalarına dağıtılmalıdır. Root CRL süresi de takvimlenir (Modül 06: 1 yıl).
- Yenileme sonrası zorunlu yayınlar: yeni CA sertifikası AD'ye (`certutil -f -dspublish`) ve AIA/CDP noktasına; yeni CRL (`certutil -CRL`). İstemciler yeni CA sertifikasını AIA'dan indirene kadar zincir kurulumu eski sertifikayla devam eder.

### 3. Migration Checklist'i (Sunucu Değişimi)

Tam prosedür Microsoft Learn "Migrate a Certification Authority" belgesindedir; sıra:

1. Kaynak CA'da şablon listesini kaydet: `certutil -catemplates > catemplates.txt`.
2. Yedek al: `certutil -backupdb` + `certutil -backupkey` (parola etkileşimli); dosyaları hedefin erişeceği yere taşı.
3. Kaynak CA'da issuance'ı durdur: `net stop certsvc` (yedekle kesim arası yeni sertifika üretilmesin).
4. Hedef sunucuda AD CS rolünü **aynı CA adı** ile kur; anahtar/sertifika importunda yedek parolasını kullan.
5. Veritabanını geri yükle: `net stop certsvc` → `certutil -f -restoredb "<yedek dizini>"` → `net start certsvc`.
6. Şablonları yeniden ata: `certutil -setcatemplates +<liste>`.
7. Sunucu adı değiştiyse: AIA/CDP container izinleri, DNS kayıtları ve `certutil -CRL` + `dspublish` ile CRL yayınını doğrula.
8. HSM kullanılıyorsa `certutil -repairstore My "{SerialNumber}"`.
9. Doğrulama: `certutil -ping`, test issuance, istemcide zincir doğrulama; sonra kaynak CA emekliliği.

### 4. Key Archival ve Recovery (KRA)

Key archival, **şifreleme** private anahtarının CA'da korumalı kopyasını tutma (escrow) işlevidir: anahtar kaybolursa şifreli kurumsal veri kurtarılamaz olur. İmza anahtarları arşivlenmez — kayıp imza anahtarı mevcut imzaların doğrulanmasını engellemez, arşivlemek gereksiz escrow riski yaratır.

- Akış: istemci anahtarı CA exchange sertifikasına şifreler → CA, her **KRA** public anahtarıyla yeniden şifreleyip veritabanında saklar. Birden çok KRA = kurtarma sürekliliği (kriptografik quorum değildir; tek KRA anahtarı yeter).
- **Görev ayrımı** (Modül 12 rolleri): Certificate Manager şifreli blob'u **alır** (`certutil -GetKey`), çözemez; KRA **çözer** (`certutil -RecoverKey`), alamaz. Blob KRA'ya denetlenebilir kanaldan gider; PFX parolası ayrı kanaldan.
- Arşivli talep **CMC** olmak zorundadır (`RequestType = CMC` + `PrivateKeyArchive = TRUE`); düz PKCS#10 anahtar taşıyamaz. Arşiv, yapılandırmadan **önce** issued sertifikalara geriye dönük işlemez.
- KRA sertifikası autoenrollment ile verilmez; manuel, onaylı issuance. `certutil -exportPFX` arşiv kurtarmanın yerine geçmez (yerel depodaki anahtarı dışa aktarır).

### 5. KB5014754: Güçlü Sertifika Eşlemesi

CVE-2022-34691/26931/26923: sertifika tabanlı kimlik doğrulamada makine adı sonundaki `$` ve UPN/sAMAccountName çakışmaları taklit (spoofing) imkânı veriyordu. Çözüm: KDC artık **güçlü eşleme** veya **SID uzantısı** ister.

| Eşleme (`altSecurityIdentities`) | Tür |
| :--- | :--- |
| `X509IssuerSubject`, `X509SubjectOnly`, `X509RFC822` | **Zayıf** (yeniden kullanılabilir ad/e-posta tabanlı) |
| `X509IssuerSerialNumber` (önerilen), `X509SKI`, `X509SHA1PublicKey` | **Güçlü** |

- Enterprise CA'lar Mayıs 2022 güncellemesinden sonra online şablonlardan verilen sertifikalara **SID uzantısını** (OID `1.3.6.1.4.1.311.25.2`) otomatik ekler. Microsoft dışı CA'lar bu korumayı sağlamaz; güçlü manuel eşleme gerekir.
- Zaman çizelgesi (resmî KB):

| Tarih | Değişiklik |
| :--- | :--- |
| 10 May 2022 | İlk güncelleme: Compatibility mode + denetim olayları |
| 11 Nis 2023 | Disabled mode kaldırıldı |
| 11 Şub 2025 | **Full Enforcement varsayılan**; güçlü eşleyemeyen sertifika reddedilir |
| 9 Eyl 2025 | `StrongCertificateBindingEnforcement` registry anahtarı **artık desteklenmiyor**; Compatibility'ye dönüş kapandı |

- Bugün (2026 itibarıyla) DC'ler Full Enforcement'tadır; eski belgelerdeki registry "çözümleri" **uygulanmaz**. Schannel tarafında zayıf eşleme yöntemleri varsayılan olarak kapalıdır (`CertificateMappingMethods` varsayılanı `0x1F` → `0x18`).
- Manuel güçlü eşleme örneği (KB'deki sözdizimi; Issuer/Subject **ters** sırada, seri numarası **bayt bayt** ters çevrilir):

```powershell
Set-ADUser 'DomainUser' -replace @{altSecurityIdentities="X509:<I>DC=local,DC=lab,CN=PKI-Lab-Issuing-CA-01<SR>1200000000AC11000000002B"}
```

---

## Çözümlü örnekler

Örnekler `C:\lab\pki\13-adcs-yasam\` dizini ve Modül 06 topolojisi (`SUBCA01` üzerinde Enterprise Issuing CA, yönetici PowerShell) varsayımıyla yazılmıştır; komutlar referans niteliğindedir.

### Örnek 1: CA Envanteri ve Sağlık Kontrolü (SUBCA01)

```powershell
certutil -ping -config "SUBCA01\PKI-Lab-Issuing-CA-01"
certutil -catemplates > catemplates.txt
certutil -store My
```

**Beklenen (Örnek 1):** `-ping` `... is alive` benzeri başarı döner; `catemplates.txt` Modül 06'da yayınlanan şablonları listeler; `My` deposunda `PKI-Lab-Issuing-CA-01` CA sertifikası görünür. CA sertifika süresi not edilir — yenileme takvimi bu tarihten sürülür.

### Örnek 2: Yedek ve Dosya Doğrulama (SUBCA01)

```powershell
certutil -backupdb C:\lab\pki\13-adcs-yasam\backup
certutil -backupkey C:\lab\pki\13-adcs-yasam\backup
```

> **Tahmin et:** İkinci komut ne sorar? Parola nereye yazılır?

**Beklenen (Örnek 2):** `-backupkey` parola ister (etkileşimli girilir, komut satırına yazılmaz). `backup\` içinde `PKI-Lab-Issuing-CA-01.p12` ve veritabanı dosyaları (`certbkxp.dat`, `edb*.log`, `*.edb`) oluşur. Parola ayrı kanalda saklanır kuralı tutanağa yazılır.

PowerShell alternatifi (tek komut, aynı kapsam):
```powershell
$pw = Read-Host -AsSecureString "Yedek parolası"
Backup-CARoleService -Path C:\lab\pki\13-adcs-yasam\backup-ps -Password $pw
```

Geri yükleme **izole kurtarma sisteminde** yapılır (üretim CA'sına değil): `net stop certsvc` → `certutil -f -restoredb "<yedek dizini>"` → `net start certsvc`. Gerçek uygulamada restore denemesi snapshot + geri alma ile yapılır.

### Örnek 3: Issuing CA Yenileme Provası (SUBCA01 — snapshot zorunlu)

> **Risk:** CA sertifikası değişir; AD/AIA yayını yapılmazsa istemciler zincir kuramaz. **Geri alma:** işlem öncesi snapshot'a dönmek. Snapshot yoksa bu işlem uygulanmaz.

**1) Yenile (mevcut anahtarla) ve Root'a imzalat:**
```powershell
certutil -renewCert ReuseKeys          # SUBCA01: yenileme isteği (.req) üretir, komutun bildirdiği dosya adını not et
# .req dosyası ROOTCA01'e taşınır; orada Modül 06 Örnek 4'teki gibi:
#   certreq -submit <istek.req>  →  certutil -resubmit <RequestId>  →  certreq -retrieve <RequestId> <yeni.crt>
# Yeni .crt SUBCA01'e getirilir:
certutil -installcert C:\lab\pki\13-adcs-yasam\subca01-yeni.crt
net stop certsvc; net start certsvc
```

**2) Yeni CA sertifikasını bul ve AD'ye yayınla:**
```powershell
dir C:\Windows\System32\CertSrv\CertEnroll\*.crt
certutil -f -dspublish "C:\Windows\System32\CertSrv\CertEnroll\<yeni CA sertifika dosyası>" SubCA
```
*(`SubCA` hedefi, CA sertifikasını AD'deki CA nesnesine yayınlar; smartcard logon için ayrıca `NTAuthCA` deposu gerekir — Modül 06.)*

**3) CRL üret ve Modül 06'nın IIS yayın klasörüne kopyala:**
```powershell
certutil -CRL
Copy-Item C:\Windows\System32\CertSrv\CertEnroll\PKI-Lab-Issuing-CA-01*.crl C:\inetpub\wwwroot\certdata\
```

**4) Doğrula:**
```powershell
certutil -ping -config "SUBCA01\PKI-Lab-Issuing-CA-01"
certutil -store My
```

**Beklenen (Örnek 3):** `My` deposunda aynı anahtara sahip, `notAfter`'ı ileri taşınmış yeni CA sertifikası; `-ping` başarılı; `certdata` altında güncel CRL. İstemcide zincir doğrulaması Modül 05'teki `certutil -verify -urlfetch` kalıbıyla yapılır.

**Geri alma:** Snapshot'a dön (CA sertifikası, AD yayını ve CRL eski haline döner). Snapshot'sız ortamda yenileme **geri alınamaz** kabul edilir; bu yüzden ön koşul nettir.

### Örnek 4: Key Archival / Recovery Örneği (KRA rol ayrımıyla)

Pilot: test kullanıcısı + şifreleme şablonu; üretim verisi kullanılmaz.

**1) KRA hazırlığı (CA Administrator + Certificate Manager):** `certtmpl.msc` → **Key Recovery Agent** şablonunu çoğalt (ör. `Lab Key Recovery Agent`); Read/Enroll yalnızca KRA grubuna; CA'da Recovery Agents yapılandırmasına KRA sertifikasını ekle. Learn'in *Configure AD CS key archival and key recovery* belgesi WS2025 için konsol Recovery Agents prosedürü yayımlamadığını açıkça belirtir; yapılandırma hedef ortamda doğrulanır ve durum komutla kaydedilir:
```powershell
certutil -config "SUBCA01\PKI-Lab-Issuing-CA-01" -CAInfo kracount
certutil -config "SUBCA01\PKI-Lab-Issuing-CA-01" -CAInfo kra
```
**Beklenen:** `kracount` en az 1; `kra` yapılandırılmış KRA sertifikasını gösterir.

**2) Arşivli şablon + CMC talebi (test kullanıcısı bağlamında):** Şifreleme şablonunu çoğalt (ör. `LabEncryptionArchive`), "Archive subject's encryption private key" etkinleştir, yalnız pilot gruba aç. `KeyArchival.inf`:
```ini
[NewRequest]
Subject = "CN=Key archival pilot user"
RequestType = CMC
PrivateKeyArchive = TRUE

[RequestAttributes]
CertificateTemplate = LabEncryptionArchive
```
```powershell
certreq -new KeyArchival.inf KeyArchival.req
certutil -dump KeyArchival.req
certreq -submit -config "SUBCA01\PKI-Lab-Issuing-CA-01" KeyArchival.req KeyArchival.cer
certreq -accept KeyArchival.cer
```
**Beklenen:** `-dump` çıktısında CMC yapısı görünür; talep onaylanır ve sertifika kabul edilir. Sertifikanın seri numarası/thumbprint'i kayda geçer.

**3) Alma (Certificate Manager — çözemez):**
```powershell
certutil -config "SUBCA01\PKI-Lab-Issuing-CA-01" -GetKey "pilotuser@lab.local" ".\Recovery\Case-1042.rec"
```
**Beklenen:** Şifreli PKCS#7 blob (`.rec`; dosya adı certutil'in ürettiği adla değişebilir — komutun bildirdiği adı kullan). Blob genel dosya paylaşımına konmaz.

**4) Çözme (KRA — ayrı hesap/makine):**
```powershell
certutil -RecoverKey ".\Recovery\<üretilen-ad>.rec" ".\Recovery\Case-1042.pfx"
```
**Beklenen:** PFX parolası etkileşimli sorulur; kurtarılan anahtar yalnızca hedef test kullanıcısının bağlamına import edilir ve test verisi çözülür. Geçici `.rec`/`.pfx` dosyaları veri imha standardına göre silinir; denetim kaydı kalır.

### Örnek 5: KB5014754 Denetimi (DC01/SUBCA01)

**1) SID uzantısı denetimi (issued bir kullanıcı sertifikasında):**
```powershell
certutil -dump C:\lab\pki\13-adcs-yasam\KeyArchival.cer | findstr /i "1.3.6.1.4.1.311.25.2"
```
**Beklenen:** Enterprise CA + güncel DC/CA güncellemeleriyle uzantı görünür. Görünmüyorsa sertifika eski ya da şablon `msPKI-Enrollment-Flag +0x00080000` ile muaf tutulmuş olabilir (KB'deki istisna komutu `certutil -dstemplate` — korumayı kaldırır, önerilmez).

**2) Zayıf eşleme envanteri (DC01, RSAT):**
```powershell
Get-ADUser -Filter * -Properties altSecurityIdentities |
  Where-Object { $_.altSecurityIdentities -match 'X509:(<I>.*<S>|<S>|<RFC822>)' } |
  Select-Object Name, altSecurityIdentities
```
**Beklenen:** Full Enforcement'ta bu eşlemeler tek başına kimlik doğrulatmaz; liste, yeniden issuance veya güçlü eşleme iş planının girdisidir.

**3) Sorun giderme:** Kullanıcı sertifikası, AD hesabından **önce** issued edilmiş ve SID uzantısı yok. Belirti: Kerberos kimlik doğrulama reddi; DC System logunda `Kdcsvc` kaynağından olay (KB SSS: Event ID 39; eski sürümlerde 41) ve `Security-Kerberos\Operational` logunda ilgili kayıt. Teşhis: eşleme türü + sertifika/hesap tarih sırası. Onarım: sertifika SID uzantısıyla yeniden üretilir **veya** `X509IssuerSerialNumber` güçlü eşlemesi eklenir (Kavram §5; seri bayt sırası kuralına dikkat). **Geri alma yok:** Compatibility'ye dönüş registry anahtarı 9 Eyl 2025'ten beri desteklenmiyor — tek yol düzeltmektir.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** `-ping` canlı, `catemplates.txt` dolu, `My` deposunda CA sertifikası.
2. **Örnek 2:** `backup\` içinde `.p12` + `edb` dosyaları; parola etkileşimli alındı.
3. **Örnek 3:** Yeni CA sertifikası (ReuseKeys), `dspublish` + CRL yayını, `-ping` başarılı; geri alma = snapshot.
4. **Örnek 4:** `kracount >= 1`, CMC talebi, `.rec` blob (Manager) → `.pfx` (KRA), test verisi çözüldü.
5. **Örnek 5:** SID uzantısı doğrulandı; zayıf eşleme envanteri çıktı.

---

## Sık hatalar

- **Yedek parolasını yedekle aynı yerde saklamak:** `.p12` + parola aynı kasada = şifresiz anahtar (Modül 12 kuralı).
- **Geri yükleme testini üretim CA'sında yapmak:** Restore provası izole kurtarma sisteminde yapılır; üretim üzerine denenmez.
- **Yenileme sonrası yayını unutmak:** Yeni CA sertifikası `dspublish`/AIA'ya, CRL yayın noktasına konmazsa istemciler zincir kuramaz (Modül 09 C sınıfı).
- **KRA'yı autoenrollment'a açmak:** KRA issuance manuel ve onaylı olmalıdır; otomatik KRA dağıtımı escrow yüzeyini genişletir.
- **PKCS#10 ile arşiv beklemek:** `PrivateKeyArchive = TRUE` yalnızca `RequestType = CMC` ile çalışır; ayrıca arşiv geriye dönük işlemez.
- **KB5014754 registry "çözümü" uygulamak:** `StrongCertificateBindingEnforcement` 9 Eyl 2025 güncellemesinden sonra desteklenmez; eski blog'lardaki workaround güncel ortamda geçersizdir.
- **Seri numarasını karakter karakter ters çevirmek:** `altSecurityIdentities` eşlemesinde seri **bayt bayt** ters çevrilir (`A1B2C3` → `C3B2A1`, `3C2B1A` değil).

AD CS'in işletim tarafı bu modülle tamamlanır: yedek, yenileme, migration, escrow ve güçlü eşleme prosedüre bağlanır. Modül 14'te (Windows Servisleri) bu CA'nın ürettiği sertifikaların servis tarafındaki kullanımı ele alınır: RDP, WinRM, IPPS, S/MIME, EFS ve code signing.

---

## Kaynaklar

- Microsoft Support — *KB5014754: Certificate-based authentication changes on Windows domain controllers* (zaman çizelgesi, eşleme tablosu, SID uzantısı, registry durumu): `https://support.microsoft.com/en-us/servicing/os/windows-server/2022/05/kb5014754-certificate-based-authentication-changes-on-windows-domain-controllers`
- Microsoft Learn — *Migrate a Certification Authority* (`-backupdb/-backupkey/-restoredb`, şablon kaydı, HSM repair): `https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/migrate-certification-authority`
- Microsoft Learn — *Configure AD CS key archival and recover private keys* (KRA, CMC, `-GetKey/-RecoverKey`, rol ayrımı; WS2025, güncelleme 2026-10-02): `https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/configure-key-archival-recover-private-keys`
- Microsoft Learn — *Certification Authority Renewal* (`-renewCert` / `ReuseKeys`): `https://learn.microsoft.com/en-us/windows/win32/seccrypto/certification-authority-renewal`
- Microsoft Learn — *Certutil* (komut referansı): `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil`
- Microsoft Learn — *Backup-CARoleService*: `https://learn.microsoft.com/en-us/powershell/module/adcsadministration/backup-caroleservice`
- Microsoft Learn — *Secure, Delegate, Audit AD CS Administration* (roller, yedek yetkisi): `https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/secure-delegate-audit-certification-authority`
