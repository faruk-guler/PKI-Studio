# Modül 23: Ürün Bazlı Sertifika Rehberi — Exchange, SQL Server, ADFS, RDS

## Giriş

**Ürünlerin kendi sertifika kurulumlarını** anlatır: Exchange, SQL Server, ADFS, RDS, Java/Tomcat, Apache, HAProxy, vCenter ve cihazlar. Her üründe aynı beş kontrol uygulanır.

**Ne zaman bu modüle gelirsin:**
- Bir ürünün sertifikası değişecekse ve nereye bağlanacağını bilmiyorsan,
- Sertifikayı kurdun ama ürün eskisini kullanıyorsa.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Servis hesabı** | Ürünün çalıştığı kimlik; özel anahtarı okuyabilmesi gerekir |
| **`Manage Private Keys`** | `certlm.msc`'te sertifika anahtarına hesap izni verme yeri |
| **Keystore (Java)** | Java'nın anahtar/sertifika deposu; PFX'ten oluşturulur |
| **WAP** | ADFS'i dışarıya açan Web Application Proxy |
| **Token-signing** | ADFS'in token'ları imzaladığı sertifika; hizmet (SSL) sertifikasından farklıdır |

**Önkoşul:** Modül 05, 07 ve 14.

---

## Hedef

Bu modülün sonunda:
- Her üründe aynı beş kontrolü (ad, EKU, anahtar, zincir, hizmet hesabı) uygulayarak sertifika seçim/bağlama sorunlarını teşhis etmeyi,
- Exchange Server'da CSR üretip sertifikayı içe alıp servislere atamayı,
- SQL Server'da bağlantı şifrelemesi için sertifikayı seçmeyi, hizmet hesabına anahtar izni vermeyi ve istemci tarafı güven ayarını,
- ADFS'te hizmet (SSL), token-signing ve token-decrypting sertifikalarının farkını ve yenileme sırasını,
- RDS (Gateway, Web Access, Broker) sertifikalarının nereye ve nasıl bağlandığını

öğrenmiş olacaksın.

> **Doğrulama durumu:** Bu modülün komutları ve adımları **referanstır; gerçek bir Exchange, SQL Server, ADFS veya RDS ortamında denenmemiştir.** Ürün sürümüne göre menü adı, parametre ve davranış değişir. Üretimde önce test sunucusunda dene, snapshot/yedek al ve üreticinin güncel belgesini esas al (Kaynaklar).

---

## Kavram

### 1. Her Üründe Aynı Beş Kontrol

Ürün farklı olsa da sertifika sorunları Modül 09'un sınıflarına iner. Şu beş şeyi her üründe sırayla doğrula:

| # | Kontrol | Soru | Modül 09 sınıfı |
| :--- | :--- | :--- | :--- |
| 1 | **Ad** | Kullanıcının/istemcinin bağlandığı ad (FQDN, listener adı, kısa ad) SAN'da var mı? | B |
| 2 | **EKU** | `serverAuth` var mı? (ADFS token sertifikaları, S/MIME gibi özel amaçlılar hariç) | — |
| 3 | **Anahtar** | Sertifika `LocalMachine\My` içinde, `HasPrivateKey = True` ve anahtar **dışa aktarılmamış/aktarılabilir** tercihin bilinçli mi? | E |
| 4 | **Zincir** | Ara CA `LocalMachine\CA`'da, kök `Root`'ta mı; istemciler köke güveniyor mu? | C |
| 5 | **Hizmet hesabı** | Ürünün çalıştığı hesap (Network Service, `MSSQLSERVER`, ADFS hizmet hesabı) özel anahtarı **okuyabiliyor** mu? | E |

> **Aynı hata, farklı yüz:** "Sertifika listede yok", "servis başlamıyor" ve "bağlantı reddedildi" çoğunlukla 3. veya 5. kontroldür. Anahtar iznini görmek için `certlm.msc` → sertifikaya sağ tık → **All Tasks → Manage Private Keys**.

