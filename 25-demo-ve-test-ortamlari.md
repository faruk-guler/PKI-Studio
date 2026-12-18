# Modül 25: Demo ve Test Ortamları — Self-Signed, Mini CA ve Güven Deposu

## Giriş

Her sertifika işi üretim değildir: bir demo sunucusu, geliştirici makinesi, kısa süreli test veya laboratuvar için hızlıca sertifika gerekir. Bu modül, böyle ortamlarda **doğru ve güvenli** sertifika üretmenin yollarını anlatır: tek komutla self-signed, kendi mini CA'n, geliştirici aracı `mkcert` ve üretilen sertifikayı makinelere **güvendirme** ile iş bitince **kaldırma**.

**Ne zaman bu modüle gelirsin:**
- Bir demo veya test sunucusu için hızlıca HTTPS gerekiyorsa,
- Tarayıcıda ya da `curl`'de "güvenilmeyen sertifika" uyarısından kurtulmak istiyorsan,
- Birkaç test makinesi için tek seferde güvenilen bir yapı kurmak istiyorsan,
- Demo bitti ve ortalıkta kalan test köklerini temizlemek istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Self-signed sertifika** | Kendi anahtarıyla kendini imzalayan sertifika. Güvenilir olması için her makinede tek tek güvendirilmesi gerekir |
| **Mini CA** | Demo için kurulan küçük, tek kademeli CA. Kökünü bir kez güvendirirsin, altından istediğin kadar sertifika basarsın |
| **`mkcert`** | Geliştirici makinesinde yerel CA kurup sertifika basan açık kaynak araç |
| **Güven deposu** | İşletim sisteminin, tarayıcının veya uygulamanın hangi kökleri kabul ettiğini tuttuğu yer |
| **`New-SelfSignedCertificate`** | Windows PowerShell'in yerleşik self-signed sertifika komutu |
| **SAN** | Sertifikanın geçerli olduğu ad ve IP listesi. Demo sertifikasında da zorunludur |
| **Güvendirme / kaldırma** | Kökü bir depoya eklemek ve işin bitince silmek |

**Önkoşul:** Modül 01 ve 03; zincir ve CA fikri için Modül 04.

---

## Hedef

Bu modülün sonunda:
- Demo için self-signed, mini CA ve `mkcert` yollarından hangisinin ne zaman seçileceğini,
- OpenSSL ve Windows PowerShell ile **SAN'lı**, doğru uzantılı, kısa ömürlü test sertifikası üretmeyi,
- Mini CA kurup birden çok sertifikayı onunla imzalamayı,
- Kökü Windows, Linux, Java ve uygulama düzeyinde güvendirmeyi ve doğrulamayı,
- Demo bitince kökü ve anahtarları temizlemeyi

öğrenmiş olacaksın.

---

## Kavram

### 1. Hangi Yolu Seçmeli?

| Durum | Yol | Neden |
| :--- | :--- | :--- |
| Tek sunucu, tek seferlik deneme | **Self-signed** (Örnek 1-2) | En hızlısı; tek sertifikayı güvendirirsin |
| Birden çok sunucu/istemci, tekrar tekrar sertifika gerekecek | **Mini CA** (Örnek 3) | Kökü bir kez güvendirirsin, altındakiler otomatik güvenilir olur |
| Geliştirici makinesi, `localhost` ve yerel adlar | **`mkcert`** (Örnek 4) | Kurulumu en kolay; tarayıcılara da kendisi ekler |
| İnternete açık, gerçek alan adı | **Let's Encrypt** (Modül 21) | Demo olsa da halka açık hizmette özel kök dağıtmak yerine gerçek sertifika kullan |
| Kalıcı iç hizmetler | Gerçek özel CA (Modül 04/06) | Demo yöntemleri uzun ömürlü iç hizmetler için değil |

Self-signed ile mini CA'nın asıl farkı **güvendirme sayısıdır**: self-signed'da her sertifikayı ayrı güvendirirsin, mini CA'da yalnızca kökü.

### 2. Demo Sertifikası da Doğru Olmalı

"Sadece deneme" diye atlanan ayarlar, demo çalışırken başarılı görünüp gerçek ortamda patlar. Demo sertifikasında da şunlar bulunur:
- **SAN:** Modern istemciler adı yalnızca SAN'dan doğrular; yalnız CN yeterli değildir (Modül 01/03).
- **`CA:FALSE`** (sunucu sertifikasında): Yaprak sertifika başka sertifika imzalayamamalı.
- **`serverAuth` EKU** ve `digitalSignature` key usage.
- **Kısa ömür:** 90 gün gibi. Yıllarca duran demo sertifikası unutulur.
- **Ayrı anahtar:** Demo anahtarı üretimde kullanılmaz, üretim anahtarı demoya kopyalanmaz.

