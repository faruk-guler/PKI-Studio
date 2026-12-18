# Modül 04: OpenSSL ile Root + Intermediate CA

## Giriş

Kendi **özel CA'nı** OpenSSL ile kurmayı anlatır: çevrimdışı bir Root CA, onun imzaladığı Intermediate CA ve onun imzaladığı sunucu sertifikaları. Sonraki modüllerde bu CA bir girdi olarak yeniden kullanılır.

**Ne zaman bu modüle gelirsin:**
- İç ağında kendi CA'nı kurmak istiyorsan,
- Neden "Root + Intermediate" ayrımı yapıldığını öğrenmek istiyorsan,
- Bir sunucu için sertifika imzalayıp zinciri doğrulamak istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Root CA** | Zincirin en tepesi; güvenin kaynağı. Mümkünse çevrimdışı tutulur |
| **Intermediate CA** | Root tarafından imzalanan ve günlük sertifika basan ara CA |
| **`pathlen`** | Bir CA'nın altında kaç CA katmanı daha olabileceğini sınırlayan değer |
| **`fullchain`** | Sunucunun istemciye sunduğu sertifika + ara CA dosyası |
| **CRL** | İptal edilen sertifikaların listesi |
| **`copy_extensions`** | CSR'daki SAN'ın imzalı sertifikaya taşınmasını sağlayan CA ayarı |
| **`openssl ca`** | OpenSSL'in CA olarak imzalama ve iptal komutu; `index.txt` ve `serial` dosyalarıyla çalışır |

**Önkoşul:** Modül 01–03.

---

## Hedef

Bu modülün sonunda:
- 1, 2 ve 3 katmanlı CA mimarilerinin güvenlik ve operasyon gerekçelerini,
- İzole bir **Root CA + Intermediate CA** dizin ve config yapısının nasıl kurulduğunu,
- Modül 03'teki CSR'ın Intermediate CA ile imzalanmasını ve `SAN` uzantılarının korunmasını,
- Sunucu tam zincir (`fullchain`) dosyasının oluşturulmasını, `openssl verify` ile zincir ve **CRL (iptal listesi)** doğrulamasını

öğrenmiş olacaksın.

---

## Kavram

### Neden Intermediate CA (2 Katmanlı Mimari)?
Root CA anahtarı tüm PKI güveninin temelidir. Doğrudan son sunuculara sertifika basmak için kullanılırsa çevrimiçi (ağa açık) kalmak zorunda olur:
- **Root CA sızarsa:** Kurumdaki tüm sistemlerde Trusted Root sertifikasını acilen kaldırman ve tüm sertifikaları sıfırdan yenilemen gerekir.
- **Intermediate CA sızarsa:** Root CA açılır, yalnızca o Intermediate CA sertifikası **CRL ile iptal edilir** ve yeni bir Intermediate CA çıkarılır. Root güveni bozulmaz.

### `pathlen` Kısıtı Nedir?
Bir CA sertifikasındaki `Basic Constraints` alanında `pathlen` değeri, o CA'nın altında kaç katman daha CA olabileceğini sınırlar:
- Root CA'da `CA:TRUE` bulunur (bu modülün config'inde pathlen yoktur). İstenirse 2 katmanlı tasarımı kilitlemek için `CA:TRUE, pathlen:1` yazılabilir.
- Intermediate CA'da `CA:TRUE, pathlen:0` konur. Böylece Intermediate CA yalnızca son sunucu/kullanıcı sertifikası (`CA:FALSE`) basabilir; kendisi yeni bir alt CA imzalayamaz.

---

## Çözümlü örnekler

Örnekler izole test dizini `/lab/pki/04-ca/` varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Örneklerdeki göreli yollar `/lab/pki/04-ca/` dizini esaslıdır. Gerçek kurum adı veya üretim parolası kullanılmaz; örnekteki anahtar parolaları yalnızca temsilî test içindir.

