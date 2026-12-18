# Modül 11: TLS 1.2/1.3, mTLS ve OCSP

## Giriş

TLS bağlantısının **nasıl kurulduğunu**, karşılıklı sertifika doğrulamasını (mTLS) ve iptal durumunun canlı sorgulanmasını (OCSP) anlatır; ayrıca load balancer ve proxy'lerin TLS'i nerede sonlandırdığını.

**Ne zaman bu modüle gelirsin:**
- TLS 1.2 ve 1.3 farkını `s_client` çıktısında görmek istiyorsan,
- İstemci sertifikası isteyen bir hizmet kuracaksan,
- Load balancer arkasında sertifikanın nerede durması gerektiğini bilmek istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **El sıkışma (handshake)** | İstemci ve sunucunun TLS'te sürüm, algoritma ve anahtar üzerinde anlaşma adımları |
| **Cipher suite** | Bağlantıda kullanılan şifreleme algoritma takımı |
| **mTLS** | Sunucunun yanında istemcinin de sertifikayla doğrulandığı TLS |
| **OCSP** | Sertifikanın iptal durumunu canlı soran protokol; CRL'e alternatif |
| **OCSP stapling / must-staple** | Sunucunun OCSP yanıtını kendisinin ekleyip sunması / bunu zorunlu kılan sertifika uzantısı |
| **Offload / re-encrypt / passthrough** | TLS'in load balancer'da sonlandığı, yeniden şifrelendiği veya olduğu gibi geçirildiği modlar |

**Önkoşul:** Modül 01–04.

---

## Hedef

Bu modülün sonunda:
- TLS 1.2 ve 1.3 el sıkışmalarının `s_client` çıktısında ayırt edilmesini (RTT, cipher suite adlandırması, anahtar değişimi),
- mTLS'in `s_server -Verify` ile kurulmasını ve istemci sertifikasız bağlantının reddini,
- Yerel bir OCSP responder ile `good` / `revoked` yanıtının sorgulanmasını,
- OCSP stapling ve must-staple'ın ne işe yaradığını ve CRL ile farkını,
- TLS'in load balancer/proxy üzerinde sonlandığı modları (offload, re-encrypt, passthrough) ve TLS inspection'ın sertifika sonuçlarını

öğrenmiş olacaksın.

---

## Kavram

### 1. TLS 1.2 vs 1.3: El Sıkışması ve Cipher Suite

Modül 01'de el sıkışmanın mantığını görmüştün; şimdi protokol farklarına bak:

```text
TLS 1.2 (2-RTT)                      TLS 1.3 (1-RTT)
ClientHello  ----------------->      ClientHello + key_share ------->
             <-----------------      ServerHello + key_share
             ServerHello                     {EncryptedExtensions}
             Certificate                     {Certificate}
             ServerKeyExchange               {CertificateVerify}
             ServerHelloDone                 {Finished}
ClientKeyExchange ----------->       {Finished} ----------------->
ChangeCipherSpec                     [uygulama verisi akar]
Finished
[uygulama verisi]
```

- **TLS 1.3 (RFC 8446):** Anahtar değişimi **her zaman (EC)DHE**'dir; ileriye dönük gizlilik (PFS) zorunludur. RSA anahtar değişimi, CBC modları, RC4, SHA-1, sıkıştırma ve yeniden müzakere (renegotiation) kaldırılmıştır. Sunucu mesajlarının çoğu şifreli gider; el sıkışma 1-RTT'de biter.
- **Cipher suite adlandırması:** TLS 1.2 adı dört parçadır: `ECDHE-RSA-AES256-GCM-SHA384` = anahtar değişimi - kimlik doğrulama - şifre - PRF özeti. TLS 1.3 adı iki parçadır: `TLS_AES_256_GCM_SHA384` = şifre - HKDF özeti. Anahtar değişimi ve kimlik doğrulama TLS 1.3'te suite adında **yer almaz**; ayrı uzantılarla (key_share, signature_algorithms) müzakere edilir.
- **0-RTT (early data):** TLS 1.3 opsiyonel olarak ilk mesajda veri göndermeye izin verir; **replay riski** vardır ve yalnızca idempotent işlemler için düşünülmelidir (RFC 8446 §8). Bu sette 0-RTT kullanılmaz.
- TLS 1.0/1.1 kullanımdan kaldırılmıştır (RFC 8996); modern istemciler TLS 1.2 altını reddeder.

### 2. mTLS: Karşılıklı Kimlik Doğrulama

