# Modül 02: Dosya Formatları ve Dönüşümler

## Hedef

Bu modülün sonunda:
- Dosya uzantısı (`.crt`, `.cer`, `.pem`, `.key`, `.csr`, `.pfx`, `.p7b`) ile gerçek kodlama biçimi (**PEM**, **DER**, **PKCS#12**, **PKCS#7**) arasındaki farkı ayırt etmeyi,
- Bir sertifika veya anahtar dosyasının hangi formatta olduğunu içeriğine bakarak tespit etmeyi,
- OpenSSL 3.x ile PEM, DER, PFX ve P7B formatları arasında kayıpsız dönüşümün nasıl yapıldığını,
- OpenSSL 3.x ve Windows arasındaki PFX şifreleme uyumluluğu farklarını yönetmeyi,
- Java KeyStore (JKS) ile PKCS#12 arasındaki dönüşümün `keytool` ile nasıl yapıldığını

öğrenmiş olacaksın.

---

## Kavram

PKI'da en sık kafa karışıklığı, **dosya uzantısı** ile **dosya formatının** aynı şey sanılmasından çıkar. Örneğin Windows'tan dışa aktarılan bir `.cer` dosyası bazen metin (PEM), bazen ikili (DER) olabilir.

### Kodlama ve Konteyner Biçimleri

| Format | Yapı | İçerik | Nerede Görülür? |
| :--- | :--- | :--- | :--- |
| **PEM** | Metin (Base64), `-----BEGIN ...-----` başlık/altlık | Tekli veya birleşik cert, CSR, private key | Linux, Apache/Nginx, OpenSSL, vCenter |
| **DER** | İkili (Binary ASN.1), okunabilir metin değildir | Genelde tek bir sertifika veya private key | Windows `.cer` export, Java/bazı cihazlar |
| **PKCS#12** | Şifreli ikili konteyner (`.pfx` / `.p12`) | **Private key + sertifika (+ CA zinciri)** | Windows IIS, LDAPS, VMware/API import |
| **PKCS#7** | İkili veya Base64 zincir paketi (`.p7b` / `.p7c`) | Sertifika + CA zinciri (**private key içermez**) | Windows/AD CS sertifika indirme, Java |

### Uzantıların Pratik Anlamı

- **`.key`**: Private key (genelde PEM). Kesinlikle gizli tutulur.
- **`.csr`**: İmza talebi (Certificate Signing Request — Modül 03). Public key + kimlik bilgisi içerir, private key içermez.
- **`.crt` / `.cer`**: Sertifika dosyası. Çoğunlukla `.crt` PEM, Windows tarafında `.cer` DER olur; ancak tersi de mümkündür.
- **`.pem`**: Kodlama biçimini vurgulayan genel uzantı. İçinde yalnızca cert de olabilir, cert + zincir veya key de olabilir.
- **`.der`**: Binary formatta sertifika veya anahtar.
- **`.pfx` / `.p12`**: PKCS#12 konteyneri. Parola ile korunur; taşıma sırasında private key'i güvenli tutar.
- **`.jks` / `.jceks`**: Java KeyStore — Java'ya özgü anahtar/sertifika deposu. OpenSSL bu formatı okuyamaz/yazamaz; dönüşüm `keytool` ile yapılır (Örnek 7).
- **`.sst`**: Microsoft Serialized Certificate Store — Windows'ta sertifika deposu taşıma biçimi (certutil tarafı, Modül 05).
- **`.asc`**: Genelde PGP/GPG ASCII armor uzantısıdır; X.509 sertifikası değildir. İçeriğin ilk satırına bakmadan format varsayma.

---

## Çözümlü örnekler

Örnekler izole test dizini `/lab/pki/02-formatlar/` varsayımıyla yazılmıştır; Modül 01'in test dosyaları girdi kabul edilir.

### Örnek 1: İçeriği İncele (PEM Başlıkları)

Linux (bash) veya WSL:
```bash
cp ../01-temel/test.key ../01-temel/test.crt .
head -n 3 test.crt
head -n 3 test.key
```

*(Windows PowerShell için: `Copy-Item ..\01-temel\test.key, ..\01-temel\test.crt .`, `Get-Content test.crt -TotalCount 3`.)*

Başlangıçta `-----BEGIN CERTIFICATE-----` ve `-----BEGIN PRIVATE KEY-----` satırlarını görüyorsan her iki dosya da **PEM** formatındadır.

### Örnek 2: Sertifikayı PEM <-> DER Arasında Dönüştür

PEM sertifikayı binary DER formatına (Windows'ta sık kullanılan `.cer` biçimine eşdeğer) çevir:
```bash
openssl x509 -in test.crt -outform DER -out test.der
```

DER dosyası metin editöründe okunmaz; OpenSSL'e `-inform DER` vererek içeriğini kontrol et:
```bash
openssl x509 -in test.der -inform DER -noout -subject -issuer -dates
```

DER dosyasını tekrar PEM'e çevir ve orijinalle karşılaştır:
```bash
openssl x509 -in test.der -inform DER -outform PEM -out test-from-der.pem
diff -u test.crt test-from-der.pem
```

*(Windows PowerShell'de `diff` yerine `Compare-Object (Get-Content test.crt) (Get-Content test-from-der.pem)` kullanabilirsin.)*

### Örnek 3: Private Key'i PEM <-> DER Arasında Dönüştür

OpenSSL 3.x'te anahtar dönüşümlerinde `rsa` yerine algoritma bağımsız `pkey` kullanılır:
```bash
openssl pkey -in test.key -outform DER -out test.key.der
openssl pkey -in test.key.der -inform DER -outform PEM -out test-from-der.key
diff -u test.key test-from-der.key
```

### Örnek 4: PEM (Key + Cert) -> PFX (PKCS#12) Oluştur ve İncele

Windows IIS veya başka bir sisteme private key + sertifikayı birlikte taşımak için `.pfx` üret. Komut etkileşimli olarak geçici bir **export parolası** sorar (komut satırına parola yazma):

```bash
openssl pkcs12 -export \
  -in test.crt \
  -inkey test.key \
  -name "web01-lab" \
  -out test.pfx
```

> **OpenSSL 3.x vs Windows Notu (man openssl-pkcs12 ile doğrulandı):** OpenSSL 3.x varsayılan olarak PFX dosyalarını AES-256-CBC + PBKDF2 (PBES2) ile şifreler. Windows Server 2022 bunu doğrudan açar; ancak eski Windows Server sürümlerinde (güncellenmemiş 2016/2019) veya eski cihazlarda içe aktarma sırasında **"girilen parola yanlış"** hatası alınabilir. Böyle bir hedef sistem için `-legacy` bayrağı eklenir (`openssl pkcs12 -export -legacy ...`). Bu bayrak, PFX'i **üreten** OpenSSL 3.x tarafında `legacy` provider'ın yüklü olmasını gerektirir; hedef Windows sisteminde OpenSSL yoktur ve böyle bir gereksinimi olmaz. Not: OpenSSL 3.x ile eski (legacy) algoritmalarla üretilmiş bir PFX'i **okurken** de aynı bayrak gerekir (`openssl pkcs12 -legacy -in eski.pfx ...`).

Üretilen PFX'in içindeki sertifika ve öznitelikleri (private key basmadan) incele:
```bash
openssl pkcs12 -in test.pfx -info -nokeys
```

### Örnek 5: PFX İçinden Sertifika ve Private Key Çıkar

Sadece leaf (yaprak) sertifikayı PEM olarak çıkar:
```bash
openssl pkcs12 -in test.pfx -clcerts -nokeys -out extracted.crt
```

Private key'i PEM olarak çıkar (inceleme için parolasız çıkarmak adına OpenSSL 3.x'te `-noenc` kullanılır; OpenSSL 1.1.1'de bunun karşılığı `-nodes` idi):
```bash
openssl pkcs12 -in test.pfx -nocerts -noenc -out extracted.key
chmod 600 extracted.key
```

*(Üretim ortamında key'i dışarı alırken `-noenc` kullanma; OpenSSL'in yeni bir koruma parolası sormasına izin ver.)*

Çıkarılan anahtar ve sertifikanın eşleştiğini doğrula:
```bash
openssl pkey -in extracted.key -pubout | openssl dgst -sha256
openssl x509 -in extracted.crt -pubkey -noout | openssl dgst -sha256
```

### Örnek 6: PKCS#7 (`.p7b`) Paketleme ve Çıkarma

AD CS'ten zincir indirirken sık karşılaşacağın `.p7b` formatını üretip içindeki sertifikaları PEM'e çevir (`.p7b` private key içermez):
```bash
openssl crl2pkcs7 -nocrl -certfile test.crt -out test.p7b
openssl pkcs7 -print_certs -in test.p7b -out test-from-p7b.pem
head -n 5 test-from-p7b.pem
```

### Örnek 7: PKCS#12 -> JKS Dönüşümü (keytool, isteğe bağlı — Java kurulu ortam)

Tomcat gibi Java uygulamaları veya JKS isteyen cihaz arayüzleri için Örnek 4'ün PFX'i Java KeyStore'a taşınır. `keytool` JDK ile gelir; komut kaynak ve hedef depo parolalarını etkileşimli sorar (komut satırına parola yazma):

```bash
keytool -importkeystore \
  -srckeystore test.pfx -srcstoretype PKCS12 \
  -destkeystore test.jks -deststoretype JKS
```

**Beklenen (Örnek 7):** `Importing keystore test.pfx to test.jks...` ve `Entry for alias web01-lab successfully imported.` satırları; JKS hedefli dönüşümde "JKS keystore uses a proprietary format" uyarısı normaldir. Doğrulama:

```bash
keytool -list -keystore test.jks -storetype JKS
```

Çıktıda `Keystore type: JKS` ve `web01-lab` alias'lı `PrivateKeyEntry` (Certificate chain length: 1) görünür.

> **Not:** JKS Java'ya özgüdür ve farklı keystore tipleri birbiriyle uyumlu değildir. JDK 9+ varsayılan keystore tipi **PKCS12**'dir (`keystore.type=pkcs12`); yeni projede hedef uygulama açıkça JKS istemiyorsa PKCS#12 tercih edilir — bu durumda dönüşüm gerekmez, PFX doğrudan kullanılır.

---

## Vaka (boz-onar): DER `.cer` Dosyası PEM Sanılır

Bu vakada Windows'tan dışa aktarılan ikili bir `.cer` dosyasının PEM sanılıp açılamaması okunur; belirti → teşhis → onar zinciri, Modül 09'un format/zincir kontrollerinin ilk provasıdır.

**1) Bozuk durum — DER içerik `.cer` uzantısıyla gelir:**
Örnek 2'de üretilen `test.der` dosyası `export.cer` olarak yeniden adlandırılmış kabul edilir (içerik DER, uzantı `.cer`).

**2) Belirti — PEM varsayılanıyla açılmaya çalışılır:**
```bash
openssl x509 -in export.cer -noout -subject
```
> **Tahmin et:** Komut hangi hatayı basar? Uzantı `.cer` olduğu halde neden okunmaz?

**Beklenen:** `unable to load certificate` / `Expecting: TRUSTED CERTIFICATE` benzeri hata — OpenSSL varsayılan olarak PEM bekler, içerik DER'dir.

**3) Teşhis — uzantıya değil içeriğe bak:**
```bash
head -n 1 export.cer
```
PEM ise `-----BEGIN CERTIFICATE-----` görünür; DER ise okunabilir metin yoktur (ikili). Bu, Örnek 1'deki başlık kontrolünün aynısıdır.