### 3. Güvendirmenin Sınırı ve Riski

Bir kökü güven deposuna eklemek, o kökün **imzaladığı her sertifikaya** o makinede güvenmek demektir. Kök anahtarı sızarsa (veya demo sunucusunda unutulursa) o makinelere karşı sahte sertifika basılabilir. Bu yüzden:
- Kök anahtarı (`demo-ca.key`, `mkcert`'in `rootCA-key.pem`) paylaşılmaz, repoya konmaz.
- Güvendirme **yalnız test makinelerinde** yapılır; üretim sunucusu veya günlük kullandığın makinenin `Root` deposuna eklenmez (Modül 00 güvenlik kuralları).
- İş bitince kök depodan **kaldırılır** (Örnek 7).

---

## Çözümlü örnekler

Örnekler Linux/WSL/Git Bash'te `~/pki-demo/`, Windows'ta `C:\lab\pki\25-demo\` dizinini varsayar. Git Bash kullanıyorsan `-subj` için komuttan önce `export MSYS_NO_PATHCONV=1` yaz (Modül 01 Sık hatalar). **Doğrulama durumu:** Örnek 1, 2, 3, 6 OpenSSL 3.5.5 ve Windows PowerShell'de denendi; Örnek 4 (`mkcert`), Örnek 5'in Linux/Java/Firefox adımları ve Örnek 7'nin silme komutları **referanstır**.

### Örnek 1: OpenSSL ile Doğru Self-Signed Sertifika

```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc -sha256 -days 90 \
  -keyout demo.key -out demo.crt \
  -subj "/O=PKI Demo/CN=demo.lab.local" \
  -addext "subjectAltName=DNS:demo.lab.local,DNS:localhost,IP:127.0.0.1" \
  -addext "basicConstraints=critical,CA:FALSE" \
  -addext "keyUsage=critical,digitalSignature" \
  -addext "extendedKeyUsage=serverAuth"
chmod 600 demo.key
openssl x509 -in demo.crt -noout -subject -issuer -dates -ext subjectAltName,basicConstraints,extendedKeyUsage
```

RSA istersen `-newkey rsa:2048` yaz. `-noenc` demo içindir (anahtar parolasız); üretimde kullanma (Modül 00).

> **Tahmin et:** Bu sertifikayı kendi kendine güvendirmeden doğrularsan sonuç ne olur? Kendini `-CAfile` olarak verirsen?

**Beklenen (Örnek 1):** `subject` ve `issuer` aynıdır (self-signed). `Basic Constraints: critical / CA:FALSE`, SAN'da iki DNS adı ve `127.0.0.1`, EKU `TLS Web Server Authentication`.
```bash
openssl verify demo.crt                  # error 18 ... self-signed certificate
openssl verify -CAfile demo.crt demo.crt # demo.crt: OK
```
İlki hata verir çünkü kimse bu sertifikaya güvenmiyor; ikincisi sertifikayı kendi güveni olarak verdiğin için `OK` olur. Güvendirmek tam olarak budur: sertifikayı güvenilenler listesine koymak.

### Örnek 2: Windows'ta `New-SelfSignedCertificate`

```powershell
$c = New-SelfSignedCertificate -DnsName 'demo.lab.local','localhost' `
  -CertStoreLocation Cert:\CurrentUser\My `
  -NotAfter (Get-Date).AddDays(90) `
  -KeyAlgorithm ECDSA_nistP256 -KeyExportPolicy NonExportable `
  -FriendlyName 'PKI Demo'
$c | Format-List Subject, Thumbprint, NotAfter, HasPrivateKey, DnsNameList
```
Makinenin kendisi için (IIS, servis) `Cert:\LocalMachine\My` kullan; bunun için Yönetici PowerShell gerekir. Sertifikanın **public** kısmını dışarı almak (başka makineye güvendirmek için):
```powershell
Export-Certificate -Cert $c -FilePath C:\lab\pki\25-demo\demo.cer
```

**Beklenen (Örnek 2):** `HasPrivateKey: True`, `DnsNameList` iki adı gösterir. **Not (denendi):** Bu komut varsayılan olarak hem **Sunucu Kimlik Doğrulama** hem **İstemci Kimlik Doğrulama** EKU'su ekler; yalnız sunucu amaçlı istiyorsan `-TextExtension` ile EKU'yu kısıtla (`2.5.29.37={text}1.3.6.1.5.5.7.3.1`, **denenmedi**). `-KeyExportPolicy NonExportable` anahtarın dışa aktarılmasını engeller; PFX gerekiyorsa `Exportable` ver ve PFX'i parolalı üret (Modül 02/05).

### Örnek 3: Mini CA — Bir Kök, Birden Çok Sertifika

Tek kademeli, config dosyasız küçük bir CA. Gerçek iki kademeli yapı için Modül 04.

**1) Kök (demo CA):**
```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc -sha256 -days 825 \
  -keyout demo-ca.key -out demo-ca.crt \
  -subj "/O=PKI Demo/CN=PKI Demo Test CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:0" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
chmod 600 demo-ca.key
```

**2) Sunucu anahtarı ve CSR (Modül 03 kalıbı):**
```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out app.key
openssl req -new -key app.key -subj "/O=PKI Demo/CN=app.lab.local" \
  -addext "subjectAltName=DNS:app.lab.local,DNS:localhost,IP:127.0.0.1" -out app.csr
```

**3) Kökle imzala.** `app.ext` dosyası:
```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:app.lab.local,DNS:localhost,IP:127.0.0.1
```
```bash
openssl x509 -req -in app.csr -CA demo-ca.crt -CAkey demo-ca.key -CAcreateserial \
  -days 90 -sha256 -extfile app.ext -out app.crt
```
SAN'ı dosyada tekrar yazmak yerine CSR'dan taşımak istersen `-copy_extensions copy` ekle ve `app.ext`'ten `subjectAltName` satırını çıkar (**denendi**, SAN taşındı).

**4) Doğrula:**
```bash
openssl verify -CAfile demo-ca.crt app.crt
openssl verify -CAfile demo-ca.crt -verify_hostname app.lab.local app.crt
openssl verify -CAfile demo-ca.crt -verify_hostname yanlis.lab.local app.crt
```

**Beklenen (Örnek 3):** İlk iki komut `app.crt: OK`. Üçüncüsü `error 62 ... hostname mismatch`: sertifika sağlamdır, ad uyuşmaz. Bu mini CA'dan istediğin kadar sunucu sertifikası basabilirsin; `demo-ca.crt` kökünü bir kez güvendirmek yeter.

### Örnek 4: `mkcert` ile Geliştirici Makinesi (referans)

`mkcert` yerel bir CA üretir ve onu işletim sisteminin (ve desteklenen tarayıcıların) güven deposuna kendisi ekler. **Bu makinede kurulu değil, denenmedi.**

```bash
mkcert -install                                    # yerel kökü güven depolarına ekler
mkcert app.lab.local localhost 127.0.0.1           # app.lab.local+2.pem ve app.lab.local+2-key.pem üretir
mkcert -CAROOT                                     # kök dosyalarının yerini gösterir
mkcert -uninstall                                  # kökü depolardan kaldırır
```
`mkcert -CAROOT` dizinindeki **`rootCA-key.pem` kök anahtarıdır**: paylaşma, repoya koyma, başka makineye kopyalama. `mkcert` yalnızca geliştirici makinesi içindir; paylaşılan bir demo sunucusunda kullanma, çünkü kökü o makinenin deposuna ekler.

### Örnek 5: Kökü Güvendirme

Hangi depoya ekleyeceğin, **hangi uygulamanın** sertifikayı doğruladığına bağlıdır: işletim sistemi, tarayıcı, Java ve dil çalışma zamanları ayrı depolar kullanabilir.

**Windows (kök, Yönetici PowerShell, tüm makine için):**
```powershell
Import-Certificate -FilePath C:\lab\pki\25-demo\demo-ca.crt -CertStoreLocation Cert:\LocalMachine\Root
# veya: certutil -addstore -f Root C:\lab\pki\25-demo\demo-ca.crt
Get-ChildItem Cert:\LocalMachine\Root | Where-Object Subject -like '*PKI Demo*' | Select-Object Subject, Thumbprint, NotAfter
```
Yalnız kendi kullanıcın için: `Cert:\CurrentUser\Root`. Windows bu eklemede güvenlik onay penceresi gösterebilir. Yalnız **kök** `Root` deposuna girer; self-signed yaprağı (Örnek 1-2) da güvendirmek için aynı depoya eklenir ama bu yalnızca tek bir sertifikayı güvendirir.

**Debian/Ubuntu (referans):**
```bash
sudo cp demo-ca.crt /usr/local/share/ca-certificates/demo-ca.crt   # uzantı .crt olmalı
sudo update-ca-certificates
```
**RHEL/AlmaLinux (referans):**
```bash
sudo cp demo-ca.crt /etc/pki/ca-trust/source/anchors/demo-ca.crt
sudo update-ca-trust
```
Ayrıntılar Modül 15'tedir.

**Tek uygulama için (sistem deposunu değiştirmeden, güvenli seçenek):**
```bash
curl --cacert demo-ca.crt https://app.lab.local:8443/
export SSL_CERT_FILE=$PWD/demo-ca.crt          # OpenSSL tabanlı birçok araç için
export REQUESTS_CA_BUNDLE=$PWD/demo-ca.crt     # Python requests
export NODE_EXTRA_CA_CERTS=$PWD/demo-ca.crt    # Node.js
```
Bu yöntem kökü sisteme eklemez, yalnızca o oturumdaki uygulamaya tanıtır; demo için en az riskli yoldur.

**Java:** Sistem deposundan bağımsız kendi deposunu kullanır:
```bash
keytool -importcert -trustcacerts -alias pki-demo -file demo-ca.crt -keystore demo-truststore.p12 -storetype PKCS12
# uygulamaya: -Djavax.net.ssl.trustStore=demo-truststore.p12 -Djavax.net.ssl.trustStorePassword=PAROLA
```
**Firefox** kendi güven deposunu kullanır (Ayarlar → Gizlilik ve Güvenlik → Sertifikalar → Sertifikaları Görüntüle → Yetkililer → İçe Aktar); Windows deposunu kullanması için `security.enterprise_roots.enabled` ayarı gerekir. Firefox, Java adımları **denenmedi**.

**Beklenen (Örnek 5):** Güvendirmeden sonra aynı sertifikayı doğrularken uyarı kalkar. Bunu OpenSSL ile tarayıcıdan bağımsız doğrula:
```bash
openssl verify -CAfile demo-ca.crt app.crt   # OK
```

### Örnek 6: Demo Sunucuda Kullan ve Doğrula

`s_server` ile hızlı deneme (Modül 11'deki kalıp, denendi):
```bash
openssl s_server -accept 4435 -cert app.crt -key app.key -www &
openssl s_client -connect localhost:4435 -servername app.lab.local -CAfile demo-ca.crt -verify_hostname app.lab.local </dev/null 2>&1 | grep -E "Verification|Verified peername|Verify return code"
openssl s_client -connect localhost:4435 -servername app.lab.local </dev/null 2>&1 | grep "Verify return code" | head -n 1
kill %1
```

**Beklenen (Örnek 6):** İlkinde `Verification: OK`, `Verified peername: app.lab.local`, `Verify return code: 0 (ok)`. İkincisinde `Verify return code: 20 (unable to get local issuer certificate)`: kök güvendirilmediği için doğrulama başarısız olur.

**Nginx'e bağlama** (referans, Modül 15):
```nginx
ssl_certificate     /etc/ssl/demo/app.crt;
ssl_certificate_key /etc/ssl/demo/app.key;
```
**IIS ve diğer Windows servisleri** için sertifikayı ilgili depoya alıp bağlama Modül 07 ve 14'tedir. Mini CA kullandığında `app.crt` tek başına yeter (tek kademeli, ara CA yok); Modül 04'teki gibi bir ara CA kullandıysan zincir de sunulmalıdır.

### Örnek 7: İş Bitince Temizle

Güvendirilen kökü ve anahtarı demo bitince kaldır:

**Windows (referans, Yönetici):**
```powershell
$k = Get-ChildItem Cert:\LocalMachine\Root | Where-Object Subject -like '*PKI Demo*'
$k | Select-Object Subject, Thumbprint        # önce neyi sileceğini gör
$k | Remove-Item
# veya: certutil -delstore Root <THUMBPRINT>
```
Self-signed test sertifikasını (Örnek 2) silmek için `Remove-Item Cert:\CurrentUser\My\<THUMBPRINT> -DeleteKey` (anahtarla birlikte siler; bu komut **denendi**).

**Linux (referans):**
```bash
sudo rm /usr/local/share/ca-certificates/demo-ca.crt && sudo update-ca-certificates --fresh   # Debian/Ubuntu
sudo rm /etc/pki/ca-trust/source/anchors/demo-ca.crt && sudo update-ca-trust                  # RHEL
```
**`mkcert`:** `mkcert -uninstall`. **Dosyalar:** `demo-ca.key` ve `rootCA-key.pem` güvenli biçimde silinir. Silmeden önce **neyi sildiğini** (`Subject`/`Thumbprint`) kontrol et; yanlış kökü silmek gerçek bir güveni kaldırır.

**Beklenen (Örnek 7):** Silme sonrası aynı `Get-ChildItem` sorgusu boş döner; `openssl verify` sistem deposuyla artık hata verir.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** SAN'lı, `CA:FALSE`, `serverAuth` EKU'lu, 90 günlük self-signed sertifika; kendi başına `error 18`, kendini güven olarak verince `OK`.
2. **Örnek 2:** `HasPrivateKey: True` ve iki DNS adlı Windows test sertifikası; public kısmı `.cer` olarak dışa aktarılır.
3. **Örnek 3:** `app.crt` mini CA tarafından imzalanır, `OK`; yanlış hostname `error 62`.
4. **Örnek 4:** (Referans) `mkcert` ile yerel kök ve sertifika.
5. **Örnek 5:** Kök uygun depoya eklenir; `openssl verify -CAfile` ve ilgili araçlar uyarısız çalışır.
6. **Örnek 6:** Kök verilince `Verification: OK`, verilmeyince `Verify return code: 20`.
7. **Örnek 7:** Kök ve anahtar temizlenir, depo sorgusu boş döner.

---

## Sık hatalar

- **SAN'sız demo sertifikası üretmek:** Tarayıcı ve istemciler yalnız CN'e bakmaz; `ERR_CERT_COMMON_NAME_INVALID` alırsın (Modül 01/03).
- **Demo sertifikasını `CA:TRUE` bırakmak:** Yaprak sertifika başka sertifika imzalayabilir hale gelir; yaprakta `CA:FALSE` yazılır (Modül 01).
- **Demo kökünü üretim sunucusunun veya günlük makinenin `Root` deposuna eklemek:** Sızan kök anahtarı o makineye karşı sahte sertifika basmaya yeter. Yalnız test makinelerinde ve geçici olarak.
- **Kök anahtarını (`demo-ca.key`, `rootCA-key.pem`) paylaşmak veya repoya koymak:** Güvendirdiğin her makine bu anahtarın sahibine güvenmiş olur.
- **Güvenmeyi `curl -k`, `verify=False` veya `TrustServerCertificate=True` ile geçiştirmek:** Doğrulamayı tamamen kapatır; hata kaybolur ama güvenlik de gider. Doğru çözüm kökü ilgili depoya eklemek veya `--cacert` kullanmaktır.
- **Sistem deposunu güvendirip tarayıcının/Java'nın farklı depo kullandığını unutmak:** Firefox ve Java kendi deposunu kullanır (Örnek 5). "Windows'a ekledim ama hâlâ uyarı veriyor" sorusunun ilk bakılacağı yer budur.
- **Demo sertifikasını uzun ömürlü yapmak (10 yıl):** Unutulur ve üretime sızar. 90 gün gibi kısa tut.
- **Self-signed'ı üretime taşımak:** Self-signed her istemcide tek tek güvendirme ister, iptal edilemez ve denetlenemez. Üretimde Modül 04/06 (özel CA) veya Modül 21 (public) kullan.
- **Bitişte temizlememek:** Güvendirilen demo kökü haftalar sonra bile depoda kalır. Silme komutlarını (Örnek 7) demo planına ekle.

Demo ve test ortamları bu modülle toparlanır: doğru ayarlı sertifika, kökü bir kez güvendirme ve işin bitiminde temizleme. Kalıcı iç hizmetler için Modül 04 (OpenSSL CA) ve Modül 06 (AD CS), internete açık hizmetler için Modül 21 devreye girer.

---

## Kaynaklar

- OpenSSL Man — *openssl-req*, *openssl-x509* (`-addext`, `-copy_extensions`, `-extfile`), *openssl-verify*: `https://docs.openssl.org/3.0/man1/`
- Microsoft Learn — *New-SelfSignedCertificate*: `https://learn.microsoft.com/en-us/powershell/module/pki/new-selfsignedcertificate`
- Microsoft Learn — *Import-Certificate* ve *Export-Certificate*: `https://learn.microsoft.com/en-us/powershell/module/pki/import-certificate`
- mkcert projesi: `https://github.com/FiloSottile/mkcert`
- Debian — `update-ca-certificates` (ca-certificates paketi) ve RHEL — `update-ca-trust(8)` kılavuz sayfaları
- IETF RFC 6125 / RFC 9525 — TLS'te sunucu kimliği (SAN ile ad eşleştirme): `https://www.rfc-editor.org/rfc/rfc9525`