Normal TLS'te yalnızca **sunucu** kimliğini kanıtlar. mTLS'te sunucu, istemciden de sertifika ister (`CertificateRequest`); istemci private key'iyle imzalayarak kimliğini kanıtlar. Kullanım: servisler arası API, zero-trust erişim, cihaz kimliği.

- İstemci sertifikasında **`clientAuth` EKU** (`1.3.6.1.5.5.7.3.2`) bulunmalıdır; sunucu tarafı bunu doğrular.
- TLS 1.3'te istemcinin sertifika mesajları el sıkışma içinde **şifreli** gider; bu yüzden hata belirtileri TLS 1.2'den farklı görünür (örnek alert metni sürüme göre değişir). El sıkışma sonrası (post-handshake) istemci kimlik doğrulaması ise ayrı, opsiyonel bir özelliktir; normal mTLS akışı değildir.
- mTLS için özel CA gerekir: public CA'lar istemci sertifikası (`clientAuth` EKU) profili sunmaz veya kısıtlar (Modül 10 karar ağacı).

### 3. OCSP ve Stapling: İptal Kontrolü Canlı Bağlantıda

CRL (Modül 04) bir **liste**dir; istemci indirir, listeyi arar. OCSP (RFC 6960) ise **tek sertifika için anlık soru**dur:

| | CRL | OCSP |
| :--- | :--- | :--- |
| Birim | Tüm iptal listesi | Tek sertifika durumu |
| Yanıt | `R` kaydı / listede yok | `good` / `revoked` / `unknown` |
| Bant genişliği | Liste büyüdükçe artar | Sabit, küçük |
| Gizlilik | İstemci listeyi indirir, CA kimin bağlandığını bilmez | Responder, hangi sertifikanın sorulduğunu görür |
| Bayatlama | `NextUpdate` | Yanıt `nextUpdate` + stapling ile sunucu tarafı |

