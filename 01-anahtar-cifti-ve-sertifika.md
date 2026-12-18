# Modül 01: Anahtar Çifti ve Sertifika Kavramı

## Hedef

Bu modülün sonunda:
- Public/private anahtar çiftinin ve dijital imzanın ne işe yaradığını,
- Hash (özet) fonksiyonunun imza ve bütünlük doğrulamasındaki rolünü,
- Bir X.509 sertifikasındaki kritik alanları (`Subject`, `SAN`, `Issuer`, `Validity`, `Serial`, `Basic Constraints`, `Key Usage`, `EKU`),
- 1, 2 ve 3 katmanlı CA hiyerarşileri arasındaki pratik farkları,
- OpenSSL 3.x komutlarıyla anahtar çifti üretimi, dijital imza ve self-signed sertifika incelemesinin nasıl yapıldığını

öğrenmiş olacaksın.

---

## Kavram

### Günlük Hayattan Benzetme: Mühürlü İmza ve Pasaport
PKI'daki iki temel parçayı günlük hayattan iki nesneye benzetebiliriz:

1. **Asimetrik Anahtar Çifti (Mühür ve Doğrulama Şablonu):**
   Ev kapısının kilidini açıp kapatan tek bir anahtar **simetrik** şifrelemedir; aynı anahtarı paylaşman gerekir. **Asimetrik** şifrelemede ise iki farklı parça vardır:
   - **Private Key**, yalnızca cebinde duran ve kimseye vermediğin kişisel mühründür. Bir evrakı yalnızca sen mühürleyebilirsin.
   - **Public Key**, herkesin görebildiği mühür doğrulama örneğidir. Biri evraktaki mührün sana ait olup olmadığını bu örneğe bakarak anlar; ama örneğe bakarak senin adına sahte mühür basamaz.

2. **X.509 Sertifikası (Pasaport):**
   Diyelim ki elinde bir public key var ve üzerinde "`web01.lab.local`" yazıyor. Nereden bileceksin gerçekten `web01.lab.local` sunucusuna ait olduğunu? Belki araya giren başka biri kendi anahtarının üzerine o etiketi yapıştırdı. İşte burada **pasaport** devreye girer: Pasaportta senin adın (`Subject`), fotoğrafın/açık kimliğin (`Public Key`), geçerlilik tarihin (`Validity`) ve bunların doğru olduğunu onaylayan devletin resmi mührü (**CA imzası**) birlikte bulunur.

---

### 1. Asimetrik Anahtar Çifti ve Dijital İmza
Simetrik şifrelemede (AES gibi) şifreleme ve çözme için tek bir gizli anahtar kullanılır. Asimetrik şifrelemede ise matematiksel olarak birbirine bağlı iki anahtar vardır:
- **Private Key (Özel Anahtar):** Yalnızca sahibinde kalır. Veri veya sertifika **imzalamak** ve kendine şifrelenen veriyi **çözmek** için kullanılır.
- **Public Key (Açık Anahtar):** Herkesle paylaşılır. Private key ile atılan imzayı **doğrulamak** ve yalnızca o private key sahibinin açabileceği veriyi **şifrelemek** için kullanılır.

```text
+-------------------+      Private Key (test.key)       +--------------------+
|  mesaj.txt        | --------------------------------> |  mesaj.sig         |
|  ("PKI Lab Test") |        imza olusturulur           |  (Dijital Imza)    |
+-------------------+                                   +--------------------+
         |                                                        |
         |                      Public Key (test.pub)             |
         +---------------------------+----------------------------+
                                     v
                         +------------------------+
                         |  Dogrulama (dgst)      |
                         |  Eslesirse: Verified OK|
                         +------------------------+
```

> **Sysadmin özeti:** Bir sunucunun özel anahtarı ele geçerse, o sunucu gibi davranıp sahte imza atılabilir. Public key'in sızması risk değildir; zaten sertifikanın içinde herkese dağıtılır.

### 2. Hash (Özet) Fonksiyonu: İmzanın ve Bütünlüğün Temeli

Hash (özet) fonksiyonu, herhangi bir uzunluktaki veriyi **sabit uzunluklu** bir parmak izine indirger: SHA-256, girdi ne olursa olsun 256 bit (32 bayt) özet üretir. Kriptografik hash'i kullanılabilir yapan üç özellik:

- **Tek yönlülük:** Özetten özgün veriye geri dönülemez.
- **Çığ etkisi (avalanche):** Girdideki tek bitlik değişim özeti tamamen değiştirir; bütünlük kontrolü bu yüzden tek özet karşılaştırmasıyla yapılır.
- **Çakışma direnci:** Aynı özeti veren ikinci girdi pratikte bulunamaz. SHA-1'de bu direncin kırılması onu güvensiz yapmıştır; bu modülün Signature Algorithm satırında `sha256` beklenmesinin nedeni budur.

Dijital imza aslında **özetin imzalanmasıdır**: mesajın SHA-256 özeti alınır ve özet private key ile işlenir; doğrulayan taraf özeti kendisi hesaplayıp imzadan çıkan değerle karşılaştırır. Kavram §1'deki `dgst` akışı tam olarak budur. Aynı mantık set boyunca tekrar karşına çıkar: anahtar/sertifika eşleşmesi kontrolü public key'lerin SHA-256 özetlerini karşılaştırır (Modül 09 E sınıfı), sertifika parmak izi (thumbprint) ise sertifikanın DER halinin özetidir (Modül 05, Modül 14).

### 3. Neden Sertifikaya (X.509) İhtiyaç Var?
Tek başına bir public key, o anahtarın gerçekten `web01.lab.local` sunucusuna ait olduğunu kanıtlamaz. **X.509 sertifikası**, bir public key'i bir kimlikle (`web01.lab.local`) bağlayan ve bu bağı güvenilen üçüncü bir tarafın (**CA — Certification Authority**) özel anahtarıyla dijital olarak imzalayan belgedir.

Bir X.509 v3 sertifikasında günlük operasyonda en çok bakacağın alanlar:

| Alan | Anlamı | Operasyonel Önemi |
| :--- | :--- | :--- |
| **Version** | Sertifika standardı (`v3`) | Uzantıların (`SAN`, `EKU`, `Basic Constraints`) kullanılabilmesi için `v3` olmalıdır. |
| **Serial Number** | CA tarafından verilen benzersiz numara | Sertifika iptal listelerinde (`CRL`) ve denetim kayıtlarında sertifika bu numarayla takip edilir. |
| **Signature Algorithm** | CA'nın imzalama algoritması | Güncel ortamlarda `sha256WithRSAEncryption` veya `ecdsa-with-SHA256` beklenir (`sha1` güvensizdir). |
| **Issuer** | Sertifikayı imzalayan CA'nın adı | İstemci bu ada bakarak zincirdeki bir üst CA sertifikasını arar. |
| **Validity** | `Not Before` / `Not After` tarih aralığı | Sistem saati bu aralık dışındaysa (veya NTP kaymışsa) bağlantı hatası alınır. |
| **Subject** | Sertifika sahibinin DN bilgisi (`CN`, `O`, `C`) | Eski sistemlerde `CN` kullanılırdı; modern istemciler yalnızca `CN`'ye güvenmez. |
| **SAN (Subject Alternative Name)** | Sertifikanın geçerli olduğu DNS/IP listesi | Chrome, Edge ve modern TLS istemcileri sunucu adını **buradan** doğrular. |
| **Basic Constraints** | `CA:TRUE` veya `CA:FALSE` | Sunucu sertifikasında `CA:FALSE` olmalıdır; `CA:TRUE` yalnızca CA sertifikalarına verilir. |
| **Key Usage (KU)** | Anahtarın kriptografik izni | Sunucu RSA sertifikası için genelde `Digital Signature, Key Encipherment`; CA için `Certificate Sign, CRL Sign`. |
| **Extended Key Usage (EKU)** | Sertifikanın kullanım amacı | `Server Authentication (1.3.6.1.5.5.7.3.1)`, `Client Authentication`, `Code Signing` vb. |

### 4. Güven Zinciri ve CA Hiyerarşisi (1 / 2 / 3 Katmanlı)
İstemciler (Windows, Linux, tarayıcı) bir sertifikayı tek başına değil, kök güven deposuna (**Trusted Root**) kadar uzanan imzalar zincirini takip ederek doğrular.

```text
[1 Katmanli]              [2 Katmanli (Standart)]         [3 Katmanli]
+-------------+           +----------------------+          +----------------------+
|   Root CA   |           |   Offline Root CA    |          |   Offline Root CA    |
+-------------+           +----------------------+          +----------------------+
       |                             |                                 |
       v                             v                                 v
+-------------+           +----------------------+          +----------------------+
| web01 cert  |           |   Intermediate CA    |          |      Policy CA       |
+-------------+           +----------------------+          +----------------------+
                                     |                                 |
                                     v                                 v
                          +----------------------+          +----------------------+
                          |    web01 / app01     |          |     Issuing CA       |
                          +----------------------+          +----------------------+
                                                                       |
                                                                       v
                                                            +----------------------+
                                                            |     Sunucu Cert      |
                                                            +----------------------+
```