### 2. Servis Yeniden Başlatma ve Kesinti Beklentisi

| Ürün | Sertifika değişiminde etki |
| :--- | :--- |
| Exchange | IIS ve SMTP yeniden okur; SMTP sertifikasını değiştirmek için onay ister |
| SQL Server | **Servis yeniden başlatması gerekir** (kısa kesinti) |
| ADFS | Hizmet sertifikası değişince farkın tüm düğümlerde aynı olması gerekir; federasyon ortaklarının metadata'sı etkilenebilir |
| RDS Gateway | Servis/ayar değişiminde mevcut oturumlar kesilebilir |

Her değişikliği bakım penceresine, geri alma adımıyla (eski thumbprint) birlikte planla (Modül 07 kalıbı).

---

## Çözümlü örnekler

Örnekler `C:\lab\pki\23-urunler\` dizini ve Modül 06'nın AD CS'i (`SUBCA01`, şablon `LabServerAuth`) varsayımıyla yazılmıştır; adlar temsilîdir.

### Örnek 1: Exchange Server

**1) Mevcut durumu kaydet** (Exchange Management Shell):
```powershell
Get-ExchangeCertificate | Format-List Thumbprint, Subject, Services, NotAfter, CertificateDomains
```

**2) CSR üret** (anahtar sunucuda kalır, Modül 03/05 ilkesi):
```powershell
$req = New-ExchangeCertificate -GenerateRequest `
  -SubjectName "C=TR, O=PKI Lab, CN=mail.lab.local" `
  -DomainName mail.lab.local, autodiscover.lab.local `
  -KeySize 2048 -PrivateKeyExportable $false
Set-Content -Path C:\lab\pki\23-urunler\mail.req -Value $req
```
İmzalatma Modül 06 AD CS'inde yapılır (`certreq -submit -config "SUBCA01\PKI-Lab-Issuing-CA-01" mail.req mail.cer`) veya public CA'ya gönderilir (Modül 21).

**3) Sertifikayı içe al ve servislere ata:**
```powershell
Import-ExchangeCertificate -FileData ([Byte[]]$(Get-Content -Path C:\lab\pki\23-urunler\mail.cer -Encoding Byte -ReadCount 0))
Enable-ExchangeCertificate -Thumbprint <THUMBPRINT> -Services IIS, SMTP
```
`-Encoding Byte` Exchange Management Shell'in Windows PowerShell 5.1'inde çalışır; PowerShell 7'de `-AsByteStream` gerekir. SMTP için onay sorusu, varsayılan SMTP sertifikasının değiştirileceğini bildirir.

**4) Dışarıdan doğrula:**
```bash
openssl s_client -connect mail.lab.local:443 -servername mail.lab.local </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
openssl s_client -connect mail.lab.local:25 -starttls smtp </dev/null 2>/dev/null | openssl x509 -noout -subject -dates
```

**Arayüzden:** Exchange Yönetim Merkezi (EAC) → **Servers → Certificates** bölümünde sertifika isteği oluşturma, tamamlama ve servis atama sihirbazı vardır; komutlar aynı işi yapar. Menü adı ve sihirbaz adımları sürüme göre (Exchange 2016, 2019, Subscription Edition) değişir. Bir sürümde çalışan komutu diğerinde aynen varsaymadan önce `Get-Help New-ExchangeCertificate` ile doğrula.

**Exchange'e özgü dikkat noktaları:**
- Sertifikada **tüm kullanılan adlar** bulunmalıdır: ana ad, `autodiscover`, varsa eski adlar. Outlook istemcileri Autodiscover adını SAN'dan doğrular.
- **Send/Receive Connector** `TlsCertificateName` değeri sertifikayı thumbprint'le değil konu/ihraççıyla eşler; sertifika yenilenince connector'ın hâlâ geçerli sertifikayı gösterdiğini kontrol et.
- Exchange'in kendi **Auth sertifikası** (OAuth/hibrit) ayrıdır ve süresi dolunca hibrit entegrasyon kırılır; Modül 24 envanterine ekle.

