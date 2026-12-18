# Modül 22: ECC (ECDSA) Anahtarları — Üretim, İmzalama, Uyumluluk

## Giriş

**RSA yerine veya yanında ECC (ECDSA)** anahtar kullanmayı anlatır: üretim, imzalatma, uyumluluk sınırları ve Windows tarafı.

**Ne zaman bu modüle gelirsin:**
- Daha küçük ve hızlı anahtar istiyorsan,
- Eski istemcilerin ECC'yi destekleyip desteklemediğinden emin olmak istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **ECC / ECDSA** | Eliptik eğri kriptografisi / onun imza algoritması |
| **P-256 / P-384** | Yaygın iki eğri; P-256 = `prime256v1` = `secp256r1` |
| **Ed25519** | SSH ve imzalama için uygun, web sertifikasında kullanılmayan eğri tabanlı algoritma |
| **`keyUsage`** | ECC yaprakta yalnızca `digitalSignature` yazılır |
| **CNG / KSP** | Windows'un ECC destekleyen yeni anahtar depolama altyapısı |
| **Çift sertifika** | Aynı sitede hem RSA hem ECC sertifikasının sunulması |

**Önkoşul:** Modül 01, 03 ve 04.

---

## Hedef

Bu modülün sonunda:
- RSA, ECDSA ve Ed25519 arasındaki farkı ve hangi senaryoda hangisinin seçileceğini,
- ECDSA P-256 anahtarı ve CSR'ı üretip Modül 04'ün RSA CA'sına imzalatmayı,
- ECC sertifikasında doğru `keyUsage` değerini ve neden `keyEncipherment` yazılmadığını,
- ECDSA sertifikayla TLS el sıkışmasını görmeyi ve eski/RSA-only istemcinin neden düştüğünü,
- Windows'ta (`certreq`, AD CS şablonu) ECC talebi için gereken ayarları

öğrenmiş olacaksın.

---

## Kavram

### 1. RSA, ECDSA, Ed25519

| | RSA | ECDSA (P-256 / P-384) | Ed25519 |
| :--- | :--- | :--- | :--- |
| Eşdeğer güç | 2048 ≈ 112 bit · 3072 ≈ 128 bit | P-256 ≈ 128 bit · P-384 ≈ 192 bit | ≈ 128 bit |
| Anahtar boyutu | Büyük (2048-4096 bit) | Küçük (256-384 bit) | 256 bit |
| İmza maliyeti | Yavaş (özellikle 4096) | Hızlı | Çok hızlı |
| TLS web sertifikası | Her yerde | Modern her istemcide | Public CA vermez; WebPKI'de kullanılmaz |
| En iyi kullanım | Eski cihaz/istemci uyumu | Modern TLS, çok bağlantılı sunucu | SSH anahtarları (Modül 17) |

- **Pratik fark:** ECC'nin kazancı anahtar ve el sıkışma maliyetindedir. Sertifika dosyasının boyutu CA'nın imzasına (RSA mı ECC mi) bağlıdır; aşağıdaki denemede RSA CA imzalı P-256 yaprak yalnız ~250 bayt küçük çıktı, anahtar dosyası ise 1732 bayttan 246 bayta indi.
- **Eğri adları karışıktır:** `prime256v1` (OpenSSL), `secp256r1` (SECG) ve `P-256` (NIST) **aynı eğridir**. Başka eğrileri (ör. P-521, Brainpool, özel eğriler) istemci desteği değişken olduğundan web sertifikasında kullanma.
- **ECC kuantumdan korumaz.** RSA da ECDSA da yeterince büyük bir kuantum bilgisayara karşı kırılabilir (Modül 20); ECC'ye geçmek PQC hazırlığının yerine geçmez.

### 2. `keyUsage`: ECC'de `keyEncipherment` Yoktur