- **1 Katmanlı (Single-Tier):** Tek bir Root CA vardır ve son kullanıcı/sunucu sertifikalarını doğrudan imzalar. Root CA sürekli ağa açık olmak zorunda olduğu için risklidir; yalnızca küçük izole test ortamlarında tercih edilir.
- **2 Katmanlı (Two-Tier):** **Offline Root CA** + **Online Intermediate (Issuing) CA**. Kurumsal yapılarda (AD CS dahil) fiili standarttır. Root CA sertifika bastıktan sonra kapatılır; günlük işleri Intermediate CA yürütür. Intermediate CA ele geçerse Root üzerinden iptal edilip yenisi çıkarılabilir.
- **3 Katmanlı (Three-Tier):** **Offline Root CA** + **Policy CA** + **Issuing CA**. Çok büyük kurumlarda veya farklı uyumluluk/bölge politikalarını ayırmak gerektiğinde kullanılır. Operasyonel maliyeti daha yüksektir.

### 5. TLS El Sıkışmasında Sertifikanın Rolü
Bir tarayıcı veya istemci HTTPS (TLS) bağlantısı başlattığında, sunucu önce kendi sertifikasını ve varsa ara CA zincirini istemciye gönderir. İstemci, sertifikanın geçerlilik tarihini, bağlandığı sunucu adının `SAN` alanında bulunup bulunmadığını ve imza zincirinin güvendiği bir Root CA'ya ulaşıp ulaşmadığını doğrular. Bu kontroller geçilirse, sunucu el sıkışma verisini kendi private key'i ile imzalayarak sertifikanın gerçek sahibi olduğunu kanıtlar. Aksi halde sertifika herkese açık olduğu için herhangi biri başkasının sertifikasını kopyalayıp o sunucuymuş gibi davranabilirdi. Sahiplik kanıtlandıktan sonra iki taraf hızlı şifreleme için ortak bir oturum anahtarı (session key) üretir ve asıl trafik bu anahtar üzerinden akar.

---

## Terminoloji (TR-EN)

| Türkçe | İngilizce |
| :--- | :--- |
| Anahtar çifti | Key pair |
| Özel anahtar | Private key |
| Açık anahtar | Public key |
| Özet | Hash / message digest |
| Kendinden imzalı | Self-signed |
| Sertifika yetkilisi | Certification Authority (CA) |
| Güven zinciri | Chain of trust |
| Konu Alternatif Adı | Subject Alternative Name (SAN) |
| İptal listesi | Certificate Revocation List (CRL) |

---

## Çözümlü örnekler

Örnekler izole test dizini `/lab/pki/01-temel/` varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Gerçek üretim verisi, kurum adı veya parola kullanılmaz.

### Örnek 1: OpenSSL Sürümünü Kontrol Et

```bash
openssl version
```

**Beklenen (Örnek 1):** `OpenSSL 3.x.x ...` satırı. Sürüm 1.x ise `-noenc` yoktur (karşılığı `-nodes`); `-addext` yalnızca 1.1.1+ ile gelir. Bu seri OpenSSL 3.x hedefler.

### Örnek 2: 2048-bit RSA Private Key Üret ve Public Key'i Çıkar

OpenSSL 3.x'te `genrsa` ve `rsa` komutları da çalışır; ancak `genpkey` ve `pkey` algoritmadan bağımsız olduğu için tercih edilir:

> **Tahmin et:** `test.key` dosyasının ilk satırı ne olacak? Çıktıya bakmadan önce cevabını yaz.

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out test.key
chmod 600 test.key
openssl pkey -in test.key -pubout -out test.pub
```

Üretilen private key yapısını (yalnızca inceleme için) görüntüle:
```bash
openssl pkey -in test.key -text -noout | head -n 10
```

**Beklenen (Örnek 2):** `test.key` dosyası `-----BEGIN PRIVATE KEY-----` satırıyla başlar (PKCS#8 biçimi). `pkey -text` çıktısının ilk satırı `Private-Key: (2048 bit, 2 primes)` olur.

### Örnek 3: Dijital İmza Oluştur ve Doğrula

Private key ile bir test metnini imzalayıp public key ile doğrulayarak asimetrik imzanın nasıl çalıştığını gör:

```bash
echo "PKI Lab Test Mesaji" > mesaj.txt
openssl dgst -sha256 -sign test.key -out mesaj.sig mesaj.txt
openssl dgst -sha256 -verify test.pub -signature mesaj.sig mesaj.txt
```

> **Tahmin et:** Dosya içeriği değiştirildikten sonra aynı doğrulama komutu ne basar? Tahminini yaz, sonra beklenen çıktıyla karşılaştır.

Doğrulamanın bozulduğunu görmek için dosyayı değiştirip tekrar doğrula:
```bash
echo "Degistirilmis Mesaj" > mesaj.txt
openssl dgst -sha256 -verify test.pub -signature mesaj.sig mesaj.txt
```

**Beklenen (Örnek 3):** İlk doğrulama `Verified OK`, dosya değiştirildikten sonra `Verification Failure` basar. İmza, dosyanın o anki içeriğine bağlıdır; tek bayt değişse bile doğrulama düşer.

### Örnek 4: Self-Signed (Kendinden İmzalı) X.509 v3 Test Sertifikası Üret

Modül 03 ve 04'te CSR ve CA imzalama ayrı ele alınır. Burada yalnızca X.509 alanlarını görebilmek için tek adımda kendinden imzalı bir test sertifikası üretilir (`-addext` parametresi OpenSSL 1.1.1+ ve 3.x'te çalışır):

> **Tahmin et:** Bu sertifikada `Issuer` ve `Subject` alanları aynı mı olacak, farklı mı? Neden?

```bash
openssl req -new -x509 -sha256 \
  -key test.key \
  -out test.crt \
  -days 365 \
  -subj "/C=TR/O=PKI Lab/CN=web01.lab.local" \
  -addext "subjectAltName=DNS:web01.lab.local,DNS:web01" \
  -addext "basicConstraints=critical,CA:FALSE" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
  -addext "extendedKeyUsage=serverAuth"
```

### Örnek 5: Sertifika Alanlarını ve Anahtar Eşleşmesini İncele

Önce `Basic Constraints` değerinin doğru uygulandığını kontrol et (beklenen: tek satır ve `CA:FALSE`; `CA:TRUE` görünürse uzantı uygulanmamış demektir — aşağıdaki vaka bu tuzağı ele alır):
```bash
openssl x509 -in test.crt -text -noout | grep -A1 "Basic Constraints"
```

Sertifikanın tüm detaylarını oku:
```bash
openssl x509 -in test.crt -text -noout
```

Yalnızca özet başlıkları görmek için:
```bash
openssl x509 -in test.crt -noout -subject -issuer -dates -serial
```

Sertifikanın içindeki public key ile elimizdeki `test.key` dosyasının aynı çifte ait olduğunu doğrula (RSA ve ECDSA'da ortak çalışır):
```bash
openssl pkey -in test.key -pubout | openssl dgst -sha256
openssl x509 -in test.crt -pubkey -noout | openssl dgst -sha256
```

**Beklenen (Örnek 5):** `X509v3 Basic Constraints: critical` satırının altında `CA:FALSE` görünür. İki SHA-256 komutu **birebir aynı** özeti basar; bu, "sertifika bu anahtara ait" kanıtıdır ve Modül 03/05/07'de tekrar kullanılan temel kontroltür.

---

## Vaka (boz-onar): `CA:TRUE` Tuzağı

Bu vakada sertifika **kasıtlı bozulmuş** olarak gösterilir; belirti → teşhis → onar zinciri okunur. Bu senaryo, Modül 09'daki teşhis ağacının ilk tuğlasıdır.

**1) Bozuk durum — uzantılar hiç belirtilmeden self-signed sertifika üretilir:**
```bash
openssl req -new -x509 -sha256 -key test.key -out kirli.crt -days 365 \
  -subj "/C=TR/O=PKI Lab/CN=web01.lab.local"