### Örnek 2: SQL Server Bağlantı Şifrelemesi

SQL Server'ın istemci trafiğini şifrelemesi için sertifika şu koşulları sağlamalıdır:
- Konu veya SAN'da sunucunun **FQDN**'i (bağlantı adı) bulunur,
- EKU `Server Authentication`,
- `LocalMachine\My` içinde, hizmet hesabının **özel anahtarı okuyabildiği**,
- Süresi geçerli ve hizmet hesabının güvendiği bir CA'dan.

**1) Uygun sertifikaları listele:**
```powershell
Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.HasPrivateKey -and $_.EnhancedKeyUsageList.FriendlyName -contains 'Server Authentication' } |
  Select-Object Subject, Thumbprint, NotAfter
```

**2) Hizmet hesabına anahtar izni ver:** `certlm.msc` → sertifika → **Manage Private Keys** → SQL Server hizmet hesabına **Read** (varsayılan hesap `NT SERVICE\MSSQLSERVER`).

**3) Sertifikayı seç:** SQL Server Configuration Manager → **SQL Server Network Configuration** → **Protocols for MSSQLSERVER** → **Properties** → **Certificate** sekmesi → sertifikayı seç; **Flags** sekmesinde **Force Encryption = Yes** yapılırsa şifresiz bağlantı kabul edilmez. Değişiklik **SQL Server servisini yeniden başlatmayı** ister. (Seçim yerine kayıt defterinde `...\MSSQLServer\SuperSocketNetLib` altındaki `Certificate` değerine küçük harfli, boşluksuz thumbprint yazılabilir.)

**4) Doğrula:**
```sql
SELECT session_id, encrypt_option FROM sys.dm_exec_connections WHERE session_id = @@SPID;
```
`encrypt_option = TRUE` bağlantının şifreli olduğunu gösterir. Servis başlangıcında SQL Server error log'unda sertifikanın yüklendiğine dair kayıt bulunur.

**Failover cluster / Always On:** İstemci kümeye sanal ağ adı (FCI VNN) veya AG listener adıyla bağlanır; bu **ad sertifikanın SAN'ında** olmalıdır (düğüm adı yetmez). Sertifika **her düğümde** kurulur ve her düğümde aynı yolla seçilir; düğümde eksikse yük devri sonrası bağlantılar kırılır. Küme için ayrıntı sürüme göre değişir, güncel SQL belgesine bak. **Linux üzerindeki SQL Server** sertifikayı `mssql.conf` içindeki `network.tlscert` ve `network.tlskey` ile PEM olarak alır (denenmedi).

**İstemci tarafı:** Güncel sürücüler (ODBC Driver 18, Microsoft.Data.SqlClient 4+) **varsayılan olarak şifreleme isteyip sertifikayı doğrular** (`Encrypt=True`). Self-signed veya güvenilmeyen CA sertifikası bağlantıyı bozar. Çözüm `TrustServerCertificate=True` (doğrulamayı kapatır, güvenlik düşer) değil, **kök CA'yı istemcinin güven deposuna eklemek** ve bağlantı adının SAN'da olmasıdır.

### Örnek 3: ADFS

ADFS'te üç farklı sertifika vardır; karıştırmak en yaygın hatadır:

| Sertifika | Ne için | Kim güvenir | Yenileme |
| :--- | :--- | :--- | :--- |
| **Service communications (SSL)** | HTTPS adresi (`sts.lab.local`) | Tarayıcılar, istemciler | **Elle**; public veya kurumsal CA, `serverAuth` |
| **Token-signing** | Token'ları imzalar | Güvenen taraflar (RP) | Varsayılan **otomatik** (self-signed) |
| **Token-decrypting** | Gelen şifreli token'ları çözer | RP'ler (şifreleme için) | Varsayılan **otomatik** |

**1) Durumu incele:**
```powershell
Get-AdfsCertificate | Format-Table CertificateType, Thumbprint, IsPrimary, NotAfter
Get-AdfsProperties | Format-List AutoCertificateRollover, CertificateGenerationThreshold, CertificatePromotionThreshold
```

