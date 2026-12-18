# Modül 06: AD CS ile 2 Katmanlı CA

## Giriş

Active Directory ortamında **iki katmanlı Microsoft CA** (AD CS) kurulumunu anlatır: çevrimdışı Root CA ve ona bağlı, AD ile bütünleşik Issuing CA. Sertifikaların GPO ile kullanıcı ve bilgisayarlara otomatik dağıtılması da buradadır.

**Ne zaman bu modüle gelirsin:**
- Şirket içinde Windows tabanlı kurumsal CA kuracaksan,
- Kullanıcı/bilgisayar sertifikalarının otomatik dağıtılmasını (autoenrollment) istiyorsan,
- AIA/CDP adreslerini nasıl yayımlayacağını bilmek istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Standalone Root CA** | AD'ye bağlı olmayan, çevrimdışı tutulan kök CA |
| **Enterprise Subordinate (Issuing) CA** | AD'ye bağlı, şablonla ve otomatik sertifika basan alt CA |
| **Enterprise Root CA** | Domain üyesi, çevrimiçi ve kendini imzalayan kök. Kurulumu kolaydır ama kök çevrimdışı tutulamadığı için üretimde önerilmez (Kavram bölümü) |
| **Standalone Subordinate CA** | AD'ye bağlı olmayan alt CA; şablon ve autoenrollment kullanmaz. Bu sette kurulmaz (Kavram bölümü) |
| **`CAPolicy.inf`** | CA kurulmadan önce yaşam süresi, pathlen ve CRL periyodunu belirleyen dosya |
| **AIA / CDP** | Sertifikada yazan, CA sertifikası ve CRL'in yayımlandığı adresler |
| **Certificate Template** | Hangi sertifikanın hangi ayarlarla ve kimlere basılacağını tanımlayan şablon |
| **Autoenrollment** | GPO ile sertifikanın otomatik talep edilip yenilenmesi |
| **`dspublish`** | Root CA sertifikasını Active Directory'ye yayımlayan `certutil` komutu |

**Önkoşul:** Modül 01–05 ve temel AD bilgisi.

---

## Hedef

Bu modülün sonunda:
- Active Directory ortamında **Standalone Offline Root CA + Enterprise Subordinate (Issuing) CA** mimarisinin kurulumunu,
- Kurulum öncesi `CAPolicy.inf` ile CA yaşam süresi, `PathLength` kısıtı ve CRL periyodunun kontrolünü,
- Root CA'nın AD güven deposuna (`dspublish`) eklenmesini, HTTP tabanlı **AIA** ve **CDP** yayın noktalarının yapılandırılmasını,
- Sertifika şablonu (Template) yayımlanmasını ve GPO üzerinden **Autoenrollment** akışını

öğrenmiş olacaksın.

---

## Kavram

### Standalone Root CA vs Enterprise Subordinate CA
AD CS'te **dört CA tipi** vardır; iki ayrımın birleşimidir: **Root mu Subordinate mi** (en üstte kendini mi imzalar, yoksa üstteki bir CA mı imzalar) ve **Enterprise mı Standalone mı** (Active Directory'ye bağlı ve şablonlu mu, değil mi):

