# Modül 20: İleri Konular (Özet) — HSM, Smart Card/WHfB, step-ca, Vault PKI, Post-Kuantum

## Giriş

Temel setin ötesine uzanan **ileri konuları özet** düzeyinde anlatır: HSM, akıllı kart/WHfB, alternatif CA ürünleri ve post-kuantum hazırlığı. Derinleşme yönleri kaynaklarda işaretlidir.

**Ne zaman bu modüle gelirsin:**
- Root anahtarını donanımda tutmayı düşünüyorsan,
- step-ca, Vault veya EJBCA arasında seçim yapıyorsan,
- Post-kuantum geçişin sana ne zaman dokunacağını merak ediyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **HSM / PKCS#11** | Anahtarı donanım içinde tutan cihaz / ona erişim standardı |
| **SoftHSM2** | Yazılımdan HSM taklidi; deneme amaçlı |
| **WHfB** | Windows Hello for Business: sertifika veya anahtarla parolasız giriş |
| **Vault PKI** | HashiCorp Vault'un kısa ömürlü sertifika üretme motoru |
| **Post-kuantum (PQC)** | Kuantum bilgisayara dayanıklı algoritmalar |
| **Crypto-agility** | Algoritmayı sistemi bozmadan değiştirebilme yeteneği |
| **EJBCA / Dogtag** | AD CS'e alternatif kurumsal CA ürünleri; Windows GPO auto-enrollment sınırları Kavram §6'da |

**Önkoşul:** Modül 01–19 (özellikle 04, 06, 12).

---

## Hedef

Bu modülün sonunda:
- HSM ihtiyacının (ne zaman, hangi seviye) gerekçelendirilmesini ve SoftHSM2 ile PKCS#11 akışını,
- Smart card/WHfB mimarisini ve AD eşleme bağıntısını,
- step-ca / Vault PKI / AD CS / EJBCA / Dogtag arasında senaryoya göre seçim kriterlerini (EJBCA ve Dogtag için AD CS ile fark ve auto-enrollment sınırı dahil),
- Post-kuantum geçiş için envanter ve crypto-agility planı taslağını

öğrenmiş olacaksın. Bu, ana setin son modülüdür (21–25 tamamlayıcıdır); derinleşme yönleri kaynaklarda işaretlidir.

---

## Kavram

### 1. HSM: Anahtarın Donanım Sınırı

- **HSM (Hardware Security Module):** private anahtar cihaz içinde üretilir ve **dışarı çıkmaz** (non-exportable); imza/çözme işlemleri cihaz içinde yapılır. Yazılım CA'da anahtar dosyası çalınabilir; HSM'de çalınacak dosya yoktur.
- **FIPS 140-3:** kriptografik modül güvenlik standardı; Level 1–4 (fiziksel kurcalama direnci artar). Sertifika durumu **CMVP** listesinde doğrulanır (Modül 12 saklama hiyerarşisi). "FIPS uyumlu" pazarlama iddiası ≠ sertifikalı modül.
- **PKCS#11:** uygulamaların HSM ile konuştuğu standart API (OpenSSL engine/provider, Java, AD CS KSP üzerinden).
- **Ne zaman gerekir:** offline root CA (ceremony anahtarı), uyumluluk zorunluluğu (finans/kamu), yüksek değerli imza anahtarları (code signing, SAML IdP), anahtar başına kullanım denetimi ihtiyacı. Küçük iç PKI için şart değildir; SoftHSM2 akışı öğretir.
- Bulut HSM (managed) vs cihaz HSM: operasyonel yük vs fiziksel kontrol takası; kök anahtar için offline ceremony disiplini her ikisinde de geçerlidir. Gerçek HSM PIN'leri Modül 12 split knowledge/M-of-N kurallarına tabidir; örneklerdeki demo PIN'leri temsilî değerlerdir.

### 2. Smart Card ve Windows Hello for Business (WHfB)