RSA sunucu sertifikasında `digitalSignature, keyEncipherment` bulunur (Modül 01, 04). `keyEncipherment` RSA ile anahtar **şifreleyerek taşıma** içindir; ECDSA anahtarı bunu yapamaz. ECC yaprakta yalnızca `digitalSignature` (isteğe bağlı `keyAgreement`) yazılır. RSA profilini ECC'ye aynen uygulamak çalışabilir ama yanlıştır ve katı uyumluluk denetimlerinde (CA/Browser Forum profilleri) hata sayılır.

### 3. Karışık Hiyerarşi Çalışır

Yaprağın anahtar tipi ile onu imzalayan CA'nın anahtar tipi birbirinden bağımsızdır: **RSA CA, ECDSA yaprak imzalayabilir** (aşağıda denendi) ve tersi de olur. İmza algoritması sertifikanın `Signature Algorithm` satırında CA'nınkidir (`sha256WithRSAEncryption`), `Public Key Algorithm` satırında yaprağınkidir (`id-ecPublicKey`). Yeni bir kök üretirken (Modül 12 ceremony) tip kararı verilir; mevcut bir RSA CA'yı ECC yaprak vermek için değiştirmek gerekmez.

### 4. Uyumluluk ve Çift Sertifika

ECDSA sertifikasıyla TLS el sıkışması `ECDHE-ECDSA-...` suite'lerini ister (TLS 1.3'te sertifika tipi imza algoritmasından anlaşılır). RSA-only bir istemci, cihaz veya eski kütüphane bu suite'i bilmiyorsa el sıkışma `handshake failure` ile düşer. Çözüm yolları:
- **Hedef istemcileri envanterle** (Modül 24) ve ECC'yi yalnız desteklenen uçlara ver.
- **Çift sertifika:** Nginx aynı sanal sunucuda hem RSA hem ECDSA sertifikayı tanımlayabilir (iki `ssl_certificate` + `ssl_certificate_key` çifti); istemci hangisini destekliyorsa onu alır.
- **Servis başına doğrula:** LDAPS, NPS, ADFS, RDP gibi Windows servislerinde ECC desteği sürüme ve şablona göre değişir; üretimde önce test sunucusunda dene (Modül 23).