```

**2) Belirti — ne oldu? Önce kendin tahmin et, sonra bak:**
```bash
openssl x509 -in kirli.crt -text -noout | grep -A1 "Basic Constraints"
```
OpenSSL 3.x'te `req -x509` varsayılan olarak `CA:TRUE` ekler (`DOĞRULANMALI` — sürüme göre çıktıda `CA:TRUE` veya uzantının hiç olmadığı görülebilir; ikisi de bu vakanın konusu).

**3) Teşhis — neden tehlikeli?**
`CA:TRUE` olan bir sertifika, teknik olarak başka sertifikalar imzalayabilen bir "CA" demektir. Sunucu sertifikasında bu değer kalırsa:
- Sertifikayı ele geçiren biri onunla alt sertifikalar imzalamayı deneyebilir,
- Bazı istemci/zincir doğrulama yolları beklenmedik davranır.
Sertifikada `CA:FALSE` zorunluluğunun gerekçesi burada görünür.

**4) Onar — doğru komut ve farkın kanıtı:**
Örnek 4'teki `-addext`'li komut (`test.crt` üzerine yazar) yeniden uygulanmış kabul edilir; iki dosya yan yana karşılaştırılır:
```bash
openssl x509 -in kirli.crt -noout -text | grep -A1 "Basic Constraints"
openssl x509 -in test.crt  -noout -text | grep -A1 "Basic Constraints"
```
`kirli.crt` geçici bir örnek dosyasıdır; doğru olan `test.crt`'dir.

---

## Beklenen çıktı (toplu özet)

1. **`openssl version`**:
   ```text
   OpenSSL 3.x.x ...
   ```
2. **İmza doğrulama (`Örnek 3`)**:
   - İlk `dgst -verify` çıktısı:
     ```text
     Verified OK
     ```
   - Dosya değiştirildikten sonraki `dgst -verify` çıktısı:
     ```text
     Verification Failure
     ```
3. **Sertifika inceleme (`Örnek 5`)**:
   - `Version: 3 (0x2)` görünür.
   - `Issuer` ve `Subject` değerleri aynıdır (`C = TR, O = PKI Lab, CN = web01.lab.local`), çünkü sertifika kendinden imzalıdır.
   - `X509v3 extensions` altında `Subject Alternative Name`, `Basic Constraints: critical (CA:FALSE)`, `Key Usage` ve `Extended Key Usage (TLS Web Server Authentication)` yer alır.
   - Anahtar eşleşme komutlarının ikisi de **birebir aynı SHA-256 özetini** basar (çıktıdaki algoritma etiketi OpenSSL 3.x alt sürümüne göre `SHA2-256(stdin)= ...` veya `SHA256(stdin)= ...` olabilir).

---

## Sık hatalar

- **Git Bash / MSYS2 yol dönüşümü hatası (Windows):** Windows'ta Git Bash kullanıyorsan `-subj "/C=TR/..."` ifadesi Bash tarafından `C:/Program Files/Git/...` yoluna dönüştürülür. Çözüm: Komutun başına `MSYS_NO_PATHCONV=1` ekle veya PowerShell / WSL kullan.
- **SAN olmadan sadece CN yazmak:** Eski OpenSSL örneklerinden kopyalanan komutlarda `-addext "subjectAltName=..."` unutulur. Modern Chrome/Edge ve Windows servisleri SAN olmayan sertifikayı güvenilir olsa bile reddeder.
- **OpenSSL sürüm farkı:** Eski OpenSSL 1.0.2 sürümlerinde `-addext` parametresi yoktur; yalnızca config dosyası (`-config`) ile uzantı eklenebilir. Bu seride OpenSSL 3.x hedeflenmektedir.
- **Private key ile public key karıştırmak:** `.key` dosyası sunucu dışına çıkarılmaz; paylaşılacak olan `.crt` veya `.pub` dosyasıdır.

---

Modül 01'de `web01.lab.local` için örnek `test.key` ve `test.crt` dosyaları üretilir. Modül 02'de (Dosya Formatları ve Dönüşümler) farklı sistemlerin aynı içeriği neden `.cer`, `.der`, `.pfx` veya `.p7b` olarak istediği ve bunların OpenSSL 3.x ile kayıpsız dönüşümü ele alınır.

---

## Kaynaklar

- OpenSSL Man Sayfaları (`man 1 openssl-genpkey`, `man 1 openssl-pkey`, `man 1 openssl-dgst`, `man 1 openssl-req`, `man 1 openssl-x509`): `https://docs.openssl.org/3.0/man1/`
- NIST FIPS 180-4 — *Secure Hash Standard (SHA-256 ailesi)*: `https://csrc.nist.gov/publications/detail/fips/180/4/final`
- IETF RFC 5280 — *Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile*: `https://datatracker.ietf.org/doc/html/rfc5280`
