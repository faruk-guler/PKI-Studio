# Modül 05: `certutil` ile Windows Tarafı

## Giriş

**`certutil`**, Windows'a yerleşik gelen komut satırı sertifika aracıdır; ayrıca kurulum gerekmez. Linux'ta OpenSSL'in yaptığı işlerin çoğunu Windows'ta yapar: bir sertifikayı veya CRL'i okur, zinciri doğrular, PFX içe/dışa aktarır, CA'yı sorgular. **`certreq`** onun yardımcısıdır ve sertifika **talebi** (CSR) üretip imzalı sertifikayı kabul eder. İkisi birlikte, GUI (MMC) yerine betiklenebilir, tekrarlanabilir iş yapmanı sağlar.

**Ne zaman bu modüle gelirsin:**
- Bir Windows sunucusunda "sertifika neden güvenilmiyor / zincir neden kırık" sorusunu cevaplamak için,
- Sunucu sertifikası için CSR üretip gelen sertifikayı kurmak için,
- PFX alıp vermek, bozuk anahtar bağını onarmak veya eski CRL'i temizlemek için.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Sertifika deposu (Certificate Store)** | Windows'un sertifikaları dosya olarak değil, kendi veritabanında tuttuğu yer. `LocalMachine` makinenin, `CurrentUser` oturumdaki kullanıcının deposudur |
| **`My` / `Root` / `CA`** | Depo içindeki bölmeler: kendi sertifikaların / güvenilen kökler / ara CA'lar |
| **AIA** (Authority Information Access) | Sertifikanın içinde yazan, "beni imzalayan CA'nın sertifikası şu adreste" bilgisi |
| **CDP** (CRL Distribution Point) | Sertifikanın içinde yazan, "iptal listesi (CRL) şu adreste" bilgisi |
| **`-urlfetch`** | Sertifikadaki AIA ve CDP adreslerine **gerçekten gidip** erişilebiliyor mu diye bakar. Zincir doğrulamada "revocation server offline" hatasının sebebini bulmak için kullanılır |
| **`-urlcache`** | Windows, indirdiği ara sertifikaları ve CRL'leri bir önbellekte saklar (`CryptnetUrlCache`). Bu parametre önbelleği gösterir veya siler; CRL'i yenilemene rağmen eski sonucu görüyorsan buradan temizlenir |
| **`-repairstore`** | Depodaki sertifikayla bilgisayardaki private key'in bağı koptuysa (`HasPrivateKey: False`) bağı yeniden kurar |
| **`.inf` dosyası** | `certreq`'in CSR üretirken okuduğu şablon: konu, SAN, anahtar uzunluğu, depo ve anahtar sağlayıcısı burada yazılır |

**OpenSSL ile karşılığı (hatırlatma):**

| Yapmak istediğin | OpenSSL (Modül 01–04) | Windows |
| :--- | :--- | :--- |
| **Sertifikayı oku** | `openssl x509 -text` | `certutil -dump` |
| **Zinciri doğrula** | `openssl verify` | `certutil -verify -urlfetch` |
| **CSR üret** | `openssl req -new` | `certreq -new` + `.inf` |
| **PFX oluştur/aç** | `openssl pkcs12` | `certutil -exportPFX` / `-importPFX` |

**Önkoşul:** Modül 01–04'teki anahtar, sertifika, zincir ve CSR kavramları. Örnekler Yönetici (Elevated) PowerShell veya CMD penceresi ister.

---

## Hedef

Bu modülün sonunda:
- Windows Server 2019/2022 üzerindeki **LocalMachine** ve **CurrentUser** sertifika depoları (`My`, `Root`, `CA`) arasındaki farkı,
- `certutil` ile sertifika/CSR/CRL dosyalarının incelenmesini (`-dump`), zincir ve AIA/CDP erişimi doğrulamasını (`-verify -urlfetch`),
- PFX içe/dışa aktarma, eksik private key bağını onarma (`-repairstore`) ve CRL önbelleği temizleme (`-urlcache`) işlemlerini,
- `.inf` şablonu ve `certreq` ile Windows üzerinde SAN içeren CSR üretimini ve imzalı sertifikanın kabulünü (`-accept`)