**4) Onar — `-inform DER` ile oku ve PEM'e çevir:**
```bash
openssl x509 -in export.cer -inform DER -noout -subject -issuer -dates
openssl x509 -in export.cer -inform DER -outform PEM -out export.pem
```
**Beklenen:** Subject/issuer/tarihler okunur; `export.pem` `-----BEGIN CERTIFICATE-----` ile başlar. Ders: formatı uzantı değil içerik belirler (Kavram tablosu).

---

## Beklenen çıktı (toplu özet)

1. **PEM kontrolü (`Örnek 1`)**: Dosyanın ilk satırı `-----BEGIN CERTIFICATE-----` veya `-----BEGIN PRIVATE KEY-----` olur.
2. **PEM <-> DER dönüşümü (`Örnek 2 ve 3`)**: `diff -u` (veya `Compare-Object`) hiçbir fark üretmez; dönüşüm tamamen kayıpsızdır. `test.der` boyut olarak `test.crt`'den daha küçüktür.
3. **PFX inceleme (`Örnek 4`)**: `MAC: sha256`, `friendlyName: web01-lab` ve sertifika özeti görüntülenir.
4. **PFX'ten çıkarma ve eşleşme (`Örnek 5`)**: `extracted.key` ve `extracted.crt` için alınan SHA-256 public key özetleri birebir aynıdır.
5. **PKCS#7 (`Örnek 6`)**: `test-from-p7b.pem` içinde `subject=...` ve `issuer=...` açıklama satırlarının ardından `-----BEGIN CERTIFICATE-----` bloğu yer alır.
6. **PKCS#12 -> JKS (`Örnek 7`)**: `Entry for alias web01-lab successfully imported.`; `keytool -list` çıktısında `Keystore type: JKS` ve `PrivateKeyEntry`.
7. **Vaka (DER `.cer`)**: PEM varsayılanıyla `unable to load certificate` → içerik DER tespiti → `-inform DER` ile okuma + PEM dönüşümü.