Kontrol listesi (ECC'ye geçmeden önce her uç için "evet" olmalı):

| Soru | Nasıl öğrenirsin |
| :--- | :--- |
| İstemci/kütüphane ECDHE-ECDSA biliyor mu? | `openssl ciphers -v` (sunucu tarafı), istemci belgesi; deneme bağlantısı (Örnek 4) |
| Cihaz/appliance ECC sertifikayı yüklüyor ve kullanıyor mu? | Üretici belgesi; test cihazında dene |
| CA (kendi veya public) ECC CSR'ı kabul ediyor mu? | Ticari CA için sağlayıcıya sor; kendi CA'nda Örnek 2 |
| İzleme/inceleme araçları ECC'yi okuyor mu? | Modül 24 tarayıcılarıyla bir ECC sunucusunu tara |
| Geri dönüş (RSA sertifika) hazır mı? | Config yedeği + RSA sertifika/anahtar çifti |

### 5. Windows ve AD CS

- ECC anahtar **CNG (Key Storage Provider)** ister; eski `Microsoft RSA SChannel Cryptographic Provider` (Modül 05 INF örneği) ECC üretemez.
- `certreq` INF'inde `KeyAlgorithm = ECDSA_P256`, `KeyLength = 256` ve `ProviderName = "Microsoft Software Key Storage Provider"` kullanılır (Örnek 5).
- AD CS şablonunda **Cryptography** sekmesinde **Provider Category: Key Storage Provider**, **Algorithm name: ECDSA_P256** ve uygun hash seçilir; şablon uyumluluğu (Compatibility) ECC'yi destekleyen sürümde olmalıdır. CA'nın kendi anahtarı RSA kalabilir.

---

## Çözümlü örnekler

Örnekler Modül 03 ve 04'ün dizinlerini (`/lab/pki/03-csr/`, `/lab/pki/04-ca/`) girdi kabul eder. **Doğrulama durumu:** Örnek 1-4 ve 6 OpenSSL 3.5.5'te denendi; Örnek 5 (Windows) ve Örnek 7 (public CA, Nginx/Apache çift sertifika) referanstır.

### Örnek 1: ECDSA Anahtarı ve SAN'lı CSR

`ecc01.cnf` (Modül 03 `app01.cnf` kalıbı):
```ini
[req]
prompt = no
default_md = sha256
req_extensions = req_ext
distinguished_name = dn

[dn]
C = TR
ST = Istanbul
O = PKI Lab
CN = ecc01.lab.local

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = ecc01.lab.local
DNS.2 = localhost
```

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -pkeyopt ec_param_enc:named_curve -out ecc01.key
chmod 600 ecc01.key
openssl req -new -key ecc01.key -out ecc01.csr -config ecc01.cnf
```

**Beklenen (Örnek 1):** `ecc01.key` PKCS#8 (`-----BEGIN PRIVATE KEY-----`) biçimindedir ve yaklaşık 246 bayttır (RSA 2048 için 1732 bayt). `-pkeyopt ec_param_enc:named_curve` eğriyi adıyla yazar; açık parametre biçimi bazı istemcilerde sorun çıkarır.

### Örnek 2: Modül 04 CA'sına ECC Profiliyle İmzalat

`/lab/pki/04-ca/inter-ca/openssl-inter.cnf` dosyasının **sonuna** ECC profilini ekle (mevcut `[server_cert]` RSA profili olarak kalır):
```ini
[server_cert_ec]
basicConstraints       = critical, CA:FALSE
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid,issuer:always
keyUsage               = critical, digitalSignature
extendedKeyUsage       = serverAuth
```

```bash
openssl ca -config inter-ca/openssl-inter.cnf -extensions server_cert_ec \
  -days 365 -notext -md sha256 -in ../03-csr/ecc01.csr -out inter-ca/certs/ecc01.crt
```

**Beklenen (Örnek 2):** `Database updated`. SAN, Modül 04'teki `copy_extensions = copy` sayesinde CSR'dan taşınır.

### Örnek 3: İncele, Doğrula, Karşılaştır

```bash
openssl x509 -in inter-ca/certs/ecc01.crt -noout -text | grep -E "Public Key Algorithm|ASN1 OID|NIST CURVE|Signature Algorithm|Key Usage" -A1
openssl verify -CAfile root-ca/certs/root-ca.crt -untrusted inter-ca/certs/inter-ca.crt inter-ca/certs/ecc01.crt
openssl pkey -in ../03-csr/ecc01.key -pubout | openssl dgst -sha256
openssl x509 -in inter-ca/certs/ecc01.crt -pubkey -noout | openssl dgst -sha256
echo "RSA: $(openssl x509 -in inter-ca/certs/app01.crt -outform DER | wc -c)  ECC: $(openssl x509 -in inter-ca/certs/ecc01.crt -outform DER | wc -c)"
```

**Beklenen (Örnek 3):**
- `Public Key Algorithm: id-ecPublicKey`, `ASN1 OID: prime256v1`, `NIST CURVE: P-256`.
- `Signature Algorithm: sha256WithRSAEncryption`: imzayı RSA CA attı, yaprak ECC'dir (karışık hiyerarşi, Kavram §3).
- `Key Usage: critical / Digital Signature` (yalnız bu).
- `ecc01.crt: OK` ve iki public key özeti birebir aynı.
- DER boyutu RSA için 1351, ECC için 1100 bayt (kıyas değerleri; sizin sertifikanızda farklı çıkabilir).

### Örnek 4: ECDSA Sertifikasıyla TLS ve RSA-Only İstemci

Önce Modül 11'deki gibi sunucuyu aç. **Dikkat:** `s_server` `-cert` dosyasındaki zinciri göndermez, yalnız ilk sertifikayı yollar; ara CA için `-cert_chain` ver (fullchain'i `-cert` ile verirsen istemci `Verify return code: 21 (unable to verify the first certificate)` alır, denendi).

```bash
openssl s_server -accept 4433 -cert inter-ca/certs/ecc01.crt \
  -cert_chain inter-ca/certs/inter-ca.crt -key ../03-csr/ecc01.key -www &
openssl s_client -connect localhost:4433 -tls1_2 -servername ecc01.lab.local \
  -CAfile root-ca/certs/root-ca.crt -verify_hostname ecc01.lab.local </dev/null 2>&1 | \
  grep -E "Protocol  |Cipher    |Verification|Verify return code"
openssl s_client -connect localhost:4433 -tls1_3 -servername ecc01.lab.local \
  -CAfile root-ca/certs/root-ca.crt </dev/null 2>&1 | grep -E "Protocol  |Cipher    |Verify return code"
```

**Beklenen (Örnek 4):** TLS 1.2'de `Cipher : ECDHE-ECDSA-AES256-GCM-SHA384`, TLS 1.3'te `TLS_AES_256_GCM_SHA384`; ikisinde `Verify return code: 0 (ok)`.

Şimdi RSA anahtar değişimi suite'iyle (ECDSA sertifikayı kullanamayan eski istemciyi taklit eder) bağlan:
```bash
openssl s_client -connect localhost:4433 -tls1_2 -cipher AES256-GCM-SHA384 </dev/null 2>&1 | grep -iE "alert|handshake"
kill %1
```

**Beklenen:** `ssl/tls alert handshake failure` (`SSL alert number 40`): sunucunun ECDSA sertifikası bu istemcinin kabul ettiği suite'lerle uyuşmaz.

### Örnek 5: Windows'ta ECC CSR (referans)

`C:\lab\pki\22-ecc\winecc01.inf`:
```ini
[Version]
Signature="$Windows NT$"

[NewRequest]
Subject = "CN=winecc01.lab.local, O=PKI Lab, C=TR"
KeyAlgorithm = ECDSA_P256
KeyLength = 256
Exportable = FALSE
MachineKeySet = TRUE
ProviderName = "Microsoft Software Key Storage Provider"
RequestType = PKCS10
KeyUsage = 0x80

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "dns=winecc01.lab.local&"
_continue_ = "dns=winecc01&"
```

```cmd
certreq -new C:\lab\pki\22-ecc\winecc01.inf C:\lab\pki\22-ecc\winecc01.csr
certutil -dump C:\lab\pki\22-ecc\winecc01.csr
```

`KeyUsage = 0x80` yalnız `digitalSignature`'dır (RSA'daki `0xa0`, Modül 05, `keyEncipherment` de içerirdi). İmzalatma Modül 06 AD CS'inde ECC destekli şablonla veya yukarıdaki OpenSSL ECC profiliyle yapılır; kabul `certreq -accept` iledir.

**Beklenen (Örnek 5):** `-dump` çıktısında ECC public key algoritması (OID `1.2.840.10045.2.1`) ve P-256 eğrisi; SAN'da iki DNS adı. Çıktının tam metni sürüme göre değişir. Bu adımlar gerçek bir AD CS'te denenmemiştir; AD CS şablon ayarları Kavram §5'tedir.

### Örnek 6: P-384 Anahtar ve CSR

Daha yüksek güvence payı (≈192 bit) istenen yerde (iç CA, kurumsal politika) P-384 seçilir; adım P-256 ile aynıdır, yalnız eğri adı değişir:
```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -pkeyopt ec_param_enc:named_curve -out p384.key
openssl req -new -key p384.key -sha384 -subj "/CN=p384.lab.local" \
  -addext "subjectAltName=DNS:p384.lab.local" -out p384.csr
openssl req -in p384.csr -noout -text | grep -E "ASN1 OID|NIST CURVE|Signature Algorithm"
```
**Beklenen (Örnek 6, denendi):** `ASN1 OID: secp384r1`, `NIST CURVE: P-384`, `Signature Algorithm: ecdsa-with-SHA384` (`-sha384` verilmezse `ecdsa-with-SHA256` çıkar; çalışır ama P-384 ile SHA-384 eşleşmesi gelenektir). Anahtar dosyası yaklaşık 312 bayt. Web sertifikasında P-256 çoğu zaman yeter; P-384 yalnız politika istediğinde seç, eski istemci/cihazda P-256 kadar yaygın desteklenmeyebilir.

### Örnek 7: Public CA'dan ECC Almak ve Çift Sertifika Yapılandırması

**Let's Encrypt ile ECDSA** (certbot, Modül 18/21; gerçek alan adı gerektirdiği için denenmedi):
```bash
sudo certbot certonly --webroot -w /var/www/html -d www.example.com --key-type ecdsa --elliptic-curve secp256r1
```
Ticari CA'larda ECC genelde panelde CSR yapıştırarak alınır: Örnek 1'deki ECDSA CSR'ı olduğu gibi gönder; CA ECC'yi desteklemiyorsa CSR'ı reddeder. Ürün/plan ECC'yi destekliyor mu, siparişten önce sağlayıcıya sor.

**Nginx'te çift sertifika** (RSA + ECDSA birlikte; istemci desteklediğine göre seçilir):
```nginx
ssl_certificate     /etc/ssl/example/rsa-fullchain.pem;
ssl_certificate_key /etc/ssl/example/rsa.key;
ssl_certificate     /etc/ssl/example/ecc-fullchain.pem;
ssl_certificate_key /etc/ssl/example/ecc.key;
```
Doğrula: ECDSA suite'iyle ve RSA suite'iyle ayrı `s_client` çağrısı yap; ilkinde ECC, ikincisinde RSA sertifikası gelmelidir:
```bash
openssl s_client -connect www.example.com:443 -servername www.example.com -cipher ECDHE-ECDSA-AES256-GCM-SHA384 </dev/null 2>/dev/null | openssl x509 -noout -text | grep "Public Key Algorithm"
openssl s_client -connect www.example.com:443 -servername www.example.com -cipher ECDHE-RSA-AES256-GCM-SHA384 </dev/null 2>/dev/null | openssl x509 -noout -text | grep "Public Key Algorithm"
```
Yapılandırma ve komutlar bu modülde **denenmedi**; Nginx sürümü ve OpenSSL sürümüne göre (özellikle `-cipher` ile TLS 1.2 suite seçimi) sonuç değişebilir. **Apache** için aynı fikir: `SSLCertificateFile` ve `SSLCertificateKeyFile` direktifleri **iki kez** (RSA ve ECC) yazılabilir (2.4.x; sürüm belgesine bak). **IIS**'te aynı bağlamada tek sertifika seçilir, çift sertifika için Windows tarafında ayrı çözüm gerekir; bu yüzden IIS'te ECC'ye geçmeden önce istemci uyumunu envanterle.

### Örnek 8: RSA ve ECDSA Hız Karşılaştırması

```bash
openssl speed -seconds 1 rsa2048 ecdsap256
```
**Beklenen (denendi, bu makinede):** ECDSA P-256 imzalama yaklaşık 48.000 imza/sn, RSA 2048 imzalama yaklaşık 2.100 imza/sn; doğrulamada ise RSA 2048 (~68.000/sn) ECDSA P-256'dan (~18.000/sn) **daha hızlıdır**. Yani ECC'nin avantajı **imzalama ve anahtar boyutu** (sunucu tarafında el sıkışma yükü), RSA'nın avantajı hızlı doğrulamadır. Sayılar donanıma göre değişir; karar için kendi sunucunda ölç.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** P-256 anahtar (~246 bayt) ve SAN'lı CSR.
2. **Örnek 2:** `server_cert_ec` profiliyle imzalı `ecc01.crt`.
3. **Örnek 3:** `id-ecPublicKey / prime256v1`, `Key Usage: Digital Signature`, RSA CA imzası, `OK`, eşleşen özetler.
4. **Örnek 4:** `ECDHE-ECDSA-...` TLS 1.2 ve `TLS_AES_256_GCM_SHA384` TLS 1.3, `Verify return code: 0`; RSA-only istemcide `handshake failure`.
5. **Örnek 5:** Windows `certreq` ECC CSR'ı (referans).
6. **Örnek 6:** `secp384r1 / P-384` anahtar ve `ecdsa-with-SHA384` imzalı CSR.
7. **Örnek 7:** (Referans) certbot ile ECDSA sertifika; Nginx'te ECC ve RSA'yı ayrı suite'lerle sunan çift sertifika.
8. **Örnek 8:** (Denendi) `openssl speed`: ECDSA P-256 imzalaması RSA 2048'den çok daha hızlı; doğrulamada RSA önde.

---

## Sık hatalar

- **ECC yaprağa `keyEncipherment` yazmak:** RSA profilini kopyalamak yaygındır. ECC için yalnız `digitalSignature` (+ isteğe bağlı `keyAgreement`).
- **Eski CSP ile ECC istemek:** `Microsoft RSA SChannel Cryptographic Provider` ECC üretemez; CNG (`Microsoft Software Key Storage Provider`) gerekir.
- **`s_server -cert` ile fullchain vermek:** Yalnız yaprak gider, istemci `error 21` görür. Ara CA için `-cert_chain` kullan; Nginx/Apache gibi gerçek sunucularda fullchain tek dosyada çalışır (Modül 15).
- **Açık eğri parametresi:** Eğrinin adı yerine tüm parametreleri yazan biçim (explicit parameters) bazı istemcilerde reddedilir. OpenSSL 3.x varsayılanı adlandırılmış eğridir, ama eski sürümlerde ve başka araçlarda farklı olabilir; `-pkeyopt ec_param_enc:named_curve` ile açıkça belirt.
- **Garip eğri seçmek:** P-256 ve P-384 dışında bir eğriyi web sertifikasında kullanma; istemci uyumu garanti değildir.
- **ECC'yi PQC çözümü sanmak:** İkisi de kuantuma karşı zayıftır (Modül 20).
- **Tüm filoyu tek seferde ECC'ye çevirmek:** Önce istemci envanteri (Modül 24), sonra uç uç geçiş; geri dönüş yolu (RSA sertifika) hazır tutulur.

ECC bu modülle RSA'nın yanına eklenir: üretim, imzalama ve uyumluluk sınırları görülür. Modül 23'te (Ürün Bazlı Sertifika Rehberi) Exchange, SQL Server, ADFS ve RDS gibi ürünlerin sertifikayı nasıl seçtiği ve bağladığı, hangi anahtar tipini kabul ettiği ele alınır.

---

## Kaynaklar

- OpenSSL Man — *openssl-genpkey* (`ec_paramgen_curve`, `ec_param_enc`), *openssl-s_server* (`-cert_chain`): `https://docs.openssl.org/3.0/man1/`
- IETF RFC 5480 — *Elliptic Curve Cryptography Subject Public Key Information*: `https://datatracker.ietf.org/doc/html/rfc5480`
- IETF RFC 8446 — *TLS 1.3* (imza algoritması müzakeresi): `https://datatracker.ietf.org/doc/html/rfc8446`
- NIST SP 800-57 Part 1 — *Key Management* (eşdeğer güç tablosu): `https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final`
- CA/Browser Forum — *Baseline Requirements* (ECC için `keyUsage` kuralı): `https://cabforum.org/working-groups/server/baseline-requirements/requirements/`
- Microsoft Learn — *certreq* (`KeyAlgorithm`, `ProviderName`): `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certreq`
- nginx — *ngx_http_ssl_module* (birden fazla `ssl_certificate`): `https://nginx.org/en/docs/http/ngx_http_ssl_module.html`