öğrenmiş olacaksın.

---

## Kavram

### Windows Sertifika Depoları (`LocalMachine` vs `CurrentUser`)
Linux'ta sertifikalar dosya sisteminde (`.crt`, `.key`) dururken, Windows'ta CryptoAPI / CNG altyapısı üzerinden **Certificate Store** içinde yönetilir:
- **`LocalMachine` (Yerel Makine):** IIS, LDAPS, RDP, SQL Server gibi Windows servisleri **yalnızca bu depoyu** kullanır. Yönetim için Yönetici (Administrator) yetkisi gerekir.
- **`CurrentUser` (Geçerli Kullanıcı):** Yalnızca oturum açmış kullanıcının e-posta/istemci kimlik doğrulama sertifikaları içindir.

En sık kullanılan alt depolar:
- **`My` (Personal):** Sunucunun kendi sertifikaları ve bağlı private key'leri.
- **`Root` (Trusted Root Certification Authorities):** Güvenilen Root CA sertifikaları.
- **`CA` (Intermediate Certification Authorities):** Ara (Intermediate / Subordinate) CA sertifikaları.

> **Önemli:** Bir sunucu sertifikası yüklerken Root veya Intermediate CA'yı yanlışlıkla `My` deposuna atmak sık yapılan hatadır. Kök CA her zaman `Root`, ara CA ise `CA` deposunda olmalıdır.

---

## Çözümlü örnekler