**2) Hizmet (SSL) sertifikasını değiştir** (Windows Server 2016 ve sonrası):
```powershell
Set-AdfsSslCertificate -Thumbprint <YENI_THUMBPRINT>
Set-AdfsCertificate -CertificateType Service-Communications -Thumbprint <YENI_THUMBPRINT>
```
Yeni sertifika **tüm farm düğümlerinde yüklü** ve ADFS hizmet hesabı anahtarı okuyabilir olmalıdır; komutun hangi düğümde çalıştırılacağı için güncel Microsoft belgesine bak.

**3) Token-signing yenilemesi federasyon ortaklarını etkiler.** Otomatik yenilemede ADFS yeni sertifikayı önceden yayınlar (`CertificateGenerationThreshold`), sonra birincil yapar. Güvenen taraflar **federasyon metadata'sını otomatik izliyorsa** geçiş sessizdir; izlemiyorsa (elle yüklenmiş sertifika) yeni sertifika ortaklara elle iletilmezse giriş kırılır. Acil/elle yenileme için:
```powershell
Update-AdfsCertificate -CertificateType Token-Signing -Urgent
```
`-Urgent` yeni sertifikayı hemen birincil yapar ve ortaklara haber vermeden önce giriş kesintisi doğurabilir; bu yüzden ihlal şüphesi dışında önce otomatik geçiş penceresini kullan.

### Örnek 4: RDS (Gateway, Web Access, Broker)

**RD Gateway** (RemoteDesktopServices modülü):
```powershell
Import-Module RemoteDesktopServices
Set-Item -Path RDS:\GatewayServer\SSLCertificate\Thumbprint -Value <THUMBPRINT>
Restart-Service TSGateway
```

**RDS dağıtımı** (Web Access, Broker yayın/yönlendirme, Gateway) için roller sertifikayı ayrı ayrı alır:
```powershell
$pw = Read-Host -AsSecureString "PFX parolası"
Set-RDCertificate -Role RDWebAccess -ImportPath C:\lab\pki\23-urunler\rds.pfx -Password $pw -ConnectionBroker broker.lab.local
Get-RDCertificate -ConnectionBroker broker.lab.local
```
Roller: `RDGateway`, `RDWebAccess`, `RDPublishing`, `RDRedirector`. Dört rol de aynı SAN'lı sertifikayı kullanabilir; RDP dosyalarını (`.rdp`) imzalayan publishing sertifikası kullanıcıların "yayıncı doğrulanamadı" uyarısını belirler. Tek bir RDP sunucusunun listener sertifikası Modül 14'tedir; farklı mekanizmadır.

### Örnek 5: Cihaz ve Ürün Arayüzleri İçin Genel Akış

Firewall, yük dengeleyici, depolama ve yönetim arayüzleri için kalıp aynıdır:

| Adım | Yap |
| :--- | :--- |
| 1 | CSR'ı **cihazda** üret (anahtar cihazdan çıkmaz) |
| 2 | Özel CA (Modül 04/06) veya public CA (Modül 21) ile imzalat |
| 3 | Yaprak + **ara zinciri** yükle; cihaz tek dosya istiyorsa fullchain, PFX istiyorsa Modül 02 |
| 4 | Cihazın istediği anahtar tipini doğrula (RSA/ECC, Modül 22) |
| 5 | Dışarıdan `s_client -showcerts` ile gönderilen zinciri say, tarayıcıdan değil |

### Örnek 6: Java Uygulamaları ve Tomcat (Keystore)

Java dünyası PEM yerine **keystore** kullanır. Java 9'dan beri varsayılan biçim PKCS12'dir; eski `.jks` biçimi terk edilmektedir. Anahtar ve zinciri Modül 02'deki PFX'ten alırsın:

```bash
# PFX -> Java keystore (PKCS12)
keytool -importkeystore -srckeystore www.example.com.pfx -srcstoretype PKCS12 \
  -destkeystore keystore.p12 -deststoretype PKCS12 -alias 1
keytool -list -v -keystore keystore.p12 | grep -E "Alias|Owner|Issuer|Valid|Certificate chain length"
```
`Certificate chain length` **2 veya daha fazla** olmalı (yaprak + ara); 1 ise ara sertifika PFX'e girmemiştir (Modül 02 `-certfile`). `-alias` değeri PFX içindeki ada göre değişir; önce `keytool -list` ile bak.

**Tomcat** (`server.xml`, Tomcat 9/10 söz dizimi; sürüme göre `certificateKeystoreFile` veya eski `keystoreFile`):
```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol" SSLEnabled="true">
  <SSLHostConfig>
    <Certificate certificateKeystoreFile="conf/keystore.p12"
                 certificateKeystorePassword="PAROLA" type="RSA" />
  </SSLHostConfig>
</Connector>
```
**Özel CA'ya güvenen Java istemcisi** (JVM varsayılan güven deposu `cacerts` içinde özel kökün yok):
```bash
keytool -importcert -trustcacerts -alias lab-root -file root-ca.crt -keystore truststore.p12 -storetype PKCS12
# uygulamaya: -Djavax.net.ssl.trustStore=truststore.p12 -Djavax.net.ssl.trustStorePassword=PAROLA
```
`cacerts` dosyasını doğrudan düzenlemek JVM güncellemesinde silinir; ayrı truststore tercih edilir.

### Örnek 7: Apache ve HAProxy

**Apache** (`mod_ssl`, 2.4.8 ve sonrası):
```apache
SSLCertificateFile    /etc/ssl/example/fullchain.pem
SSLCertificateKeyFile /etc/ssl/example/www.example.com.key
```
Apache 2.4.8+ zinciri `SSLCertificateFile` içindeki sertifika sonrasından okur; eski sürümde ayrı `SSLCertificateChainFile` gerekir. Kontrol: `apachectl configtest && systemctl reload apache2`.

**HAProxy**, anahtar, yaprak ve zinciri **tek PEM dosyasında** ister:
```bash
cat www.example.com.crt ca-bundle.crt www.example.com.key > /etc/haproxy/certs/site.pem
chmod 600 /etc/haproxy/certs/site.pem
```
```haproxy
frontend https
    bind :443 ssl crt /etc/haproxy/certs/site.pem
```
Dosyada anahtar bulunduğu için izin dar tutulur (`600`). Bu iki örnek **denenmedi**.

### Örnek 8: ADFS Web Application Proxy (WAP) ve vCenter/ESXi

**WAP** (ADFS'i dışarıya açan proxy): Sertifika, ADFS hizmet sertifikasıyla **aynı hizmet adını** (`sts.lab.local`) taşımalıdır ve WAP sunucusunun kendi depolarına kurulur; ADFS'e kurmak WAP'ı kapsamaz.
```powershell
Set-WebApplicationProxySslCertificate -Thumbprint <THUMBPRINT>
Get-WebApplicationProxyApplication | Select-Object Name, ExternalCertificateThumbprint
```
Dışarıya yayınlanan her uygulamanın kendi `ExternalCertificateThumbprint` değeri vardır ve ADFS sertifikasını değiştirmek bunları **otomatik güncellemez**. Cmdlet adları sürüme göre değişebilir; güncel belgeye bak.

**vCenter:** vSphere Client → **Administration → Certificates → Certificate Management**. **Machine SSL** sertifikasını **CSR ile** üretip özel/ticari CA'ya imzalat, sonra **Replace** ile yükle (yaprak + ara + kök zinciri). Zincir sırası bu sette doğrulanmadı (Modül 07'deki işaret); vCenter belgesine bak. İşlem servisleri yeniden başlatır.

**ESXi:** Sertifika ve anahtar `/etc/vmware/ssl/rui.crt` ve `rui.key` altındadır; elle değiştirmek servis yeniden başlatmayı ve yedeği gerektirir. Mümkünse vCenter'ın Certificate Management ekranından yönet. **Denenmedi.**