- **Stapling (RFC 6066 `status_request`):** Sunucu, OCSP yanıtını kendisi periyodik alır ve TLS el sıkışmasında istemciye **hazır sunar**. İstemcinin responder'a erişmesi gerekmez; gecikme ve gizlilik sorunu çözülür.
- **Must-staple (RFC 7633):** Sertifikaya `TLS Feature: status_request` uzantısı konur; istemci, stapled yanıt yoksa bağlantıyı **reddeder**. Soft-fail (yanıt alınamazsa devam et) davranışını kapatmanın tek yolu budur.
- `good` yanıtı yalnızca **iptal edilmediğini** söyler; süre ve SAN kontrolü istemcinin kendi işidir (Modül 09'un beş kontrolü birbirinin yerine geçmez).

> **Public tarafta OCSP artık geri çekiliyor (doğrulanmalı):** Let's Encrypt 2025'te OCSP hizmetini sonlandırıp yalnızca CRL'e geçti ve CA/Browser Forum kurallarında sunucu sertifikaları için OCSP zorunlu olmaktan çıktı; tarayıcılar kendi iptal listelerini (ör. Chrome CRLSet, Firefox CRLite) kullanıyor. Bu yüzden public sertifikalarda stapling/must-staple'a güvenmeyin, güncel durumu CA'nızın duyurularından kontrol edin. Özel PKI'da (AD CS, NPS, OpenSSL CA) CRL ve OCSP bu modüldeki gibi geçerlidir.

### 4. TLS Nerede Sonlanır? Offload, Re-encrypt, Passthrough ve Inspection

Sertifika illa uygulama sunucusunda durmaz; mimariye göre TLS farklı noktalarda sonlanır ve her modun sertifika yükü farklıdır:

| Mod | TLS nerede biter | Sertifika nerede | Tipik iz |
| :--- | :--- | :--- | :--- |
| **Offload (termination)** | LB/proxy | Sunucu sertifikası + private key LB'de; arka taraf düz HTTP | LB→backend `http://` |
| **Re-encrypt (bridge)** | İki kez: LB'de ve backend'de | LB'de frontend sertifikası; backend'de kendi sertifikası; LB→backend ayrı TLS | LB→backend `https://` |
| **Passthrough (L4)** | Yalnız backend | Sertifika yalnız backend'de; LB SNI'ı görür ama içeriği çözmez | L4 / `mode tcp` |
| **TLS inspection** | Kurumsal middlebox'ta çözülür, yeniden şifrelenir | Middlebox her site için dinamik sertifika üretir; istemcilerde **internal CA kökü** şart | Kurumsal proxy/firewall zinciri |

- **Offload**'da private key LB'ye taşınır: anahtar yönetimi ve denetim yükü LB'ye geçer; backend trafiği düz metin olduğu için LB→backend segmenti ayrıca korunmalıdır (aynı ağ segmenti veya re-encrypt).
- **Re-encrypt**'te backend sertifikası çoğunlukla **internal CA**'dan gelir (Modül 04/10); LB'nin backend'i doğrulayabilmesi için bu köke güvenmesi ve backend sertifikasının SAN'ının LB'nin bağlandığı adla eşleşmesi gerekir — "backend'de sertifika hatası" sorunlarının kökü genellikle buradadır (Modül 09 B/C sınıfları).
- **mTLS + LB:** İstemci sertifikası offload noktasında sonlanır; backend istemci kimliğini ancak LB'nin aktardığı başlıklardan öğrenir. Gerçek uçtan uca mTLS gerekiyorsa re-encrypt veya passthrough seçilir (Kavram §2 akışı ancak o zaman korunur).
- **TLS inspection** kurumsal internal CA kökünün tüm istemcilere dağıtılmasını zorunlu kılar (Modül 15 güven deposu); kökü olmayan istemci her sitede zincir hatası görür. Inspection ayrıca certificate pinning ve CT beklentileriyle çakışabilir; public sertifikalardaki EKU/kısıt değişiklikleri inspection zincirinde farklı görünür (Modül 10).

---

## Çözümlü örnekler

Örnekler `/lab/pki/11-tls/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Arka plan servisleri (`s_server`, OCSP responder) örneklerde her adımda kapatılır (`kill`); gerçek kullanımda açık port bırakılmaz.

### Örnek 1: Test Dosyalarını Hazırla ve Sürümü Kontrol Et

```bash
cp ../01-temel/test.key ../01-temel/test.crt .
openssl version
```

**Beklenen (Örnek 1):** `OpenSSL 3.x.x ...`.

### Örnek 2: TLS 1.2 ve 1.3 El Sıkışmasını Yan Yana Gör

Test sunucusunu başlat (Modül 01'in self-signed sertifikası):
```bash
openssl s_server -accept 4433 -cert test.crt -key test.key -www &
```

TLS 1.2 ile bağlan:
```bash
openssl s_client -connect localhost:4433 -tls1_2 </dev/null 2>/dev/null | \
  grep -E "Protocol|Cipher|Verify return code"
```

TLS 1.3 ile bağlan:
```bash
openssl s_client -connect localhost:4433 -tls1_3 </dev/null 2>/dev/null | \
  grep -E "Protocol|Cipher|Verify return code"
```

> **Tahmin et:** İki çıktının `Cipher` satırları nasıl farklı görünecek? `Verify return code` kaç olacak (sertifika self-signed)?

**Beklenen (Örnek 2):**
- TLS 1.2: `Protocol : TLSv1.2`, `Cipher : ECDHE-RSA-AES256-GCM-SHA384` (veya müzakere edilen başka bir ECDHE suite).
- TLS 1.3: `Protocol : TLSv1.3`, `Cipher : TLS_AES_256_GCM_SHA384`.
- Her ikisinde `Verify return code: 18 (self signed certificate)` — bu bir arıza değil, Modül 09 C sınıfının beklenen görünümüdür; güven deposu bu self-signed kökü içermiyor.

Sunucuyu kapat:
```bash
kill %1
```

### Örnek 3: mTLS — Mini CA, Sunucu ve İstemci Sertifikası

Bu örnekteki mini CA **yalnızca temsilî demo içindir**; anahtar parolasızdır. Gerçek CA anahtarı parolalı ve korumalı üretilir (Modül 04/12). Tam CA yapısı Modül 04'te kurulur.

**1) Mini CA'yı üret:**
```bash
mkdir -p ca/newcerts
touch ca/index.txt
echo 1000 > ca/serial
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ca/ca.key
chmod 600 ca/ca.key
openssl req -new -x509 -key ca/ca.key -out ca/ca.crt -days 3650 -sha256 \
  -subj "/C=TR/O=PKI Lab/CN=PKI Lab TLS Demo CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
```

**2) CA config dosyasını (`tls-ca.cnf`) yaz:**
```ini
[ca]
default_ca = CA_default

[CA_default]
dir             = /lab/pki/11-tls/ca
database        = $dir/index.txt
new_certs_dir   = $dir/newcerts
serial          = $dir/serial
certificate     = $dir/ca.crt
private_key     = $dir/ca.key
default_md      = sha256
default_days    = 365
policy          = policy_any
copy_extensions = copy

[policy_any]
commonName       = supplied
countryName      = optional
organizationName = optional

[server_cert]
basicConstraints = critical,CA:FALSE
keyUsage         = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth

[client_cert]
basicConstraints = critical,CA:FALSE
keyUsage         = critical,digitalSignature
extendedKeyUsage = clientAuth
```

**3) Sunucu ve istemci sertifikalarını imzala:**
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out server.key
openssl req -new -key server.key -out server.csr \
  -subj "/C=TR/O=PKI Lab/CN=app01.lab.local" \
  -addext "subjectAltName=DNS:app01.lab.local,DNS:localhost"
openssl ca -config tls-ca.cnf -extensions server_cert -batch -notext -md sha256 \
  -in server.csr -out server.crt

openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out client.key
openssl req -new -key client.key -out client.csr \
  -subj "/C=TR/O=PKI Lab/CN=demo-client"
openssl ca -config tls-ca.cnf -extensions client_cert -batch -notext -md sha256 \
  -in client.csr -out client.crt
```

**4) mTLS sunucusunu başlat** (`-Verify 1`: istemci sertifikası **zorunlu** ve doğrulanır):
```bash
openssl s_server -accept 4433 -cert server.crt -key server.key \
  -CAfile ca/ca.crt -Verify 1 -www &
```