Örnekler izole bir Windows Server 2019/2022 test makinesi, Yönetici (Elevated) PowerShell/CMD penceresi ve `C:\lab\pki\05-windows\` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Üretim sunucusunun `Root` deposuna test CA eklenmez.

### Örnek 1: Sertifika Depolarını Listele

`LocalMachine\My` ve `Root` depolarını `certutil` ve PowerShell ile listele:
```cmd
certutil -store My
certutil -store -user My
```

PowerShell alternatifi (daha okunaklı özet verir):
```powershell
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey
```

### Örnek 2: Modül 04 Dosyalarını Windows Üzerinde İncele (`-dump`)

Modül 04 örneklerindeki `root-ca.crt`, `inter-ca.crt`, `app01.crt` ve `inter-ca.crl` dosyalarının `C:\lab\pki\05-windows\` altında olduğu varsayılır. İçerikler uzantıya bakmaksızın okunur:

```cmd
certutil -dump C:\lab\pki\05-windows\app01.crt
certutil -dump C:\lab\pki\05-windows\inter-ca.crl
```

### Örnek 3: Test CA Zincirini Depolara Ekle ve Doğrula

Test makinesinde `root-ca.crt` ve `inter-ca.crt` sertifikaları ilgili makine depolarına eklenir:
```cmd
certutil -addstore -f Root C:\lab\pki\05-windows\root-ca.crt
certutil -addstore -f CA C:\lab\pki\05-windows\inter-ca.crt
```

Ardından `app01.crt` sertifikası zincir ve URL erişimi açısından doğrulanır:
```cmd
certutil -verify -urlfetch C:\lab\pki\05-windows\app01.crt
```

*(Not: Modül 04 örneğindeki `app01.crt` içinde henüz HTTP AIA/CDP URL'si yoksa `certutil` yalnızca yerel depodan zincir kurar. Gerçek AD CS ortamında `-urlfetch` AIA ve CRL URL'lerini indirip doğrular. Masaüstü deneyimi olan sunucuda görsel test için `certutil -url C:\lab\pki\05-windows\app01.crt` da kullanılabilir; Server Core'da GUI yoktur.)*

### Örnek 4: CRL Önbelleğini Temizleme ve PFX İçe/Dışa Aktarma

Windows istemciler ve sunucular indirdikleri CRL dosyalarını yerel önbellekte tutar. Güncel CRL'i zorla okutmak için önbelleği temizle:
```cmd
certutil -urlcache * delete
```

> **Not:** Bu komut yalnızca komutu çalıştıran hesabın önbelleğini temizler; servisler (SYSTEM, NETWORK SERVICE) kendi önbelleğini tutar. Zincir motoru önbelleğini de tazelemek için `certutil -setreg chain\ChainCacheResyncFiletime @now` kullanılır.

Modül 02 veya 04 örneklerindeki bir `.pfx` dosyası (parola komut satırına yazılmaz, etkileşimli sorulur) `LocalMachine\My` deposuna aktarılır:
```cmd
certutil -importpfx My C:\lab\pki\05-windows\test.pfx
```
*(Not: `certutil -importPFX [CertificateStoreName] PFXFile [Modifiers]` sözdizimi ve `NoExport` değiştiricisi (anahtarı dışarı aktarılamaz yapar) Learn certutil belgesinde doğrulanmıştır. PowerShell alternatifi daha öngörülebilirdir:)*
```powershell
Import-PfxCertificate -FilePath C:\lab\pki\05-windows\test.pfx -CertStoreLocation Cert:\LocalMachine\My -Exportable
```

İçe aktarılan sertifikanın seri numarasını veya thumbprint'ini `Get-ChildItem Cert:\LocalMachine\My` ile alıp tekrar PFX olarak dışa aktar (`Exportable` işaretliyse çalışır):
```cmd
certutil -exportPFX My <SERIAL_VEYA_THUMBPRINT> C:\lab\pki\05-windows\exported.pfx
```

*(Eğer bir sertifikayı `.cer` olarak yükledikten sonra `HasPrivateKey = False` görünüyorsa ama anahtar makinede mevcutsa, bağı onarmak için şu komut kullanılır:)*
```cmd
certutil -repairstore My <SERIAL_VEYA_THUMBPRINT>
```

### Örnek 5: `certreq` ve `.inf` ile Windows Üzerinde SAN'lı CSR Üret

OpenSSL olmadan doğrudan Windows Server üzerinde private key + SAN içeren CSR üretmek için `C:\lab\pki\05-windows\winweb01.inf` dosyasını oluştur (IP alanı RFC 5737 test IP'sidir):

```ini
[Version]
Signature="$Windows NT$"