*(Windows PowerShell ile çalışıyorsan aşağıdaki `/lab/pki/04-ca` yollarını `C:/lab/pki/04-ca` şeklinde eğik çizgiyle yaz; OpenSSL config dosyaları Windows'ta `/` yol ayracıyla sorunsuz çalışır.)*

### Örnek 1: Root ve Intermediate CA Dizin İskeletini Kur

```bash
mkdir -p /lab/pki/04-ca/root-ca/{certs,crl,newcerts,private}
mkdir -p /lab/pki/04-ca/inter-ca/{certs,crl,csr,newcerts,private}

chmod 700 /lab/pki/04-ca/root-ca/private /lab/pki/04-ca/inter-ca/private

touch /lab/pki/04-ca/root-ca/index.txt
echo 1000 > /lab/pki/04-ca/root-ca/serial
echo 1000 > /lab/pki/04-ca/root-ca/crlnumber

touch /lab/pki/04-ca/inter-ca/index.txt
echo 1000 > /lab/pki/04-ca/inter-ca/serial
echo 1000 > /lab/pki/04-ca/inter-ca/crlnumber
```

### Örnek 2: Root CA Yapılandırma Dosyasını (`openssl-root.cnf`) Yaz

`/lab/pki/04-ca/root-ca/openssl-root.cnf` dosyasını oluştur:

```ini
[ca]
default_ca = CA_default

[CA_default]
dir               = /lab/pki/04-ca/root-ca
certs             = $dir/certs
crl_dir           = $dir/crl
new_certs_dir     = $dir/newcerts
database          = $dir/index.txt
serial            = $dir/serial
crlnumber         = $dir/crlnumber
crl               = $dir/crl/root-ca.crl
private_key       = $dir/private/root-ca.key
certificate       = $dir/certs/root-ca.crt
default_md        = sha256
default_days      = 3650
default_crl_days  = 30
preserve          = no
unique_subject    = no
policy            = policy_strict

[policy_strict]
countryName             = match
stateOrProvinceName     = match
organizationName        = match
organizationalUnitName  = optional
commonName              = supplied

[req]
default_bits        = 4096
distinguished_name  = req_distinguished_name
string_mask         = utf8only
default_md          = sha256
x509_extensions     = v3_ca
prompt              = no

[req_distinguished_name]
C  = TR
ST = Istanbul
O  = PKI Lab
CN = PKI Lab Root CA

[v3_ca]
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints       = critical, CA:true
keyUsage               = critical, digitalSignature, cRLSign, keyCertSign

[v3_intermediate_ca]
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints       = critical, CA:true, pathlen:0
keyUsage               = critical, digitalSignature, cRLSign, keyCertSign
```

### Örnek 3: Root CA Anahtarını ve Sertifikasını Üret

Root CA anahtarını 4096-bit RSA ve AES-256 parolalı olarak üret:
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -aes-256-cbc -out root-ca/private/root-ca.key
chmod 400 root-ca/private/root-ca.key
```

Root CA self-signed sertifikasını oluştur (10 yıl / 3650 gün):
```bash
openssl req -config root-ca/openssl-root.cnf \
  -key root-ca/private/root-ca.key \
  -new -x509 -days 3650 -sha256 \
  -extensions v3_ca \
  -out root-ca/certs/root-ca.crt
```

### Örnek 4: Intermediate CA Yapılandırma Dosyasını (`openssl-inter.cnf`) Yaz

`/lab/pki/04-ca/inter-ca/openssl-inter.cnf` dosyasını oluştur. Burada sunucu sertifikalarını imzalarken CSR içindeki `SAN` listesini alabilmek için `copy_extensions = copy` kullanılır (`[server_cert]` içinde tanımlı `basicConstraints`, `keyUsage` ve `extendedKeyUsage` alanları CA tarafından zorlanır, CSR bunları ezemez):

```ini
[ca]
default_ca = CA_default

[CA_default]
dir               = /lab/pki/04-ca/inter-ca
certs             = $dir/certs
crl_dir           = $dir/crl
new_certs_dir     = $dir/newcerts
database          = $dir/index.txt
serial            = $dir/serial
crlnumber         = $dir/crlnumber
crl               = $dir/crl/inter-ca.crl
private_key       = $dir/private/inter-ca.key
certificate       = $dir/certs/inter-ca.crt
default_md        = sha256
default_days      = 365
default_crl_days  = 30
preserve          = no
unique_subject    = no
copy_extensions   = copy
policy            = policy_loose

[policy_loose]
countryName             = optional
stateOrProvinceName     = optional
localityName            = optional
organizationName        = optional
organizationalUnitName  = optional
commonName              = supplied

[req]
default_bits        = 4096
distinguished_name  = req_distinguished_name
string_mask         = utf8only
default_md          = sha256
prompt              = no

[req_distinguished_name]
C  = TR
ST = Istanbul
O  = PKI Lab
CN = PKI Lab Intermediate CA 01

[server_cert]
basicConstraints       = critical, CA:FALSE
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid,issuer:always
keyUsage               = critical, digitalSignature, keyEncipherment
extendedKeyUsage       = serverAuth

[crl_ext]
authorityKeyIdentifier = keyid:always
```

### Örnek 5: Intermediate CA Üret ve Root CA ile İmzala

Intermediate CA private key ve CSR'ını oluştur:
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -aes-256-cbc -out inter-ca/private/inter-ca.key
chmod 400 inter-ca/private/inter-ca.key

openssl req -config inter-ca/openssl-inter.cnf \
  -new -sha256 \
  -key inter-ca/private/inter-ca.key \
  -out inter-ca/csr/inter-ca.csr
```

Intermediate CSR'ı Root CA ile imzala (5 yıl / 1825 gün):
```bash
openssl ca -config root-ca/openssl-root.cnf \
  -extensions v3_intermediate_ca \
  -days 1825 -notext -md sha256 \
  -in inter-ca/csr/inter-ca.csr \
  -out inter-ca/certs/inter-ca.crt
```

*(Onay sorularında içeriği kontrol edip `y` yanıtı ver.)*

### Örnek 6: Sunucu CSR'ını (`app01.csr`) İmzala ve Fullchain Oluştur

Modül 03'teki `app01.csr` dosyasını Intermediate CA ile imzala:
```bash
openssl ca -config inter-ca/openssl-inter.cnf \
  -extensions server_cert \
  -days 365 -notext -md sha256 \
  -in ../03-csr/app01.csr \
  -out inter-ca/certs/app01.crt
```

SAN alanlarının taşındığını ve `CA:FALSE` olduğunu kontrol et:
```bash
openssl x509 -in inter-ca/certs/app01.crt -noout -text | grep -A 3 -E "Basic Constraints|Subject Alternative Name"
```

Web sunucuları (Nginx vb.) için yaprak + ara CA birleşik `fullchain` dosyası üret:
```bash
cat inter-ca/certs/app01.crt inter-ca/certs/inter-ca.crt > inter-ca/certs/app01-fullchain.crt
```

### Örnek 7: Zincir Doğrulaması ve CRL (İptal) Testi Yap

Önce sertifika zincirini doğrula (`-CAfile` yalnızca Root CA, `-untrusted` ise Intermediate CA olmalı; çünkü gerçek istemci yalnızca Root'a güvenir):
```bash
openssl verify -CAfile root-ca/certs/root-ca.crt -untrusted inter-ca/certs/inter-ca.crt inter-ca/certs/app01.crt
```

Intermediate CA için ilk CRL dosyasını üret ve incele:
```bash
openssl ca -config inter-ca/openssl-inter.cnf -gencrl -out inter-ca/crl/inter-ca.crl
openssl crl -in inter-ca/crl/inter-ca.crl -noout -text
```

İptal akışını göstermek için `app01.crt` sertifikası iptal edilir (`revoke`), yeni CRL üretilir ve `-crl_check` ile doğrulanır:
```bash
openssl ca -config inter-ca/openssl-inter.cnf -revoke inter-ca/certs/app01.crt -crl_reason keyCompromise
openssl ca -config inter-ca/openssl-inter.cnf -gencrl -out inter-ca/crl/inter-ca.crl
openssl verify -crl_check -CAfile root-ca/certs/root-ca.crt -untrusted inter-ca/certs/inter-ca.crt -CRLfile inter-ca/crl/inter-ca.crl inter-ca/certs/app01.crt
```

*(İsteğe bağlı: `index.txt` dosyasını açarak geçerli `V` ve iptal edilmiş `R` kayıtlarının nasıl tutulduğunu incele.)*

### Örnek 8: `app01` İçin Yeni Anahtar ve Sertifika Üret (Sonraki Modüller İçin)

Örnek 7'de iptal edilen `app01.crt` artık **geçersizdir**; Modül 05 ve sonraki modüllerin örnekleri bu sertifikayı kullanamaz. İptal gösteriminden sonra aynı kimlikle yeni bir anahtar + CSR üretilip yeniden imzalanır:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ../03-csr/app01.key
chmod 600 ../03-csr/app01.key
openssl req -new -key ../03-csr/app01.key -out ../03-csr/app01.csr -config ../03-csr/app01.cnf
openssl ca -config inter-ca/openssl-inter.cnf \
  -extensions server_cert \
  -days 365 -notext -md sha256 \
  -in ../03-csr/app01.csr \
  -out inter-ca/certs/app01.crt
```

Yeni sertifikayı doğrula ve fullchain'i tazele:
```bash
openssl verify -CAfile root-ca/certs/root-ca.crt -untrusted inter-ca/certs/inter-ca.crt inter-ca/certs/app01.crt
cat inter-ca/certs/app01.crt inter-ca/certs/inter-ca.crt > inter-ca/certs/app01-fullchain.crt
```

*(Not: `unique_subject = no` olduğu için aynı Subject ile ikinci kayıt `index.txt`'ye sorunsuz eklenir; yeni sertifika farklı bir seri numarası alır. İptal edilen eski sertifikanın kaydı `index.txt` içinde `R` olarak görünmeye devam eder — bu, iptal geçmişinin doğru davranışıdır.)*

### Örnek 9: Ek Profiller — İstemci, OCSP İmzalama ve CDP/AIA

Örnek 4'teki `openssl-inter.cnf` sunucu profilini içerir. Başka sertifika türleri için aynı anahtarlar `[server_cert]` benzeri ek bölümler olarak eklenir (`openssl ca -extensions ...` ile seçilir). Aşağıda hızlı deneme için `-extfile` ile verilen üç profil var:

```ini
# client.ext — kullanıcı/cihaz kimlik doğrulama (mTLS, e-posta)
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=clientAuth,emailProtection

# ocsp.ext — OCSP yanıtlayıcı imzalama sertifikası (Modül 11)
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=critical,OCSPSigning

# cdp.ext — sunucu sertifikasına iptal listesi ve CA adresi yazmak
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:app01.lab.local
crlDistributionPoints=URI:http://pki.lab.local/crl/inter-ca.crl
authorityInfoAccess=caIssuers;URI:http://pki.lab.local/inter-ca.crt,OCSP;URI:http://ocsp.lab.local
```
```bash
openssl x509 -req -in c.csr -CA inter-ca.crt -CAkey inter-ca.key -CAcreateserial -days 30 -extfile client.ext -out c.crt
openssl x509 -in c.crt -noout -ext extendedKeyUsage
openssl x509 -in w.crt -noout -ext crlDistributionPoints,authorityInfoAccess
openssl verify -CAfile inter-ca.crt -purpose sslclient c.crt     # OK
openssl verify -CAfile inter-ca.crt -purpose sslserver c.crt     # error 26: unsuitable certificate purpose
```
**Beklenen (denendi, tek kademeli test CA'sıyla):** İstemci sertifikasında `TLS Web Client Authentication, E-mail Protection`, OCSP sertifikasında `OCSP Signing` (critical), CDP/AIA sertifikada `CRL Distribution Points` ve `Authority Information Access` olarak görünür. İstemci sertifikası `sslclient` amacıyla `OK`, `sslserver` amacıyla `error 26` verir; EKU'nun gerçekten işlediğinin kanıtı budur. CDP/AIA adresleri istemcilerin iptal ve ara CA sorgusunu nereden yapacağını söyler (Modül 05/06/10). Sertifikaya `nsCertType` / `nsComment` yazmak gerekmez; bunlar eski Netscape uzantılarıdır ve günümüzde işlevsizdir.

**OpenSSL'in yapılandırma dosyası nerede?** Dosya belirtmediğinde OpenSSL varsayılanını kullanır; yeri `openssl version -d` (`OPENSSLDIR`) ile görülür. Bu setteki komutlar `-config` ile kendi dosyalarını verdiği için sistem dosyasına bağımlı değildir.

---

## Beklenen çıktı (toplu özet)

1. **Zincir doğrulama (`Örnek 7` ilk `verify`)**:
   ```text
   inter-ca/certs/app01.crt: OK
   ```
2. **İptal öncesi CRL (`Örnek 7`)**: `No Revoked Certificates.` satırı görünür.
3. **İptal sonrası `openssl verify -crl_check` (`Örnek 7`)**:
   ```text
   error 23 at 0 depth lookup: certificate revoked
   ```
   *(Not: `-crl_check_all` yerine `-crl_check` kullanıldı; `-crl_check_all` Root CA için de ayrı bir CRL ister.)*
4. **`index.txt` içeriği**: İptal sonrası satırın başı `V` (Valid) yerine `R` (Revoked) olarak güncellenir ve iptal tarihi eklenir.
5. **Yeniden imzalama (`Örnek 8`)**: Yeni `app01.crt` için `openssl verify` çıktısı `inter-ca/certs/app01.crt: OK` olur; `index.txt` artık biri `R` (eski) biri `V` (yeni) iki `app01` kaydı içerir.
6. **Örnek 9:** (Denendi) `client.ext`, `ocsp.ext`, `cdp.ext` ile istemci/OCSP/CDP-AIA'lı sertifikalar; `sslclient` amacı `OK`, `sslserver` amacı `error 26`.

---

## Sık hatalar

- **`copy_extensions = copy` unutmak:** `openssl ca` varsayılan olarak CSR'daki SAN uzantılarını siler; sertifika imzalanır ama içinde SAN olmaz.
- **Root CA `policy_strict` uyuşmazlığı:** Root CA config'inde `countryName`, `stateOrProvinceName` ve `organizationName` `match` olarak tanımlıdır. Intermediate CSR'ında bu üç alan Root ile birebir aynı değilse `openssl ca` imzalamayı reddeder.
- **`index.txt`, `serial` veya `newcerts` eksikliği:** `openssl ca` bu veritabanı dosyalarını kendisi yaratmaz; önceden oluşturulmazsa `No such file or directory` hatası verir.
- **`fullchain` sırasını ters yazmak:** `cat inter-ca.crt app01.crt` şeklinde önce Intermediate sonra Leaf yazılırsa Nginx/HAProxy gibi servisler yanlış sertifikayı sunucu sertifikası sanıp başlatma hatası verir. Doğru sıra her zaman: önce Leaf, sonra Intermediate.

---

OpenSSL tarafında CA hiyerarşisi bu modülle kurulur: offline Root, online Intermediate, imzalama, zincir/CRL doğrulaması ve iptal sonrası yeniden issuance. Modül 05'te (certutil ile Windows Tarafı) aynı disiplinin Windows karşılığı ele alınır: sertifika depoları, `certutil` ile zincir/AIA/CDP doğrulaması, PFX işlemleri ve `certreq` ile CSR üretimi.

---

## Kaynaklar

- OpenSSL Man — *openssl-ca* (`-revoke`, `-gencrl`, `copy_extensions`, policy): `https://docs.openssl.org/3.0/man1/openssl-ca/`
- OpenSSL Man — *openssl-verify* (`-CAfile`, `-untrusted`, `-crl_check`): `https://docs.openssl.org/3.0/man1/openssl-verify/`
- OpenSSL Man — *openssl-x509* / *openssl-req* (sertifika inceleme, CSR): `https://docs.openssl.org/3.0/man1/openssl-x509/`
- IETF RFC 5280 — *Internet X.509 PKI Certificate and CRL Profile* (`pathlen`, Basic Constraints): `https://datatracker.ietf.org/doc/html/rfc5280`
