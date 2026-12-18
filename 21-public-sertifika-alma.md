# Modül 21: Public Sertifika Alma — CA Seçimi, CSR, Doğrulama, Kurulum

## Giriş

**Public sertifikayı** baştan sona almayı anlatır: ad listesi, CA seçimi, CSR, alan doğrulama, kurulum ve dışarıdan doğrulama.

**Ne zaman bu modüle gelirsin:**
- İnternete açık bir site veya API için ilk sertifikanı alacaksan,
- Hangi CA'dan alacağına karar veriyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **DV / OV** | Yalnız alan adı doğrulaması / kurum doğrulaması |
| **Wildcard** | `*.example.com` biçiminde tek seviye alt adları kapsayan sertifika |
| **CAA** | DNS'te hangi CA'nın sertifika basabileceğini sınırlayan kayıt |
| **Alan doğrulama** | HTTP, DNS veya e-posta ile alan sahibi olduğunu kanıtlama |
| **Ara zincir** | Yaprak sertifikayı imzalayan ara CA sertifikaları; sunucuda yaprakla birlikte sunulur |
| **ACME** | Otomatik sertifika alma protokolü |

**Önkoşul:** Modül 01–03 ve 10.

---

## Hedef

Bu modülün sonunda:
- Public bir sertifika için gereken kararları (ad listesi, DV/OV, tek ad / çoklu SAN / wildcard, ACME veya panel) sırayla verebilmeyi,
- Public CA'ya gidecek CSR'ı üretip göndermeden önce doğrulamayı,
- Alan doğrulama yöntemlerini (HTTP, DNS, e-posta) ve başvurudan önce yapılacak ön kontrolleri,
- CA'dan gelen dosyaları (yaprak + ara sertifika) kurmadan önce kontrol etmeyi ve eksik zinciri tamamlamayı,
- Sertifikayı Nginx, IIS ve cihaz arayüzlerine kurup dışarıdan doğrulamayı

öğrenmiş olacaksın. Modül 10 "public PKI nasıl işliyor" sorusunu cevaplar; bu modül "ilk public sertifikamı nasıl alırım" sorusunu cevaplar.

---

## Kavram

### 1. Uçtan Uca Akış

```text
1. Ad listesi kararı  →  2. CA + doğrulama düzeyi  →  3. Anahtar + CSR (sunucuda)
        →  4. Alan doğrulama  →  5. Teslim (yaprak + ara zincir)
        →  6. Kurulum + dışarıdan doğrulama  →  7. Yenileme planı
```

Public sertifikayı özel CA'dan ayıran üç kural:
- **Adlar gerçek ve public olmalı.** `.lab.local`, kısa ad veya RFC 1918 IP içeren istek reddedilir (Modül 10, iç ad yasağı).
- **Doğrulamayı CA yapar, sen değil.** Alan sahibi olduğunu kanıtlarsın (HTTP dosyası, DNS kaydı, e-posta); CA birden fazla ağ konumundan doğrular, bu yüzden coğrafi IP engeli veya yalnız belirli kaynaklara açık 80 portu doğrulamayı kırabilir.
- **Süre kısa ve kısalıyor.** 15 Mart 2026'dan beri azami ömür 200 gün, 2027'de 100, 2029'da 47 gün (Modül 10). "Bir yıllık sertifika aldım" ifadesi bu yüzden artık "yılda birkaç kez yeniden verilen sertifika" demektir; satın alma sözleşmesindeki yeniden düzenleme (reissue) koşullarına bak.

### 2. Ne Alacağına Karar Ver

| Karar | Seçenekler | Ne zaman |
| :--- | :--- | :--- |
| Doğrulama düzeyi | **DV**: yalnız alan kontrolü (dakikalar, otomatik) · **OV**: kurum doğrulaması (günler, belge/telefon) | DV çoğu web/API için yeter. OV, sertifikada doğrulanmış kurum adı istenen veya sözleşmesel gereksinimi olan durumda |
| Ad kapsamı | Tek ad · çoklu SAN (`www` + apex + `api`) · wildcard (`*.example.com`) | Wildcard yalnız **tek seviyeyi** kapsar ve apex'i (`example.com`) kapsamaz; ikisi gerekiyorsa SAN'a ikisini de yaz |
| Edinme yolu | **ACME** (otomatik, Modül 18) · CA paneli/e-posta ile elle | Süre kısaldıkça ACME tek sürdürülebilir yol; elle yol cihaz/appliance ve OV için kalır |
| Anahtar tipi | RSA 2048 · ECDSA P-256 (Modül 22) | Eski cihaz/istemci varsa RSA, modern ortamda ECDSA |