---

## Beklenen çıktı (toplu özet)

1. **Exchange:** `Get-ExchangeCertificate` çıktısında yeni sertifika `Services: IIS, SMTP`; `s_client` yeni konu ve ihraççıyı gösterir.
2. **SQL Server:** `encrypt_option = TRUE`; istemci `Encrypt=True` ve doğrulamayla bağlanır.
3. **ADFS:** `Get-AdfsCertificate` üç tipi ayrı ayrı listeler; SSL sertifikası yeni thumbprint'e sahip.
4. **RDS:** `Get-RDCertificate` her rol için beklenen sertifikayı gösterir.
5. **Cihaz akışı (Örnek 5):** CSR cihazda üretilir; yaprak + ara zincir yüklenir; `s_client` zinciri sayar.
6. **Java/Tomcat (Örnek 6, referans):** `keytool -list` çıktısında `Certificate chain length` 2 veya daha fazla.
7. **Apache/HAProxy (Örnek 7, referans):** `configtest` temiz; HAProxy tek PEM dosyasını (yaprak, zincir, anahtar) okur.
8. **WAP/vCenter/ESXi (Örnek 8, referans):** WAP ve yayınlanan uygulamalar yeni thumbprint'i gösterir; vCenter Machine SSL yenilenir.

---

## Sık hatalar

- **Aynı sertifikanın tüm ürünlerde çalışacağını sanmak:** Her ürünün ad, EKU, anahtar ve hizmet hesabı gereksinimi ayrıdır; önce beş kontrol (Kavram §1).
- **Hizmet hesabına anahtar izni vermemek:** Sertifika görünür ama kullanılamaz (Exchange, SQL, ADFS için ortak).
- **SQL istemcisinde `TrustServerCertificate=True` ile geçiştirmek:** Doğrulamayı kapatır; kök CA'yı istemciye dağıtmak doğru çözümdür.
- **ADFS token-signing'i elle yenileyip ortakları bilgilendirmemek:** Federasyon girişi kırılır; metadata izleme ve ortak bildirimi planla.
- **Exchange'de eski adları SAN'a yazmamak:** Autodiscover ve eski istemciler hata verir; Modül 09 B sınıfı.
- **ADFS SSL ve token sertifikalarını karıştırmak:** SSL sertifikası tarayıcının gördüğüdür; token sertifikaları federasyon güvenidir.
- **Bir ürünün sertifikasını yenileyip başka ürünün aynı sertifikayı kullandığını unutmak:** Ortak sertifikalarda envanter tutulur (Modül 24).

Ürün bazlı sertifika işleri bu modülle toparlanır: kontrol listesi aynı, bağlama noktası üründen ürüne değişir. Modül 24'te (Envanter ve İzleme) bu sertifikaların hepsinin nerede durduğunu bulma, süre takibi ve uyarı kurma ele alınır.

---

## Kaynaklar

- Microsoft Learn — *Exchange certificates* ve `New-ExchangeCertificate`, `Import-ExchangeCertificate`, `Enable-ExchangeCertificate`: `https://learn.microsoft.com/en-us/exchange/architecture/client-access/certificates`
- Microsoft Learn — *Enable encrypted connections to the Database Engine* (SQL Server sertifika gereksinimleri): `https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-sql-server-encryption`
- Microsoft Learn — *AD FS Certificates* ve `Set-AdfsSslCertificate`, `Update-AdfsCertificate`: `https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/design/certificate-requirements-for-federation-servers`
- Microsoft Learn — *Remote Desktop Services: Set-RDCertificate* ve RD Gateway sertifikası: `https://learn.microsoft.com/en-us/powershell/module/remotedesktop/set-rdcertificate`
- Microsoft Learn — *Microsoft.Data.SqlClient: Encrypt ve TrustServerCertificate varsayılanları*: `https://learn.microsoft.com/en-us/sql/connect/ado-net/introduction-microsoft-data-sqlclient-namespace`