- **Smart card/PIV:** sertifika + private anahtar kartta; PIN ile korunur; kullanıcı kimliği için `clientAuth` + AD eşlemesi (KB5014754 strong mapping, Modül 13/16).
- **WHfB:** anahtar **TPM'de** üretilir ve saklanır; iki model: *key trust* (anahtar AD'de eşlenir, sertifika gerekmez) ve *certificate trust* (AD CS'ten kullanıcı sertifikası). Phishing direnci: kimlik doğrulama kriptografik ve **cihaza bağlıdır**; parola gibi çalınıp başka yerde kullanılamaz.
- **Ne zaman gerekir:** parola tabanlı MFA'nın phishing'e dirençsiz olduğu kurumsal kimlik; ayrıcalıklı hesaplar; smart card zorunluluğu olan regülasyonlar.
- Karar notu: WHfB kurulumu AD/Entra topolojisine bağlıdır; Modül 06/13 certificate trust modelinin PKI tarafını zaten kapsar.

### 3. step-ca Üretim Mimarisi (Modül 17/18'in Ötesi)

- Örneklerde tek süreçtir; üretimde: kalıcı DB + yedek (Modül 18 Örnek 4), provisioner politikaları (JWK tek kullanımlık, ACME challenge kısıtları, OIDC ile SSO), SSH CA entegrasyonu (Modül 17), kök/intermediate ayrımı ve anahtarın HSM/KMS'e taşınması.
- **Ne zaman seçilir:** küçük-orta ölçek, ACME + SSH tek çatıda, hafif operasyon, cloud-native ekipler. AD entegrasyonu/GPO autoenrollment gerekiyorsa AD CS; büyük ölçek kurumsal CA yönetimi gerekiyorsa EJBCA gibi tam CA platformları değerlendirilir.

### 4. Vault PKI: Kısa Ömürlü Sertifika Servisi

- HashiCorp Vault'un `pki` secrets engine'i: rol tabanlı issuance (`allowed_domains`, `max_ttl`), dinamik kısa ömürlü sertifikalar, uygulama kimliğiyle (AppRole/K8s auth) yetkilendirme.
- **Ne zaman seçilir:** mikroservis/mTLS yoğun ortamlar (Modül 11), servis başına saatlik/günlük sertifika, secret yönetimiyle tek platform. Kök CA disiplini (ceremony, offline kök) Vault'ta da geçerlidir; Vault intermediate olarak konumlandırılır.

| Kriter | AD CS | step-ca | Vault PKI | OpenSSL CA (Modül 04) |
| :--- | :--- | :--- | :--- | :--- |
| AD/GPO entegrasyonu | Güçlü | Yok | Yok | Yok |
| ACME | NDES/SCEP ağırlıklı | Yerleşik | Yerleşik (rol bazlı) | Yok |
| SSH CA | Yok | Yerleşik | SSH engine ayrı | Manuel |
| Ölçek/operasyon | Kurumsal | Hafif | Hafif-orta | Örnek/küçük |
| Tipik senaryo | Windows kurumu | Karma küçük-orta | Cloud-native mTLS | Öğretim/prototip |

### 5. Post-Kuantum Hazırlık

- **Tehdit modeli:** "harvest now, decrypt later" — bugün kaydedilen şifreli trafik, ileride kuantum bilgisayarla çözülebilir. Uzun ömürlü gizlilik gerektiren veri (sağlık, devlet, finans arşivleri) için risk **bugündür**.
- **Standartlar (NIST, Ağustos 2024'te finalize):** FIPS 203 **ML-KEM** (anahtar kapsülleme), FIPS 204 **ML-DSA** (imza), FIPS 205 **SLH-DSA** (imza, hash tabanlı). NIST ayrıca Mart 2025'te yedek KEM olarak **HQC**'yi seçti; **FN-DSA** (Falcon tabanlı, FIPS 206) taslak aşamasındaydı. Güncel durum NIST CSRC sayfasından doğrulanmalıdır. TLS'te hibrit anahtar değişimi (ör. X25519+ML-KEM) yaygınlaşmaktadır.
- **İmza tarafı:** kuantum, imzayı **geçmişe dönük kırmaz** (bugünün imzası yarın taklit edilemez); asıl risk uzun ömürlü **kök/CA anahtarları** ve şifreleme anahtarlarıdır. 10 yıllık root (Modül 04: 3650 gün) bu pencereye girer.
- **Crypto-agility planı:** (1) envanter — hangi algoritma/anahtar uzunluğu nerede (Modül 18 envanteri), (2) veri gizlilik ömrü sınıflaması, (3) hibrit destekli TLS/istemci yükseltmeleri, (4) kök yenileme takviminin PQC ile hizalanması, (5) tedarikçi yol haritaları. Şimdi yapılacak: envanter + izleme; algoritma geçişi değil, **hazırlık**.

### 6. EJBCA ve Dogtag: AD CS'e Alternatif Kurumsal CA'lar

> **Doğrulama durumu:** Bu bölüm kurulum denemesi değil, ürün belgelerinden ve harici bir kılavuzdan derlenmiş **karar bilgisidir**; bu sette EJBCA veya Dogtag kurulup denenmedi. Sürüm ve lisans bilgisini üreticinin güncel sayfasından doğrula.

| | **EJBCA** | **Dogtag** |
| :--- | :--- | :--- |
| Ne | Java tabanlı, çok protokollü kurumsal CA (Keyfactor). Community (ücretsiz) ve Enterprise (ücretli) sürümü var | Java/Tomcat tabanlı kurumsal CA (Red Hat Certificate System'in açık kaynak sürümü); FreeIPA'nın arkasındaki CA |
| Mimari | CA, RA (talep toplama, DMZ'ye alınabilir), VA/OCSP; veritabanı PostgreSQL/MariaDB/Oracle; uygulama sunucusu WildFly | CA, KRA (anahtar kurtarma), OCSP, TKS/TPS (akıllı kart); arka planda 389 Directory Server |
| Protokoller | ACME, SCEP, EST, CMP, REST | SCEP, EST, CMP, ACME (11.x), REST |
| Windows GPO auto-enrollment | Üreticiye göre **yalnız Enterprise sürümde** (WSTEP/XCEP); Community'de yok | Yok. Windows için SCEP + MDM (Intune) yolu |
| Zor yanı | WildFly/JVM bilgisi ister, bellek yoğun (kılavuza göre en az 2 GB RAM); Docker'daki bellek içi (H2) test kurulumu konteyner silinince **tüm sertifikaları ve CA anahtarlarını kaybeder** | Büyük ölçüde RHEL/FreeIPA ekosistemine bağlı; bağımsız kurulum ve konteyner (systemd bağımlılığı) zor |
| Ne zaman düşünülür | AD CS yerine çok platformlu (Windows + Linux + cihaz + IoT) tek CA istiyorsan ve Java operasyonunu taşıyabiliyorsan | Zaten RHEL + FreeIPA kullanıyorsan |

**AD CS'ten geçerken en önemli karar noktası:** Windows istemcilere sertifikanın otomatik dağıtımı. GPO auto-enrollment AD CS'in en rahat yanıdır; EJBCA Community ve Dogtag bunu vermez. Alternatifler: Intune SCEP profili, TLS sertifikaları için ACME (win-acme, Modül 18) veya `certreq -new` → CA'ya gönder → `certreq -accept` (Modül 05). Bu yüzden AD ortamında CA değiştirmek, güven kökünü dağıtmaktan (GPO ile kolay) çok **talep ve yenileme akışını yeniden kurmak** demektir.

**Karışık istemci ortamında yöntem seçimi (EJBCA örneği):**

| İstemci / sertifika | Yöntem | Not |
| :--- | :--- | :--- |
| Linux sunucu TLS | ACME (`certbot --server` veya `acme.sh`) | En otomatik yol |
| mTLS istemci / kullanıcı sertifikası | Profil tabanlı EE Web / REST | ACME yalnız `serverAuth` TLS sertifikası üretir; `clientAuth` kapsamında değildir |
| Ağ cihazı / MDM | SCEP | AD CS alışkanlığındaki cihazlar SCEP bekler |
| Windows güven kökü | GPO (Trusted Root) veya `certutil -addstore -f Root` | Güven dağıtmak kolay, sertifika yenilemeyi otomatikleştirmek zor |
| Windows uç sertifika | Intune SCEP, win-acme veya `certreq` | Community'de GPO auto-enrollment yok |
| Smartcard Logon | SAN'da UPN (otherName) içeren özel profil | UPN yoksa Windows oturum açma başarısız olur |

**Dikkat:** Profillerde (CA'nın hangi sertifikayı hangi alanlarla basacağını belirleyen şablonlar) Subject/SAN değiştirmeye serbest bırakılan modları kısıt; aksi halde herhangi bir yetkili istemci kendine geniş yetkili sertifika alabilir (Modül 08 ESC mantığının karşılığı). NTP/saat kayması ACME ve sertifika doğrulamayı sessizce bozar.


---

## Çözümlü örnekler

Örnekler `/lab/pki/20-ileri/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir ve tanıtım demosu niteliği taşır (üretim prosedürü değildir). SoftHSM2 ve Vault dev-mode demoları internetten paket indirmesi gerektirir.

### Örnek 1: SoftHSM2 ile PKCS#11 Akışı

```bash
sudo apt-get install -y softhsm2 opensc
softhsm2-util --init-token --free --label "PKI-Lab"   # SO PIN ve user PIN sorar (örnek değeri)
pkcs11-tool --module /usr/lib/softhsm/libsofthsm2.so --login \
  --keypairgen --key-type rsa:2048 --label "demo-key"
pkcs11-tool --module /usr/lib/softhsm/libsofthsm2.so --list-objects
```

> **Ortam notu:** `libsofthsm2.so` yolu dağıtıma göre değişir (`/usr/lib/softhsm/`, `/usr/lib/x86_64-linux-gnu/softhsm/`); `dpkg -L softhsm2 | grep .so` ile bulunur.

> **Tahmin et:** Bu anahtarın private yarısı diskte hangi dosyada? Gerçek HSM'de bu sorunun cevabı ne olurdu?

**Beklenen (Örnek 1):** token oluşur, `--list-objects` çıktısında `demo-key` (private + public) görünür. SoftHSM'de anahtarlar `~/.config/softhsm2/tokens/` altında **yazılım dosyalarıdır** — güvenlik sınırı yoktur; gerçek HSM'de private yarısı cihazdan hiç çıkmaz.

### Örnek 2: Vault PKI Dev-Mode Tanıtımı (isteğe bağlı)

Vault binary kurulumu (resmî HashiCorp belgesi; sürüm seçimi ortama göre yapılır):
```bash
vault server -dev &   # YALNIZCA örnek ortam; kalıcı değil, production'a uygun değil
export VAULT_ADDR='http://127.0.0.1:8200'
vault secrets enable pki
vault write pki/root/generate/internal common_name="Lab Vault Root" ttl=87600h
vault write pki/roles/lab-local allowed_domains=lab.local allow_subdomains=true max_ttl=72h
vault write pki/issue/lab-local common_name=app01.lab.local
```

**Beklenen (Örnek 2):** `issue` çıktısında PEM sertifika + private key + CA zinciri döner; süre `max_ttl` ile sınırlıdır (kısa ömür felsefesi, Modül 17). Sertifika Modül 09 kontrollerinden geçirilebilir (`openssl x509 -text`).

### Örnek 3: Post-Kuantum Envanter Örneği (offline)

Örnek CA'nın uzun ömürlü varlıkları sınıflandırılır:
```bash
openssl x509 -in /lab/pki/04-ca/root-ca/certs/root-ca.crt -noout -subject -dates \
  -text | grep -E "subject=|notBefore|notAfter|Public-Key|Signature Algorithm"
```

Karar tablosu şöyle doldurulur (örnek):

| Varlık | Ömür | Gizlilik/etki ömrü | PQC aksiyonu |
| :--- | :--- | :--- | :--- |
| Root CA (3650 gün) | 10 yıl | Kök güveni uzun | Kök yenilemede PQC/hibrit değerlendir |
| Leaf TLS (365 gün → 47 gün) | Kısa | Oturum gizliliği | Hibrit TLS desteği (istemci/sunucu) |
| Arşiv şifreleme anahtarları | Uzun | **Yüksek risk** | Öncelikli hibrit/PQC geçişi |

**Beklenen (Örnek 3):** RSA 4096/SHA-256 kök tespit edilir; "harvest now" riski taşıyan varlıklar işaretlenir. Çıktı: bir sayfalık crypto-agility hazırlık notu (envanter + öncelik + takvim).

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** token + `demo-key` listesi; SoftHSM'nin yazılım doğasının tespiti.
2. **Örnek 2:** Vault issue PEM çıktısı, `max_ttl` sınırı.
3. **Örnek 3:** kök algoritma/ömür satırları + doldurulmuş PQC karar tablosu.

---

## Sık hatalar

- **SoftHSM2'yi production güveni sanmak:** Anahtarlar diskte yazılım dosyasıdır; demo yalnız API/akış içindir.
- **Vault dev-mode'u kalıcı sanmak:** `-dev` verisi bellektedir, restart'ta kaybolur; production storage + unseal disiplini gerekir.
- **"FIPS uyumlu" etiketiyle yetinmek:** CMVP sertifika numarası ve modül sürümü doğrulanmadan satın alma kararı verilmez.
- **PQC geçişini "algoritma değiştir" sanmak:** Asıl iş envanter, veri ömrü sınıflaması ve crypto-agility'dir; hibrit dönem yıllar sürer.
- **Kısa ömürlü leaf'i PQC önceliği sanmak:** Uzun ömürlü kök ve arşiv şifreleme anahtarları önceliklidir; leaf zaten sık yenilenir (Modül 18).
- **İleri konularda demoları okumadan karar vermek:** Bu modül demoları karar kriterini somutlaştırır; satın alma/kurulum kararı kurumun gereksinim analiziyle verilir.

Ana set bu modülle tamamlanır (21–25: public sertifika alma, ECC, ürün bazlı rehber, envanter/izleme, demo ve test ortamları tamamlayıcıdır). Son modül, derinleşme yönlerini işaret eder: HSM ceremony'si Modül 12 disipliniyle, WHfB PKI tarafı Modül 06/13 ile, Vault/step-ca otomasyonu Modül 17/18 ile birleşir. Teşhis pratiği için her zaman Modül 09'a dönülür.

---

## Kaynaklar

- NIST — *First 3 Finalized Post-Quantum Encryption Standards* (13 Ağustos 2024): `https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards`
- NIST CSRC — *Post-Quantum Cryptography* (FIPS 203/204/205): `https://csrc.nist.gov/projects/post-quantum-cryptography`
- NIST CMVP — *Cryptographic Module Validation Program*: `https://csrc.nist.gov/projects/cryptographic-module-validation-program`
- OASIS — *PKCS#11 Cryptographic Token Interface*: `https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=pkcs11`
- SoftHSM2 — *OpenDNSSEC*: `https://www.opendnssec.org/softhsm/`
- HashiCorp — *Vault PKI Secrets Engine*: `https://developer.hashicorp.com/vault/docs/secrets/pki`
- Microsoft Learn — *Windows Hello for Business overview*: `https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/`
- smallstep — *step-ca documentation*: `https://smallstep.com/docs/step-ca/`
- EJBCA (Keyfactor) — proje ve belgeler: `https://www.ejbca.org/`
- Dogtag PKI — proje ve belgeler: `https://www.dogtagpki.org/`