> **EV notu:** EV sertifikalar hâlâ satılır ama tarayıcıda DV'den ayırt edilmez (Modül 10). Yalnızca sözleşme veya denetim gereksinimi varsa ek maliyete değer.

### 3. CA Seçim Ölçütleri

| Ölçüt | Neye bak |
| :--- | :--- |
| Güven kapsamı | CA'nın kökü Microsoft, Apple, Mozilla ve Chrome kök programlarında mı? Hedef istemcilerin hepsi kapsanmalı |
| Otomasyon | ACME desteği var mı? Wildcard için DNS-01 sunuyor mu? |
| Doğrulama türleri | OV/EV gerekiyorsa süreç ve süre; DV için hangi yöntemler |
| Operasyon | Yeniden düzenleme (reissue) ücreti, iptal prosedürü, destek kanalı, API |
| Güven kaybı riski | CA'lar root programlarından çıkarılabilir (Symantec 2017-2018, Entrust 2024). CA bağımlılığını tek noktaya bağlama; sertifika ve otomasyonu CA değişimine hazır tut |

Ücretsiz DV (ör. Let's Encrypt) ile ücretli OV/EV farkı şifrelemede değil, **doğrulama ve destek** katmanındadır.

### 3b. Sertifikayı Kimden Alırım? (Somut Seçenekler)

> **Uyarı:** Fiyat, kampanya, ömür ve ürün adları sık değişir; aşağıda **fiyat vermiyorum**, karar vermeden önce sağlayıcının güncel sayfasına bak. Tabloyu "hangi türden, ne için" rehberi olarak kullan.

| Seçenek | Tür | Ne sunar | Ne zaman uygun | Dikkat |
| :--- | :--- | :--- | :--- | :--- |
| **Let's Encrypt** (ISRG, kâr amacı gütmeyen) | Ücretsiz DV, yalnız ACME | Otomatik, wildcard (DNS-01), kısa ömür | Web siteleri, API'ler, otomasyon yapabilen her yer | OV/EV yok; destek yok (topluluk); elle panel yok |
| **ZeroSSL**, **Google Trust Services** | Ücretsiz DV, ACME (hesap bağlama/EAB anahtarı ister) | Let's Encrypt'e alternatif; CA bağımlılığını dağıtır | Yedek CA, oran sınırı sorunu | Kayıt ve EAB anahtarı gerekir; koşullar değişebilir |
| **DigiCert, Sectigo, GlobalSign, GoDaddy, SSL.com, Certum** | Ticari DV/OV/EV | Panel, API, destek, OV/EV, garanti (warranty), kurumsal sözleşme | OV/EV gereksinimi, kurumsal destek, çok sayıda sertifika yönetimi | Fiyat ve yeniden düzenleme (reissue) koşulları farklıdır; doğrudan veya bayi (reseller) üzerinden alınabilir |
| **Bayi/reseller** (yerel veya uluslararası) | Aynı CA sertifikasının yeniden satışı | Genelde daha düşük fiyat, yerel dilde destek ve fatura | Bütçe, TL faturalama, yerel muhatap | Sertifikayı veren CA yine arkadaki CA'dır; bayinin destek kalitesini ayrıca değerlendir |
| **Bulut sağlayıcının yönetilen sertifikası** (ör. AWS ACM, Azure/Cloudflare yönetilen sertifikalar) | Ücretsiz/dahili DV | Yalnızca o sağlayıcının hizmetlerine (yük dengeleyici, CDN) bağlanır, otomatik yenilenir | Servis zaten o bulutta ise | Çoğunda **özel anahtar dışarı alınamaz**, kendi sunucuna kuramazsın |

**Kapsamı doğrula:** CA'nın kökünün Microsoft, Apple, Mozilla ve Google/Chrome kök programlarında olduğundan emin ol. Listeler herkese açıktır (Mozilla'nın CCADB'si, Microsoft Trusted Root Program listesi). Güven kaybeden CA örnekleri var (Symantec, Entrust); "yerel" veya az bilinen bir CA seçiyorsan bu kontrolü atlama, çünkü kökü tanınmayan CA'nın sertifikası bazı istemcilerde `error 20/21` verir (Modül 09 C sınıfı).

**Senaryoya göre ilk tercih:**

| Senaryo | Önerilen yol |
| :--- | :--- |
| Linux/Nginx/Apache web sunucusu, 80 portu açık | Let's Encrypt + certbot (Modül 18) |
| Wildcard gerekiyor | DNS-01 ile Let's Encrypt, veya ticari wildcard (DNS API otomasyonu şart) |
| IIS (Windows), otomasyon istiyorsun | ACME istemcisi (win-acme ve ardılları, Modül 18) veya ticari CA + `certreq` |
| Firewall, yük dengeleyici, vCenter gibi cihaz | CSR'ı cihazda üret, ticari CA veya Let's Encrypt'e elle imzalat; cihaz ACME biliyorsa onu kullan |
| Sözleşme/denetim OV veya EV istiyor | Ticari CA (doğrudan veya bayi); süre planını baştan yap |
| Exchange, ADFS gibi kritik hizmet | Ticari OV tercih edilir (destek, garanti); yine de yenileme otomasyonu/hatırlatıcısı kur (Modül 23, 24) |

### 3c. Ticari CA Panelinde Adım Adım (Genel Akış)

Sağlayıcıdan sağlayıcıya ekran değişir, mantık aynıdır:

1. Hesap aç, ürünü seç: DV/OV/EV, tek ad/çoklu SAN/wildcard, süre.
2. Sertifika siparişini başlat; sunucu yazılımı sorarsa "Nginx/Apache/IIS/Diğer" seç (yalnız teslim edilen paketin biçimini etkiler).
3. **CSR'ı yapıştır** (Örnek 1'deki dosya, `-----BEGIN CERTIFICATE REQUEST-----` ile başlar). Panel "anahtarı biz üretelim" derse reddet.
4. Alan doğrulama yöntemini seç (HTTP, DNS, e-posta; §4) ve doğrulamayı tamamla. OV/EV'de ek olarak kurum belgesi, telefon doğrulaması istenir ve **günler sürebilir**.
5. Onaydan sonra paneldeki **"Download"** ile yaprak ve ara zincir (bundle) dosyalarını al. Birden çok biçim sunuyorsa "PEM" veya sunucu yazılımına uygun olanı seç.
6. Dosyaları Örnek 3 ile doğrula, Örnek 4 ile kur, Örnek 5 ile dışarıdan test et.
7. Süre bitimini takvime/izlemeye ekle (Modül 24); **yenileme için siparişi ne zaman açman gerektiğini** ve doğrulamanın tekrar gerekip gerekmediğini panelde not et.