**5) İstemci sertifikası OLMADAN bağlan:**
```bash
openssl s_client -connect localhost:4433 -CAfile ca/ca.crt </dev/null
```

**Beklenen (Örnek 3, sertifikasız):** El sıkışması düşer; `tlsv13 alert certificate required` benzeri bir alert görünür (örnek alert metni TLS sürümüne göre değişir). Sunucu kimliğini kanıtlasa bile istemci kanıtı yoksa bağlantı kurulmaz.

**6) İstemci sertifikasıyla bağlan:**
```bash
openssl s_client -connect localhost:4433 -CAfile ca/ca.crt \
  -cert client.crt -key client.key </dev/null 2>/dev/null | \
  grep -E "Protocol|Cipher|Verify return code"
```

**Beklenen (Örnek 3, sertifikalı):** `Verify return code: 0 (ok)` — iki taraf da birbirini doğruladı.

Sunucuyu kapat:
```bash
kill %1
```

### Örnek 4: OCSP Responder — `good` ve `revoked` Yanıtını Canlı Gör

**1) Yerel responder'ı başlat** (Mini CA'nın `index.txt` veritabanını okur):
```bash
openssl ocsp -index ca/index.txt -CA ca/ca.crt -rkey ca/ca.key \
  -rsigner ca/ca.crt -port 8888 -text &
```

**2) Sunucu sertifikasının durumunu sor:**
```bash
openssl ocsp -issuer ca/ca.crt -cert server.crt \
  -url http://127.0.0.1:8888 -CAfile ca/ca.crt -resp_text
```

**Beklenen (Örnek 4, ilk sorgu):** `server.crt: good` ve yanıtta `Cert Status: good`, `This Update` / `Next Update` alanları.

**3) Sertifikayı iptal et, responder'ı yeniden başlat ve tekrar sor:**
```bash
openssl ca -config tls-ca.cnf -revoke server.crt -crl_reason keyCompromise -batch
kill %1
openssl ocsp -index ca/index.txt -CA ca/ca.crt -rkey ca/ca.key \
  -rsigner ca/ca.crt -port 8888 -text &
openssl ocsp -issuer ca/ca.crt -cert server.crt \
  -url http://127.0.0.1:8888 -CAfile ca/ca.crt -resp_text
```

**Beklenen (Örnek 4, iptal sonrası):** `server.crt: revoked` ve yanıtta `Revocation Time`. Responder `index.txt`'yi başlangıçta bir kez okur; iptal sonrası yanıtın değişmesi için yeniden başlatılması gerekir.

> **Sonuç notu:** `server.crt` artık iptalidir — Örnek 3'teki mTLS sunucusu bu sertifikayla yeniden başlatılırsa istemciler iptal kontrolünde bağlantıyı keser. Bu, Modül 04 Örnek 7-8'deki iptal/yeniden issuance akışının aynısıdır.

Responder'ı kapat:
```bash
kill %1
```