---

## Sık hatalar

- **Uzantıya göre format varsaymak:** `.cer` uzantılı dosyayı körü körüne `openssl x509 -in dosya.cer` ile açmaya çalışmak; dosya DER ise `unable to load certificate` / `Expecting: TRUSTED CERTIFICATE` hatası verir. Çözüm: İlk 2 satıra bakıp DER ise `-inform DER` eklemek.
- **PFX içine ara CA (Intermediate) sertifikasını eklemeyi unutmak:** İleride 2 katmanlı CA kullandığında `openssl pkcs12 -export` komutuna `-certfile chain.crt` eklemezsen istemciler zinciri tamamlayamayabilir.
- **Windows <-> Linux satır sonu (CRLF) bozulması:** PEM dosyalarını Windows Not Defteri veya yanlış FTP moduyla taşırken fazladan boşluk/karakter eklenmesi OpenSSL veya Nginx'te `PEM routines:no start line` hatasına yol açar.
- **OpenSSL 3.x PFX şifreleme uyumsuzluğu:** Güncellenmemiş Windows Server 2016/2019 veya eski appliance'larda AES256-SHA256 PFX reddedilir; hedef sistemin desteklediği şifreleme profiline göre üretmek gerekir.

---

Format ayrımı bu modülle netleşir: uzantı değil içerik belirleyicidir ve dönüşümler kayıpsızdır. Modül 03'te (CSR Akışı ve Sertifika Talebi) bu dosyaların CA'ya giden talep paketine (PKCS#10 CSR) nasıl dönüştüğü ve çoklu SAN içeren bir talebin OpenSSL config ile üretimi ele alınır.

---

## Kaynaklar

- OpenSSL Man — *openssl-x509* (`-inform`/`-outform`, PEM/DER dönüşümü): `https://docs.openssl.org/3.0/man1/openssl-x509/`
- OpenSSL Man — *openssl-pkcs12* (`-export`, `-legacy`, PFX üretimi/okuma): `https://docs.openssl.org/3.0/man1/openssl-pkcs12/`
- OpenSSL Man — *openssl-pkcs7* / *crl2pkcs7* (`.p7b` paketleme): `https://docs.openssl.org/3.0/man1/openssl-pkcs7/`
- Oracle — *keytool* (`-importkeystore`, `-list`; JDK 9+ varsayılan PKCS12): `https://docs.oracle.com/en/java/javase/17/docs/specs/man/keytool.html`
- IETF RFC 5280 — *Internet X.509 PKI Certificate and CRL Profile*: `https://datatracker.ietf.org/doc/html/rfc5280`