[NewRequest]
Subject = "CN=winweb01.lab.local, O=PKI Lab, C=TR"
KeySpec = 1
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
SMIME = FALSE
PrivateKeyArchive = FALSE
UserProtected = FALSE
UseExistingKeySet = FALSE
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"
ProviderType = 12
RequestType = PKCS10
KeyUsage = 0xa0

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "dns=winweb01.lab.local&"
_continue_ = "dns=winweb01&"
_continue_ = "ipaddress=192.0.2.20&"
```

*(Modern CNG/KSP gereksinimi olan senaryolarda `ProviderName = "Microsoft Software Key Storage Provider"` kullanılır ve `ProviderType` / `KeySpec` kaldırılır; IIS ve LDAPS uyumluluğu için yukarıdaki SChannel CSP en sorunsuz başlangıçtır.)*

> **Üretim notu:** `Exportable = TRUE` lab kolaylığıdır; üretimde `FALSE` yapılır (private key dışarı çıkarılamaz). Bu INF'de EKU yoktur: AD CS şablonlu talepte EKU'yu şablondan alır, OpenSSL CA `server_cert` profiliyle zorlar. EKU'yu talepte de belirtmek için `[EnhancedKeyUsageExtension]` bölümüne `OID=1.3.6.1.5.5.7.3.1` (serverAuth) eklenir.

CSR'ı üret ve `certutil -dump` ile içindeki `2.5.29.17` (SAN) alanını kontrol et:
```cmd
certreq -new C:\lab\pki\05-windows\winweb01.inf C:\lab\pki\05-windows\winweb01.csr
certutil -dump C:\lab\pki\05-windows\winweb01.csr
```

Bu CSR'ı Modül 04'teki OpenSSL Intermediate CA (veya Modül 06'daki AD CS) ile imzalatıp `winweb01.crt` olarak geri aldığında, Windows'ta bekleyen private key ile eşleştirip `LocalMachine\My` deposuna kurmak için şu komut çalıştırılır:
```cmd
certreq -accept C:\lab\pki\05-windows\winweb01.crt
```

### Örnek 6: Test CA Sertifikalarını Depodan Kaldır

Depoya eklenen test CA sertifikalarını kaldırmak için:
```cmd
certutil -delstore Root "PKI Lab Root CA"
certutil -delstore CA "PKI Lab Intermediate CA 01"
```

---

## Beklenen çıktı (toplu özet)

1. **`certutil -store My` / PowerShell `Get-ChildItem`**: İçe aktarılan test sertifikasında `HasPrivateKey : True` ve `Key Container` bilgisi görünür.
2. **`certutil -verify -urlfetch`**: Zincirin sonuna kadar `Leaf certificate`, `Intermediate CA` ve `Root CA` adımları listelenir. İptal kontrolü yapılabiliyorsa `CertContext` doğrulaması hatasız (`ERROR_SUCCESS` / `Verified`) tamamlanır; CRL URL'si yoksa `CRYPT_E_NO_REVOCATION_CHECK` uyarısı görülebilir.
3. **`certutil -dump winweb01.csr`**: `Subject: CN=winweb01.lab.local, O=PKI Lab, C=TR` ve `Subject Alternative Name` (`2.5.29.17`) altında `DNS Name=winweb01.lab.local`, `DNS Name=winweb01`, `IP Address=192.0.2.20` satırları görünür.

---

## Sık hatalar

- **Komut satırını Yönetici olmadan açmak:** `LocalMachine` deposuna (`-addstore`, `-importpfx`, `certreq -accept`) yazma işlemleri Administrator yetkisi yoksa `Access is denied` hatası verir.
- **`certreq -accept` yerine yalnızca MMC'den `.cer` import etmek:** CSR `certreq -new` ile üretildikten sonra gelen imzalı sertifika `certreq -accept` ile yüklenmezse sertifika private key ile eşleşmez (`certutil -repairstore` gerekir).
- **`.inf` dosyasında `_continue_` sonuna `&` koymayı unutmak:** `2.5.29.17` altındaki SAN satırları birleştirilirken her satırın sonunda `&` olmazsa adresler birbirine yapışır veya CSR üretimi hata verir.
- **OpenSSL 3.x PFX parola uyumsuzluğu:** Modül 02'deki gibi, eski yamalanmamış Windows Server 2019 yapılarında modern OpenSSL 3.x PFX'i reddedilebilir.

Windows tarafının depo ve doğrulama araçları bu modülle tamamlanır: `certutil` ile inceleme/zincir/PFX, `certreq` ile CSR ve kabul. Modül 06'da (AD CS ile 2 Katmanlı CA) bu araçların kurumsal CA tarafı ele alınır: offline Root + Enterprise Issuing CA kurulumu, AIA/CDP yayını, şablon ve autoenrollment.

---

## Kaynaklar

- Microsoft Learn — *certutil* (`-dump`, `-verify`, `-store`, `-repairstore`, `-importpfx`): `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil`
- Microsoft Learn — *certreq* (`-new`, `-submit`, `-accept`): `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certreq`
- Microsoft Learn — *Import-PfxCertificate*: `https://learn.microsoft.com/en-us/powershell/module/pki/import-pfxcertificate`
- Microsoft Learn — *Certificate Stores* (LocalMachine/CurrentUser, My/Root/CA): `https://learn.microsoft.com/en-us/windows/win32/seccrypto/certificate-stores`