**Stapling nerede?** Bu örnekte responder'a istemci doğrudan sorar. Üretimde sunucu (ör. Nginx `ssl_stapling on;`) yanıtı kendisi alır ve el sıkışmada sunar; istemci `-status` ile ister:
```bash
openssl s_client -connect host:443 -servername host -status </dev/null
```
Stapling yapılandırılmış gerçek bir sunucuda (ör. Nginx `ssl_stapling on;`) `-status` çıktısında `OCSP Response Status: successful` ve stapled yanıt görülür. Must-staple uzantısı taşıyan sertifikada stapled yanıt yoksa istemci bağlantıyı reddeder (Kavram §3).

---

## Beklenen çıktı (toplu özet)

1. **Örnek 2:** TLS 1.2'de dört parçalı cipher adı (`ECDHE-RSA-...`), TLS 1.3'te iki parçalı (`TLS_AES_256_GCM_SHA384`); self-signed için `Verify return code: 18`.
2. **Örnek 3:** İstemci sertifikasız mTLS bağlantısı alert ile düşer; `-cert client.crt -key client.key` ile `Verify return code: 0 (ok)`.
3. **Örnek 4:** OCSP sorgusu önce `server.crt: good`, iptalden sonra `server.crt: revoked`.

---

## Sık hatalar

- **`Verify return code: 18`'i arıza sanmak:** Self-signed test sertifikasında bu beklenen koddur (Modül 09 C sınıfı). Örnekte kök güveni `-CAfile` ile verilir; üretimde kök dağıtımı GPO/güven deposu iledir.
- **mTLS'te istemci sertifikasına `serverAuth` koymak:** İstemci doğrulaması `clientAuth` ister; yanlış EKU, bağlantının reddine yol açar.
- **Arka plan servislerini açık bırakmak:** `s_server` ve OCSP responder örnek sonunda kapatılmazsa portlar açık kalır ve sonraki adımlar `Address already in use` hatası verir. Her örneğin `kill` satırı çalıştırılmalıdır.
- **İptal edilmiş sertifikayla devam etmek:** Örnek 4'te iptal edilen `server.crt` sonraki adımlarda kullanılamaz; yeni issuance gerekir (Modül 04 Örnek 8 kalıbı).
- **OCSP `good` yanıtını tam doğrulama sanmak:** Süre, SAN ve zincir kontrolleri istemcide ayrıca yapılır; OCSP yalnızca iptal durumunu söyler.
- **TLS 1.3-only'yi istemci envanteri çıkarmadan açmak:** Eski istemciler `protocol version` alert'i ile düşer; önce envanter, sonra kısıt (Modül 18).
- **LB arkasındaki zincir hatasını sunucuda aramak:** Offload modunda istemcinin gördüğü sertifikayı LB sunar; `s_client` ile doğrulama önce LB'ye yapılmalıdır, backend'e değil (Modül 09 C sınıfı).

Sertifikaların TLS içinde fiilen nasıl çalıştığı ve iptal kontrolünün canlı bağlantıdaki hali bu modülle görülür. Modül 12'de (CA Yönetişimi — CP/CPS, Roller, Key Ceremony, Anahtar Saklama) bu CA'nın kurumsal disiplini ele alınır: politika belgeleri, rol ayrımı, ceremony ve anahtar koruma katmanları.

---

## Kaynaklar

- IETF RFC 8446 — *The Transport Layer Security (TLS) Protocol Version 1.3*: `https://datatracker.ietf.org/doc/html/rfc8446`
- IETF RFC 5246 — *TLS 1.2*: `https://datatracker.ietf.org/doc/html/rfc5246`
- IETF RFC 8996 — *Deprecating TLS 1.0 and TLS 1.1*: `https://datatracker.ietf.org/doc/html/rfc8996`
- IETF RFC 6960 — *Online Certificate Status Protocol (OCSP)*: `https://datatracker.ietf.org/doc/html/rfc6960`
- IETF RFC 6066 — *TLS Extensions (status_request / stapling)*: `https://datatracker.ietf.org/doc/html/rfc6066`
- IETF RFC 7633 — *TLS Feature Extension (must-staple)*: `https://datatracker.ietf.org/doc/html/rfc7633`
- OpenSSL Man Sayfaları (`man 1 openssl-s_server`, `man 1 openssl-s_client`, `man 1 openssl-ocsp`): `https://docs.openssl.org/3.0/man1/`
- nginx documentation — *ngx_http_proxy_module (`proxy_ssl_certificate`, `proxy_ssl_name`; re-encrypt tarafı)*: `https://nginx.org/en/docs/http/ngx_http_proxy_module.html`