| | **Root** (kendini imzalar) | **Subordinate** (üstteki CA imzalar) |
| :--- | :--- | :--- |
| **Enterprise** (AD'ye bağlı, şablon + autoenrollment) | **Enterprise Root CA** | **Enterprise Subordinate CA** |
| **Standalone** (AD'ye bağlı değil, şablonsuz) | **Standalone Root CA** | **Standalone Subordinate CA** |

- **Enterprise Root CA:** Domain üyesi, çevrimiçi ve kendi kendini imzalayan kök. Sertifikasını AD'ye otomatik yayımlar, şablonla ve otomatik sertifika basar. **Kök çevrimiçi kaldığı için anahtarı çevrimdışı tutulamaz;** sızarsa tüm güven biter (Modül 04 "Root CA sızarsa"). Bu yüzden üretim için önerilmez; küçük bir lab veya tek katmanlı basit kurulum için kullanılır.
- **Standalone Subordinate CA:** AD'ye bağlı olmayan alt CA. Şablon ve autoenrollment kullanmaz; elle onay veya özel senaryolar içindir. Bu sette kurulmaz.

Bu sette seçilen **üretim yapısı** ise şu iki rolün birleşimidir:
- **Standalone Root CA:** Domain üyesi olmak zorunda değildir (hatta **Workgroup** olması önerilir). AD veritabanına veya şablonlara ihtiyaç duymaz. Subordinate CA'yı imzaladıktan sonra kapatılır (**Offline**).
- **Enterprise Subordinate CA:** Active Directory'ye entegredir. Sertifika şablonlarını (Template) AD'den okur, GPO ile otomatik dağıtım (**Autoenrollment**) yapar ve kullanıcı/bilgisayar nesnelerine göre yetkilendirme uygular.

### AIA, CDP ve CA İsimlendirmesi
İstemciler bir sertifikayı doğrularken iki adrese başvurur:
- **AIA (Authority Information Access):** "Bu sertifikayı imzalayan ara CA sertifikası elinde yoksa şuradan indir" adresi (`.crt`).
- **CDP (CRL Distribution Point):** "Bu sertifikanın iptal edilip edilmediğini şu iptal listesinden kontrol et" adresi (`.crl`).

> **Sysadmin notu:** CA adlarında boşluk kullanmak (`PKI Lab Root CA` gibi) AIA/CDP URL'lerinde `%20` kodlamasına yol açar ve bazı Linux/appliance istemcileri ile IIS kurallarında sorun çıkarabilir. Bu nedenle CA adlarını `PKI-Lab-Root-CA` ve `PKI-Lab-Issuing-CA-01` şeklinde **boşluksuz** vermek en temiz pratiktir.

> **Örnek vs Üretim:** Bu örnekte AIA/CDP, `SUBCA01` üzerindeki kendi IIS'inde yayımlanır. Bu, temsilî test kurgusu için uygundur; üretimde CA bakımdayken CRL erişiminin kesilmemesi ve saldırı yüzeyinin ayrılması için ayrı bir web sunucusu kullanılır.

---

## Çözümlü örnekler

Örnekler izole bir test AD ortamı varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Temsilî topoloji (Windows Server 2019/2022):
- `DC01.lab.local`: Domain Controller + DNS (`lab.local`)
- `ROOTCA01`: Workgroup sunucu (Offline Root CA)
- `SUBCA01.lab.local`: Domain üyesi sunucu (Enterprise Issuing CA + statik AIA/CDP IIS)
- Test çalışma klasörü: Her makinede `C:\lab\pki\06-adcs\`

### Örnek 1: `ROOTCA01` Üzerinde `CAPolicy.inf` Oluştur ve Offline Root CA Kur

Rol kurulumundan **önce** `C:\Windows\CAPolicy.inf` dosyasını oluştur (AD CS kurulum sırasında bu dosyayı okur):

```ini
[Version]
Signature="$Windows NT$"

[PolicyStatementExtension]
Policies=InternalPolicy

[InternalPolicy]
OID=1.2.3.4.1455.67.89.5
Notice="PKI Lab Test Politikasi"

; Istege bagli: PathLength=1, Root altinda en fazla 1 katman SubCA'ya izin verir (dogrulandi: AskDS CAPolicy.inf syntax belgesi)
[BasicConstraintsExtension]
PathLength=1
Critical=Yes

[Certsrv_Server]
RenewalKeyLength=4096
RenewalValidityPeriod=Years
RenewalValidityPeriodUnits=10
CRLPeriod=Years
CRLPeriodUnits=1
CRLDeltaPeriod=Days
CRLDeltaPeriodUnits=0
AlternateSignatureAlgorithm=0
```

*(Not: `LoadDefaultTemplates=0` satırı Standalone Root CA için etkisizdir çünkü Standalone CA AD şablonu kullanmaz; bu ayar yalnızca Örnek 4'teki Enterprise Subordinate CA'da anlamlıdır.)*

> **ÜRETİMDE DİKKAT:** `Install-AdcsCertificationAuthority` komutu CA kimliğini ve anahtarını oluşturur; üretim ortamında CA adı, anahtar uzunluğu ve `CAPolicy.inf` onaylanmadan çalıştırılmamalıdır.

Rolü kur ve Standalone Root CA'yı yapılandır (`ROOTCA01` Yönetici PowerShell):
```powershell
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority `
  -CAType StandaloneRootCA `
  -CACommonName "PKI-Lab-Root-CA" `
  -KeyLength 4096 `
  -HashAlgorithmName SHA256 `
  -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" `
  -ValidityPeriod Years `
  -ValidityPeriodUnits 10 `
  -Force
```

### Örnek 2: `ROOTCA01` Geçerlilik ve AIA/CDP Ayarlarını Yapılandır

Root CA'nın imzalayacağı Subordinate CA sertifikası için geçerlilik süresini 5 yıl, Root CRL periyodunu 1 yıl (Delta CRL kapalı) olarak ayarla:
```cmd
certutil -setreg CA\ValidityPeriod "Years"
certutil -setreg CA\ValidityPeriodUnits 5
certutil -setreg CA\CRLPeriod "Years"
certutil -setreg CA\CRLPeriodUnits 1
certutil -setreg CA\CRLDeltaPeriodUnits 0
```

Mevcut varsayılan CDP ve AIA girdilerini görüntüle, temizle ve yalnızca kalması gereken yerel yol + HTTP URL girdilerini ekle (pipeline ile temizleme ve bayraklar ADCSAdministration cmdlet belgeleriyle doğrulanmıştır; sonuç `Get-CA...` çıktısıyla teyit edilir):

```powershell
# Mevcut varsayilanlari incele
Get-CACrlDistributionPoint
Get-CAAuthorityInformationAccess

# Varsayilan ldap://, file:// ve sunucu adi iceren http:// girdilerini temizle
Get-CACrlDistributionPoint | Remove-CACrlDistributionPoint -Force
Get-CAAuthorityInformationAccess | Remove-CAAuthorityInformationAccess -Force

# Kalacak CDP girdileri:
# 1) Root CA'nin kendi CRL dosyasini diske yazacagi yerel yol (Delta CRL kapali oldugu icin <DeltaCRLAllowed> yok)
Add-CACrlDistributionPoint -Uri "C:\Windows\System32\CertSrv\CertEnroll\<CaName><CRLNameSuffix>.crl" -PublishToServer -Force
# 2) SubCA sertifikasina gomulecek HTTP CDP adresi
Add-CACrlDistributionPoint -Uri "http://pki.lab.local/certdata/<CaName><CRLNameSuffix>.crl" -AddToCertificateCdp -Force

# Kalacak AIA girdisi (SubCA sertifikasina gomulecek Root sertifikasi indirme adresi):
Add-CAAuthorityInformationAccess -Uri "http://pki.lab.local/certdata/<ServerDNSName>_<CaName><CertificateName>.crt" -AddToCertificateAia -Force

Restart-Service certsvc
certutil -crl
```

`C:\Windows\System32\CertSrv\CertEnroll\` içindeki Root `.crt` (ör. `ROOTCA01_PKI-Lab-Root-CA.crt`) ve `.crl` (ör. `PKI-Lab-Root-CA.crl`) dosyaları `C:\lab\pki\06-adcs\` klasörüne kopyalanıp `SUBCA01` / `DC01` tarafına taşınır.

> **CRL yenileme payı:** Root CRL 1 yıl geçerlidir ve Root offline olduğu için yenilemeyi kaçırmak tüm zinciri kırar. Geçerlilik bitmeden önce istemcilerin eski CRL'i kullanabilmesi için `certutil -setreg CA\CRLOverlapPeriod "Weeks"` ve `certutil -setreg CA\CRLOverlapUnits 4` ile geçiş payı tanımlanır (ardından `Restart-Service certsvc`, `certutil -crl`).

### Örnek 3: Root CA'yı Active Directory ve HTTP Yayın Noktasına Aktar

> **ÜRETİMDE DİKKAT:** `certutil -dspublish ... RootCA` komutu domain'deki **tüm** makinelere güvenilen kök CA dağıtır; yalnızca doğrulanmış CA sertifikası için çalıştırılmalıdır.

Domain üyesi bir makinede (`DC01` veya `SUBCA01`, Enterprise Admins yetkisiyle) Root CA sertifikasını AD güven deposuna yayınla:
```cmd
certutil -dspublish -f C:\lab\pki\06-adcs\ROOTCA01_PKI-Lab-Root-CA.crt RootCA
```

*(Dosya adını kendi `CertEnroll` klasöründeki gerçek `.crt` adıyla değiştir. Root CA sertifikasını `NTAuthCA` deposuna **ekleme**; oraya yalnızca Issuing/SubCA eklenir.)*

Root CRL'i de AD'ye yayınla ve `SUBCA01` üzerinde güveni tazele; aksi halde SubCA kurulumu "revocation server offline" hatasıyla takılabilir:
```cmd
certutil -dspublish -f C:\lab\pki\06-adcs\PKI-Lab-Root-CA.crl
gpupdate /force
```
*(`SUBCA01` üzerinde Root sertifikasının `Cert:\LocalMachine\Root` altında göründüğünü kontrol et.)*

`SUBCA01` üzerinde HTTP AIA/CDP yayını için IIS rolü (`Web-Server`) kurulur, `C:\inetpub\wwwroot\certdata` klasörü oluşturulur, DNS'te `pki.lab.local` kaydı `SUBCA01`'e yönlendirilir ve Root `.crt` + `.crl` dosyaları buraya kopyalanır:
```powershell
Install-WindowsFeature Web-Server
New-Item -ItemType Directory -Force -Path C:\inetpub\wwwroot\certdata | Out-Null
```

> **Kritik IIS ayarı (doğrulandı):** Delta CRL dosya adlarında `+` karakteri bulunur (ör. `PKI-Lab-Issuing-CA-01+.crl`). IIS varsayılan olarak URL içinde `+` karakterini engeller (HTTP 404.11). IIS Manager -> `certdata` -> **Request Filtering** -> **Edit Feature Settings** -> **Allow double escaping** işaretlenmelidir. Bu, request filtering'in `allowDoubleEscaping` özniteliğidir (varsayılan `false`); `404.11` alt kodu "URL Double Escaped" anlamına gelir.

### Örnek 4: `SUBCA01` Üzerinde Enterprise Subordinate CA Kur, İmzala ve Root CA'yı Yedekle

`SUBCA01` üzerinde kurulumdan önce `C:\Windows\CAPolicy.inf` dosyasını oluştur:
```ini
[Version]
Signature="$Windows NT$"

[Certsrv_Server]
RenewalKeyLength=2048
RenewalValidityPeriod=Years
RenewalValidityPeriodUnits=5
CRLPeriod=Weeks
CRLPeriodUnits=1
CRLDeltaPeriod=Days
CRLDeltaPeriodUnits=1
LoadDefaultTemplates=0
AlternateSignatureAlgorithm=0
```

Rolü kur ve Offline Root CA için CSR (`.req`) üret (`-OutputCertRequestFile` parametresi çevrimdışı üst CA akışında CSR dosyasını üretir; ADCSDeployment belgesinde doğrulandı):
```powershell
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority `
  -CAType EnterpriseSubordinateCA `
  -CACommonName "PKI-Lab-Issuing-CA-01" `
  -KeyLength 2048 `
  -HashAlgorithmName SHA256 `
  -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" `
  -OutputCertRequestFile C:\lab\pki\06-adcs\subca01.req `
  -Force
```

`subca01.req` dosyası `ROOTCA01`'e taşınır ve orada gönderilir. `ROOTCA01` Workgroup makine olduğu için AD üzerinden CA bulamaz; `-config` ile yerel CA açıkça belirtilir (aksi halde CA seçim penceresi açılır veya komut hata verir):
```cmd
certreq -submit -config "ROOTCA01\PKI-Lab-Root-CA" C:\lab\pki\06-adcs\subca01.req
```
*(Çıktıdaki `RequestId` numarasını not et, örn. `2`. Standalone CA istekleri otomatik onaylamaz; istek "Pending" kalır, bu yüzden aşağıdaki `-resubmit` adımı gerekir. Aşağıdaki komutlar doğrudan `ROOTCA01` üzerinde çalıştığı için `-config` gerekmez; başka makineden çalıştırılırsa `-config "ROOTCA01\PKI-Lab-Root-CA"` eklenir.)*
```cmd
certutil -resubmit 2
certreq -retrieve 2 C:\lab\pki\06-adcs\subca01.crt
```

İmzalı `subca01.crt` dosyası `SUBCA01`'e getirilir, sertifika kurulur ve servis başlatılır:
```cmd
certutil -installcert C:\lab\pki\06-adcs\subca01.crt
net start certsvc
```

**Root CA Yedekleme ve Kapatma (`ROOTCA01`):**
Root CA kapatılmadan önce veritabanı ve özel anahtarı yedeklenir (komut etkileşimli olarak bir yedek parolası sorar; yedek sunucu dışında güvenli çevrimdışı medyada saklanır):
```cmd
certutil -backup C:\lab\pki\06-adcs\root-backup
```
*(Bu noktada `ROOTCA01` güvenli şekilde kapatılıp offline bırakılabilir. Root CRL 1 yıl geçerli olduğu için yenileme tarihi takvime eklenir — örn. 11. ayda Offline Root CA geçici olarak açılıp `certutil -crl` çalıştırılarak yeni `PKI-Lab-Root-CA.crl` dosyası IIS `C:\inetpub\wwwroot\certdata\` dizinine kopyalanır.)*

### Örnek 5: SubCA AIA/CDP Ayarla, Şablon Yayınla ve Autoenrollment Test Et

`SUBCA01` üzerinde varsayılan AIA/CDP girdilerini temizle, hem CRL/Delta CRL dosyalarını doğrudan `C:\inetpub\wwwroot\certdata\` altına yazacak yerel yol girdisini (`-PublishToServer` ve `-PublishDeltaToServer`) hem de sertifikalara gömülecek HTTP AIA/CDP URL'lerini ekle (bayraklar ADCSAdministration belgeleriyle doğrulanmıştır):

```powershell
# Varsayilan girdileri temizle
Get-CACrlDistributionPoint | Remove-CACrlDistributionPoint -Force
Get-CAAuthorityInformationAccess | Remove-CAAuthorityInformationAccess -Force

# 1) Standart ve Delta CRL'in yerel IIS klasorune yazilmasi icin yerel yol:
Add-CACrlDistributionPoint -Uri "C:\inetpub\wwwroot\certdata\<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl" -PublishToServer -PublishDeltaToServer -Force
# (Opsiyonel: varsayilan CertEnroll kopyasi da tutulsun istenirse C:\Windows\System32\CertSrv\CertEnroll\... satiri ayrica eklenebilir.)

# 2) Verilen sertifikalara gomulecek HTTP CDP adresi:
Add-CACrlDistributionPoint -Uri "http://pki.lab.local/certdata/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl" -AddToCertificateCdp -AddToFreshestCrl -Force

# 3) Verilen sertifikalara gomulecek HTTP AIA adresi:
Add-CAAuthorityInformationAccess -Uri "http://pki.lab.local/certdata/<ServerDNSName>_<CaName><CertificateName>.crt" -AddToCertificateAia -Force

Restart-Service certsvc
certutil -crl
```

*(SubCA'nın kendi `.crt` dosyası da `CertEnroll` klasöründen `C:\inetpub\wwwroot\certdata\` içine kopyalanır. Ardından Modül 05'teki `certutil -verify -urlfetch` komutu `subca01.crt` ve bir yaprak sertifika üzerinde çalıştırıldığında HTTP üzerinden `.crt` ve `.crl` erişiminin `Verified` döndüğü görülür.)*

Şablon ve Autoenrollment akışı:
1. `certtmpl.msc` konsolunu aç -> **Workstation Authentication** (veya **Web Server**) şablonuna sağ tık -> **Duplicate Template**.
2. Yeni şablona örn. `Lab-Workstation` adını ver; **Security** sekmesinde `Domain Computers` grubuna **Read**, **Enroll** ve **Autoenroll** izinlerini ver.
3. `certsrv.msc` -> **Certificate Templates** -> sağ tık -> **New** -> **Certificate Template to Issue** -> `Lab-Workstation` şablonunu seç (PowerShell alternatifi: `Add-CATemplate -Name "Lab-Workstation"`; belgeye göre `-Name` boşluksuz kısa şablon adını ister, display name'i değil).
4. `gpmc.msc` üzerinden test OU'suna bağlı GPO'da **Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Public Key Policies -> Certificate Services Client - Auto-Enrollment** ayarını **Enabled** yap; *Renew expired certificates...* ve *Update certificates that use certificate templates* kutularını işaretle.
5. Domain üyesi bir test istemcide:
```cmd
gpupdate /force
certutil -pulse
```

---

## Beklenen çıktı (toplu özet)

1. **`certutil -dspublish ... RootCA`**: `Certificate added to DS store.` mesajı görünür.
2. **`SUBCA01` üzerinde `certsvc` başlatma**: Hata vermeden `The Active Directory Certificate Services service was started successfully.` döner ve `C:\inetpub\wwwroot\certdata\` altında `PKI-Lab-Issuing-CA-01.crl` ile `PKI-Lab-Issuing-CA-01+.crl` dosyaları oluşur.
3. **`certutil -verify -urlfetch` (`subca01.crt`)**: `http://pki.lab.local/certdata/...` üzerinden AIA ve CDP dosyaları indirilip `Verified` görünür.
4. **Test istemcide `certutil -pulse` sonrası**: `Get-ChildItem Cert:\LocalMachine\My` altında `Lab-Workstation` şablonundan alınmış sertifika görünür.

---

## Sık hatalar

- **CA adında boşluk kullanmak:** URL içinde `%20` oluşmasına ve bazı istemcilerde veya IIS filtrelerinde AIA/CDP indirme sorunlarına yol açar.
- **Root CA'yı domain'e almak:** Offline Root CA sunucusu Workgroup kalmalıdır; domain'e alınırsa GPO ve AD hesap bağımlılığı doğar.
- **Root CA'yı HTTP AIA/CDP'ye açmadan SubCA imzalamak:** SubCA sertifikasının içindeki CDP URL'si sonradan değiştirilemez (Root yeniden imzalayana kadar). URL tasarımı Root CA ilk imzayı atmadan önce kesinleştirilmelidir.
- **SubCA kurulumu öncesi Root sertifikasının AD'de olmaması:** `SUBCA01` üzerindeki `certsvc`, üst Root CA'ya güvenemezse servis başlamaz (`The certification authority could not be started` / `Untrusted root`).
- **IIS `Allow double escaping` unutmak:** Delta CRL (`+` içeren dosya adı) indirilemediği için istemcilerde iptal kontrolü (`Revocation function was unable to check revocation`) hataya düşer.

**Kapsam dışı:** Online Responder (OCSP) kurulumu bu modülde yoktur; OCSP kavramı Modül 11'dedir. Komut çıktıları ve adımlar gerçek bir AD laboratuvarında doğrulanmamış referanslardır.

İki katmanlı AD CS bu modülle kurulur: offline Root, Enterprise Issuing CA, AIA/CDP yayını, şablon ve autoenrollment. Modül 07'de (vCenter, IIS ve LDAPS Yenileme) bu CA'nın ürettiği sertifikaların gerçek servislerde yenilenmesi ve binding'i ele alınır: süresi dolan bir sertifika servise kesintisiz nasıl taşınır.

---

## Kaynaklar

- Microsoft Learn — *AD CS Deployment & CAPolicy.inf Syntax*: `https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/prepare-the-capolicy-inf-file`
- Microsoft Learn — *ADCSAdministration PowerShell Module (`Add-/Get-/Remove-CACrlDistributionPoint`, `Add-/Get-/Remove-CAAuthorityInformationAccess`, `Add-CATemplate`)*: `https://learn.microsoft.com/en-us/powershell/module/adcsadministration/`
- Microsoft Learn — *Install-AdcsCertificationAuthority (ADCSDeployment, `-OutputCertRequestFile`)*: `https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority`
- Microsoft Learn — *IIS Request Filtering (`allowDoubleEscaping`, 404.11)*: `https://learn.microsoft.com/en-us/iis/configuration/system.webserver/security/requestfiltering/`
- Microsoft AskDS Blog — *Windows Server 2008 R2 CAPolicy.inf Syntax (`[BasicConstraintsExtension] PathLength`)*: `https://techcommunity.microsoft.com/blog/askds/windows-server-2008-r2-capolicy-inf-syntax/397200`
- Microsoft Learn — *certutil Reference (`-dspublish`, `-crl`, `-backup`)*: `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil`
