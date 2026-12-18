# Modül 03: CSR Akışı ve Sertifika Talebi

## Hedef

Bu modülün sonunda:
- Uçtan uca CSR (Certificate Signing Request — PKCS#10) yaşam döngüsünü,
- Tekrar kullanılabilir bir OpenSSL `.cnf` dosyası ile çoklu `DNS` ve `IP` SAN içeren CSR üretimini,
- Üretilen CSR'ın CA'ya göndermeden önce imza bütünlüğü ve talep edilen alanlar açısından doğrulanmasını,
- Private key ile CSR eşleşmesinin hem klasik `-modulus` hem de OpenSSL 3.x uyumlu `-pubkey` yöntemiyle kontrolünü

öğrenmiş olacaksın.

---

## Kavram

### CSR (Certificate Signing Request) Nedir?
CSR, bir CA'dan (AD CS, OpenSSL CA veya harici bir CA) sertifika talep etmek için oluşturulan PKCS#10 formatındaki dosyadır. İçinde şunlar bulunur:
- **Subject (DN):** `CN`, `O`, `OU`, `C` gibi kimlik bilgileri,
- **Public Key:** Sunucunun açık anahtarı,
- **Requested Extensions:** Talep edilen `SAN`, `Key Usage`, `EKU` bilgileri,
- **Self-Signature (İspat İmzası):** Talebin gerçekten ilgili private key sahibi tarafından oluşturulduğunu kanıtlayan imza.

> **Kritik kural:** CSR dosyasının içinde **private key bulunmaz**. Private key sunucuda kalır; dışarıya yalnızca `.csr` gönderilir.

### Uçtan Uca CSR Yaşam Döngüsü

1. **Üretim:** Hedef sunucuda (veya güvenli yönetim istasyonunda) private key + CSR üretilir.
2. **Ön Kontrol:** CSR CA'ya gitmeden önce içindeki `CN` ve `SAN` listesi doğrulanır.
3. **İmzalama:** CSR CA'ya iletilir. CA kendi politikasına/şablonuna göre sertifikayı imzalar (`.crt` / `.cer` + CA zinciri döner).
4. **Eşleştirme ve Kurulum:** Dönen sertifikanın public key'i, sunucuda bekleyen private key ile karşılaştırılır ve servise yüklenir.

> **Önemli not:** CA, CSR içinde talep ettiğin `Key Usage` veya `EKU` alanlarını kabul etmek zorunda değildir; örneğin AD CS'te bu alanları çoğunlukla seçilen **Certificate Template** belirler.

---

## Çözümlü örnekler

Örnekler izole test dizini `/lab/pki/03-csr/` varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Gerçek kurum adı, gerçek IP veya üretim alanı kullanılmaz; aşağıda RFC 5737 test IP'si (`192.0.2.10`) ve `lab.local` kullanılmıştır.

### Örnek 1: Çoklu SAN İçeren OpenSSL Config Dosyası (`app01.cnf`) Hazırla

Üretimde her yıl sertifika yenilerken aynı SAN listesini hatasız üretmek için parametreleri `.cnf` dosyasında tutmak en temiz yöntemdir. Aşağıdaki içeriği `/lab/pki/03-csr/app01.cnf` olarak kaydet:

```ini
[req]
default_bits       = 2048
prompt             = no
default_md         = sha256
req_extensions     = req_ext
distinguished_name = dn

[dn]
C  = TR
ST = Istanbul
O  = PKI Lab
OU = Sistem Yonetimi
CN = app01.lab.local

[req_ext]
subjectAltName   = @alt_names
keyUsage         = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth

[alt_names]
DNS.1 = app01.lab.local
DNS.2 = app01
DNS.3 = portal.lab.local
IP.1  = 192.0.2.10
```

> Dikkat: `[req]` altındaki `req_extensions = req_ext` satırı olmazsa OpenSSL `[req_ext]` ve `[alt_names]` bölümlerini CSR'a dahil etmez.

### Örnek 2: Private Key ve CSR Üret

Anahtarı ayrı üretip CSR'ı ona bağlamak (veya yenilemede mevcut anahtarı korumak için) önerilen yöntemdir:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out app01.key
chmod 600 app01.key
openssl req -new -key app01.key -out app01.csr -config app01.cnf
```

*(Tek komutta hem yeni anahtar hem CSR üretmek istersen OpenSSL 3.x'te `-noenc` kullanılır; OpenSSL 1.1.1'de bunun yerine `-nodes` yazılırdı:)*
```bash
openssl req -new -newkey rsa:2048 -noenc -keyout app01-tek.key -out app01-tek.csr -config app01.cnf
```

### Örnek 3: CSR İçeriğini ve İmzasını Doğrula

CSR'ı CA'ya göndermeden önce hem self-signature kontrolünü yap hem de tüm alanları incele:

```bash
openssl req -in app01.csr -noout -text -verify
```

Yalnızca Subject ve SAN satırlarını hızlı süzmek için:

Linux:
```bash
openssl req -in app01.csr -noout -text | grep -E "Subject:|DNS:|IP Address:"
```

Windows PowerShell:
```powershell
openssl req -in app01.csr -noout -text | Select-String -Pattern "Subject:|DNS:|IP Address:"
```

### Örnek 4: Private Key ile CSR Eşleşmesini Kontrol Et

İki dosya arasındaki eşleşmeyi kontrol etmenin iki yolu vardır:

**1) OpenSSL 3.x önerilen yöntem (RSA ve ECDSA'da çalışır):**
```bash
openssl pkey -in app01.key -pubout | openssl dgst -sha256
openssl req -in app01.csr -pubkey -noout | openssl dgst -sha256
```

**2) Klasik RSA modulus yöntemi (yalnızca RSA anahtarlarda çalışır):**
```bash
openssl rsa -noout -modulus -in app01.key | openssl dgst -sha256
openssl req -noout -modulus -in app01.csr | openssl dgst -sha256
```

*(Modül 04'te bu CSR, Intermediate CA ile imzalanır; örneklerde `app01.key` ve `app01.csr` girdi olarak kullanılır.)*

---

## Vaka (boz-onar): `req_extensions` Unutulur, CSR SAN'sız Çıkar

Bu vakada config'deki SAN listesinin CSR'a taşınmaması okunur; belirti → teşhis → onar zinciri Modül 09 B sınıfı (ad eşleşmesi) arızasının talep tarafıdır.

**1) Bozuk durum — `[req]` altındaki `req_extensions = req_ext` satırı silinir:**
`app01.cnf` içinde `[req_ext]` ve `[alt_names]` bölümleri durur, ancak `[req]` altında `req_extensions = req_ext` satırı kaldırılmış kabul edilir. Örnek 2'deki CSR komutu aynı anahtarla yeniden çalıştırılır (`app01-san-siz.csr`).

**2) Belirti — CSR'da SAN yok:**
```bash
openssl req -in app01-san-siz.csr -noout -text | grep -E "DNS:|IP Address:"
```
> **Tahmin et:** `[alt_names]` doluyken CSR'da neden hiçbir DNS/IP satırı görünmüyor?

**Beklenen:** `grep` hiçbir satır döndürmez — CSR'da SAN uzantısı yoktur. Oysa config'de liste tanımlıdır.

**3) Teşhis — `req_extensions` bağı kopuk:**
`openssl req -in app01-san-siz.csr -noout -text` çıktısında `Requested Extensions:` bölümü hiç görünmez. OpenSSL, `[req]` altında `req_extensions` belirtilmedikçe `[req_ext]`/`[alt_names]` bölümlerini CSR'a dahil etmez (Örnek 1'deki dikkat notu).

**4) Onar — satır geri eklenir, aynı anahtarla yeni CSR üretilir:**
`[req]` altına `req_extensions = req_ext` geri konur → `openssl req -new -key app01.key -out app01.csr -config app01.cnf` → `grep -E "DNS:|IP Address:"` bu kez `DNS:app01.lab.local, DNS:app01, DNS:portal.lab.local, IP Address:192.0.2.10` listesini gösterir. Anahtar değişmediği için mevcut `app01.key` ile eşleşme korunur (Örnek 4). Geri alma, config'in yedeğinden tek satır dönüşüdür.

---

## Beklenen çıktı (toplu özet)

1. **`openssl req -in app01.csr -noout -text -verify` (`Örnek 3`)**:
   - Çıktının başında (veya stderr üzerinde) şu onay satırı görünür:
     ```text
     Certificate request self-signature verify OK
     ```
   - `Subject:` satırı `C = TR, ST = Istanbul, O = PKI Lab, OU = Sistem Yonetimi, CN = app01.lab.local` şeklindedir.
   - `Requested Extensions:` altında `X509v3 Subject Alternative Name:` bölümünde `DNS:app01.lab.local, DNS:app01, DNS:portal.lab.local, IP Address:192.0.2.10` listelenir.
2. **Anahtar eşleştirme (`Örnek 4`)**:
   - Hem `-pubkey` hem `-modulus` çiftlerinde `app01.key` ve `app01.csr` için üretilen SHA-256 hash değerleri **birebir aynıdır**.
3. **Vaka (`req_extensions`)**: SAN'sız CSR (grep boş, `Requested Extensions` yok) → config'e `req_extensions = req_ext` → aynı anahtarla yeni CSR'da SAN listesi geri gelir.

---

## Sık hatalar

- **`req_extensions` satırını unutmak:** `.cnf` içinde `[req_ext]` bölümü tanımlansa bile `[req]` altında `req_extensions = req_ext` belirtilmezse SAN uzantıları CSR'a yazılmaz.
- **IP adresini `DNS.x` olarak yazmak:** `DNS.1 = 192.0.2.10` yazıldığında tarayıcılar IP erişiminde eşleşme kabul etmez; IP adresleri mutlaka `IP.1 = 192.0.2.10` olarak eklenmelidir.
- **Mevcut private key'in üzerine yazmak:** CSR gönderildikten sonra aynı isimle yeni key üretmek eski CSR ile bağı koparır. İmzalı sertifika döndüğünde `x509 -pubkey` ile `pkey -pubout` eşleşmesi mutlaka kontrol edilmelidir.
- **`-x509` bayrağını yanlışlıkla eklemek:** `openssl req -new -x509 ...` komutu CSR değil, doğrudan kendinden imzalı sertifika üretir. CSR üretirken `-x509` kullanılmaz.

---

CSR akışı bu modülle tamamlanır: talep paketi private key'i dışarı vermeden üretilir, SAN listesi config ile tekrar kullanılabilir tutulur ve imza/eşleşme doğrulanır. Modül 04'te (OpenSSL ile Root + Intermediate CA) bu CSR'ın CA tarafından imzalanması, SAN uzantılarının korunması (`copy_extensions`) ve zincir/CRL doğrulaması ele alınır.

---

## Kaynaklar

- OpenSSL Man — *openssl-req* (`-new`, `-config`, `req_extensions`, `-verify`): `https://docs.openssl.org/3.0/man1/openssl-req/`
- OpenSSL Man — *openssl-pkey* / *openssl-genpkey* (anahtar üretimi ve public key eşleşmesi): `https://docs.openssl.org/3.0/man1/openssl-pkey/`
- IETF RFC 2986 — *PKCS #10: Certification Request Syntax Specification*: `https://datatracker.ietf.org/doc/html/rfc2986`
- IETF RFC 5280 — *Internet X.509 PKI Certificate and CRL Profile* (SAN): `https://datatracker.ietf.org/doc/html/rfc5280`