### 3d. ACME ile Hızlı Yol (Ücretsiz CA Örneği)

Linux sunucuda, 80 portu açıkken, tek komutla (Modül 18'de ayrıntı ve yenileme otomasyonu):
```bash
sudo certbot certonly --webroot -w /var/www/html -d www.example.com -d example.com
```
Wildcard için DNS-01 gerekir (`--manual` veya sağlayıcının DNS eklentisi). Sertifika ve anahtar `/etc/letsencrypt/live/www.example.com/` altına yazılır; `fullchain.pem` yaprak + ara zinciridir. Bu, panel gerektirmeyen en kısa yoldur ve Örnek 4'teki Nginx kurulumuyla birleşir. Komut bu modülde **denenmedi**; gerçek bir alan adı ve internete açık sunucu gerektirir.

### 4. Alan Doğrulama Yöntemleri

| Yöntem | Kanıt | Gereksinim | Not |
| :--- | :--- | :--- | :--- |
| **HTTP** | `/.well-known/acme-challenge/<token>` (veya CA'nın verdiği dosya) | 80 portu internetten erişilebilir | Wildcard'da **olmaz**; sunucu dışarıya açık olmalı |
| **DNS** | `_acme-challenge` TXT (veya CA'nın verdiği CNAME/TXT) | DNS yazma yetkisi | Wildcard'ın tek yolu; iç sunucular için de uygun |
| **E-posta** | Alan adına bağlı yönetici adresine gelen bağlantı (`admin@`, `hostmaster@` gibi) | O adrese erişim | Elle, OV'de yaygın; otomatikleştirilemez |

> **DNS otomasyonu için güvenli kalıp:** DNS API anahtarını tüm zone'a yetkili vermek yerine `_acme-challenge.<ad>` için ayrı, yetkisi sınırlı bir doğrulama zone'una **CNAME** devret. Böylece otomasyon yalnızca doğrulama kayıtlarını yazabilir (Modül 18).

### 5. CA Ne Teslim Eder, Sen Ne Yaparsın

| Teslim edilen | Anlamı | Yapılacak |
| :--- | :--- | :--- |
| Yaprak (`www.example.com.crt`) | Senin sertifikan | Anahtarınla eşleştiğini doğrula |
| Ara zincir (`ca-bundle.crt`, `.p7b`) | Yaprağı imzalayan ara CA(lar) | Sunucuya yaprakla birlikte ver; sıra **yaprak → ara** |
| Kök | Genelde teslim edilir ama gerekmez | Sunucuya koyma, istemcilerin güven deposunda zaten vardır |

**Private anahtar hiçbir zaman CA'ya, e-postaya veya sohbete gitmez.** CSR yalnız public anahtar taşır (Modül 03). CA'nın "senin için anahtar üretip PFX gönderdiği" kolaylık seçeneğinden kaçın; anahtarı üreten taraf bilir. Her yenilemede **yeni anahtar** üret; aynı anahtarı yıllarca taşımak sızıntının etkisini büyütür.

---

## Çözümlü örnekler

Örnekler `/lab/pki/21-public/` dizini varsayımıyla yazılmıştır. `example.com` RFC 2606'nın ayrılmış örnek alan adıdır; gerçek başvuruda kendi alan adın yazılır. **Doğrulama durumu:** Örnek 1 ve Örnek 3'ün AIA kısmı OpenSSL 3.5.5'te denendi; IIS ve cihaz adımları referanstır. Git Bash kullanıyorsan komutlardan önce `export MSYS_NO_PATHCONV=1` yaz (Modül 01 Sık hatalar).

### Örnek 1: Public CA İçin Anahtar ve CSR Üret

```bash
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
  -keyout www.example.com.key -out www.example.com.csr \
  -subj "/C=TR/O=Ornek A.S./CN=www.example.com" \
  -addext "subjectAltName=DNS:www.example.com,DNS:example.com"
chmod 600 www.example.com.key
openssl req -in www.example.com.csr -noout -verify -text | grep -E "verify|Subject:|DNS:"
```

*(RSA gerekiyorsa `-newkey ec -pkeyopt ec_paramgen_curve:P-256` yerine `-newkey rsa:2048` yaz. Üretimde `-noenc` yerine anahtarı korumalı üretmek veya sunucuda üretmek tercih edilir; paylaşılan makinede düz metin anahtar bırakma.)*

> **Tahmin et:** Public CA bu CSR'daki `O=Ornek A.S.` alanını DV başvurusunda sertifikaya yazar mı?

**Beklenen (Örnek 1):** `Certificate request self-signature verify OK`, `Subject: C=TR, O=Ornek A.S., CN=www.example.com` ve `DNS:www.example.com, DNS:example.com`. DV'de CA kurum alanını yazmaz; yalnız alan adlarını doğrular, `O` yalnız OV'de doğrulanıp sertifikaya girer. SAN'daki her ad doğrulanır.

### Örnek 2: Başvurudan Önce Ön Kontrol

```bash
dig +short A www.example.com
dig +short CAA example.com
dig +short CAA www.example.com
curl -sI http://www.example.com/.well-known/acme-challenge/ornek | head -n 1
dig +short TXT _acme-challenge.www.example.com
```

- `A` kaydı: ad gerçekten çözülüyor ve beklediğin sunucuya gidiyor mu?
- `CAA`: kayıt **varsa** yalnızca listedeki CA basabilir (Modül 10 §4). İstediğin CA listede yoksa başvuru ancak CAA düzeltilince geçer.
- HTTP doğrulaması için `curl` dışarıdan 80 portuna ulaşıldığını gösterir (yanıtın 404 olması sorun değildir, bağlantı kurulması önemlidir).
- Eski `_acme-challenge` TXT kalıntısı doğrulamayı karıştırabilir.

**Beklenen (Örnek 2):** Ad çözülür, CAA ya boş ya da seçtiğin CA'yı içerir, `curl` bir HTTP durum satırı döndürür. Bağlantı zaman aşımı veriyorsa HTTP doğrulaması başarısız olur; DNS doğrulamasına geç.

### Örnek 3: Gelen Dosyaları Kurmadan Önce Doğrula

CA'dan `www.example.com.crt` (yaprak) ve `ca-bundle.crt` (ara) geldi:

```bash
openssl x509 -in www.example.com.crt -noout -subject -issuer -dates -ext subjectAltName
openssl pkey -in www.example.com.key -pubout | openssl dgst -sha256
openssl x509 -in www.example.com.crt -pubkey -noout | openssl dgst -sha256
cat www.example.com.crt ca-bundle.crt > fullchain.pem
openssl verify -untrusted ca-bundle.crt www.example.com.crt
```

İki SHA-256 özeti aynı olmalıdır (Modül 01/09 E sınıfı). Linux'ta son komut sistem güven deposuna karşı doğrular; Windows'ta eşdeğeri `certutil -verify -urlfetch www.example.com.crt`.

**Ara sertifika gelmediyse veya eksikse AIA'dan indir** (denendi, Let's Encrypt yaprağıyla):
```bash
openssl x509 -in www.example.com.crt -noout -ext authorityInfoAccess
curl -s <"CA Issuers" adresi> -o ara.der
openssl x509 -inform DER -in ara.der -noout -subject -issuer
```

**Beklenen (Örnek 3):** `CA Issuers - URI:http://...` satırı, indirilen sertifikanın `subject` değeri yaprağın `issuer` değeriyle aynıdır. AIA yanıtı bazı CA'larda PEM, bazılarında DER'dir (Modül 02: içeriğe bak, uzantıya değil).

### Örnek 4: Kurulum

**Nginx / Linux (Modül 15):**
```nginx
ssl_certificate     /etc/ssl/example/fullchain.pem;   # yaprak + ara
ssl_certificate_key /etc/ssl/example/www.example.com.key;
```

**IIS / Windows** (CSR'ı bu sunucuda `certreq -new` ile ürettiysen, Modül 05 Örnek 5):
```powershell
certreq -accept C:\lab\pki\21-public\www.example.com.cer
Import-Certificate -FilePath C:\lab\pki\21-public\ara.cer -CertStoreLocation Cert:\LocalMachine\CA
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey
```
`certreq -accept` yalnızca CSR'ın üretildiği makinede çalışır (bekleyen anahtarla eşleştirir). Başka makinede kurulacaksa anahtarla birlikte PFX gerekir (Modül 02). Ara sertifikalar `LocalMachine\CA` deposuna girer; CA `.p7b` verdiyse `Import-Certificate` içindeki tüm sertifikaları alır, PEM bundle'ını ise tek tek ayır. Binding adımı Modül 07 Senaryo B'dedir.

**Cihaz arayüzü** (firewall, yük dengeleyici, vCenter): CSR'ı cihazda üret, gelen yaprağı ve ara zinciri yükle. Cihaz PFX isterse:
```bash
openssl pkcs12 -export -in www.example.com.crt -inkey www.example.com.key \
  -certfile ca-bundle.crt -out www.example.com.pfx
```
Eski cihaz PFX'i açamazsa `-legacy` notu Modül 02'dedir.

### Örnek 5: Dışarıdan Doğrula

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com -showcerts </dev/null 2>/dev/null | grep -c "BEGIN CERTIFICATE"
openssl s_client -connect www.example.com:443 -servername www.example.com </dev/null 2>/dev/null | grep "Verify return code"
dig +short CAA example.com
```

Tarayıcı eksik ara sertifikayı önbellekten veya AIA'dan tamamlayıp seni yanıltabilir; `s_client` ve `curl` tamamlamaz, bu yüzden sunucunun **gerçekte gönderdiği** zinciri onlar gösterir. Ek olarak herkese açık araçlar kullan: SSL Labs sunucu testi (zincir, protokol, cihaz uyumu) ve `crt.sh` (sertifikanın Certificate Transparency kaydı, Modül 10).

**Beklenen (Örnek 5):** Sertifika sayısı **2 veya daha fazla** (yaprak + ara), `Verify return code: 0 (ok)`. `1` görüyorsan ara sertifika eksiktir (Modül 15).

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** CSR imzası doğrulanır, Subject ve iki DNS SAN görünür.
2. **Örnek 2:** Ad çözülür, CAA boş veya seçilen CA'yı içerir, HTTP bağlantısı kurulur.
3. **Örnek 3:** Public key özetleri aynı, `CA Issuers` URL'si var, ara sertifika yaprağın issuer'ıyla eşleşir.
4. **Örnek 4:** IIS'te `certreq -accept` sonrası `HasPrivateKey = True`; Nginx'te yaprak + ara zincir dosyası bağlanır (referans).
5. **Örnek 5:** En az 2 sertifika gönderilir, `Verify return code: 0 (ok)`.

---

## Sık hatalar

- **Private anahtarı CA'ya veya e-postayla göndermek:** CSR yalnız public anahtar taşır. Anahtar hiç sunucudan çıkmaz, her yenilemede yenisi üretilir.
- **Ara sertifikayı kurmamak:** Tarayıcıda çalışır, curl/Java/API istemcisinde `error 20` verir (Modül 09 C sınıfı). Her zaman `s_client` ile dışarıdan test et.
- **Wildcard'ı apex'i de kapsıyor sanmak:** `*.example.com` yalnızca tek seviye alt adı kapsar; `example.com` SAN'a ayrıca yazılır.
- **CAA'yı atlamak:** Başvuru "CAA check failed" ile reddedilir; ilk bakılacak yer `dig CAA` (Modül 10).
- **CSR'ı bir makinede üretip kurulumu başka makinede yapmak:** `certreq -accept` bekleyen anahtarı bulamaz, `HasPrivateKey = False` olur (Modül 05). Anahtarla birlikte PFX taşı.
- **Süreyi yıllık sanmak:** 200 günlük tavan 15 Mart 2026'dan beri geçerli; yenileme otomasyonu ve süre uyarısı olmadan public sertifika kesintiye döner (Modül 18, Modül 24).
- **İç ada public sertifika istemek:** `.local`, kısa ad ve özel IP reddedilir; iç servisler için özel CA (Modül 04/06) veya gerçek alan adı + DNS doğrulaması kullanılır.

Public sertifikanın başvurudan kuruluma kadar yolu bu modülle tamamlanır. Modül 22'de (ECC) bu CSR ve kurulum adımlarının ECDSA anahtarlarla farkları, uyumluluk sınırları ve çift sertifika (RSA + ECC) kalıbı ele alınır.

---

## Kaynaklar

- CA/Browser Forum — *Baseline Requirements*: `https://cabforum.org/working-groups/server/baseline-requirements/requirements/`
- Let's Encrypt — *Challenge Types* (HTTP-01, DNS-01, wildcard kuralı): `https://letsencrypt.org/docs/challenge-types/`
- IETF RFC 8555 — *ACME*: `https://www.rfc-editor.org/rfc/rfc8555`
- IETF RFC 8659 — *CAA*: `https://datatracker.ietf.org/doc/html/rfc8659`
- IETF RFC 9525 — *Service Identity in TLS* (wildcard eşleşme kuralı): `https://www.rfc-editor.org/rfc/rfc9525`
- OpenSSL Man — *openssl-req*, *openssl-x509* (`-checkhost`, `-ext`): `https://docs.openssl.org/3.0/man1/`
- Qualys SSL Labs — *SSL Server Test*: `https://www.ssllabs.com/ssltest/`
- Certificate Transparency arama: `https://crt.sh/`
