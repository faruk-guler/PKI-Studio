# Modül 10: Public PKI Ekosistemi

## Giriş

Tarayıcıların ve işletim sistemlerinin güvendiği **public sertifika dünyasının** nasıl işlediğini anlatır: kim güvenilir, kim sertifika basabilir, süreler neden kısalıyor ve özel CA ile farkı nedir.

**Ne zaman bu modüle gelirsin:**
- İnternete açık bir hizmet için sertifika alacaksan,
- Public ve özel CA arasında karar veriyorsan,
- Sertifika süresi neden kısaldı (200, 100, 47 gün) öğrenmek istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Root program** | Microsoft, Apple, Mozilla, Google'ın hangi CA köklerine güvendiğini belirleyen listeleri |
| **CA/Browser Forum, BR** | Public CA'ların uyması gereken kurallar topluluğu ve Baseline Requirements |
| **DV / OV / EV** | Doğrulama düzeyleri: yalnız alan adı / kurum / genişletilmiş kurum doğrulaması |
| **CT / SCT** | Certificate Transparency: basılan her sertifikanın herkese açık kaydı; SCT bunun sertifikadaki kanıtı |
| **CAA** | DNS'te hangi CA'nın o alan adı için sertifika basabileceğini belirten kayıt |
| **SC-081v3** | Public sertifika sürelerini kademeli kısaltan CA/B Forum kararı |

**Önkoşul:** Modül 01 ve 03.

---

## Hedef

Bu modülün sonunda:
- Public PKI'nin güven modelini (root programları, CA/Browser Forum Baseline Requirements, denetim) özel CA ile karşılaştırmasını,
- DV / OV / EV doğrulama düzeylerinin pratik farklarını ve tarayıcıdaki güncel görünümlerini,
- Certificate Transparency'nin ne işe yaradığını, SCT'nin sertifikada nasıl durduğunu ve `crt.sh` ile sorgulanmasını,
- CAA kaydının biçimini, issuance'ı nasıl etkilediğini ve Windows DNS'teki kısıtını,
- Kısalan public sertifika sürelerinin (SC-081v3) operasyonel etkisini ve public vs özel CA karar ağacını

öğrenmiş olacaksın.

---

## Kavram

### 1. Public PKI'nin Güven Modeli: Kim, Kime, Neden Güveniyor?

Modül 04 ve 06 örneklerinde CA'yı **sen** kurarsın: kök sertifikasını istemcilere sen dağıtırsın, kuralları sen koyarsın. Public PKI'de ise güven zincirinin tepesinde, işletim sistemi ve tarayıcıların **root programları** vardır:

- **Root programları:** Microsoft, Apple, Mozilla ve Google (Chrome Root Store), kendi güven depolarına hangi kök CA'ların gireceğini belirler. Bir CA'nın kökü bu depolarda yoksa, sertifikası ne kadar doğru olursa olsun istemciler güvenmez (Modül 09, C sınıfı).
- **CA/Browser Forum:** Public CA'ların uymak zorunda olduğu **Baseline Requirements (BR)** kurallarını yayımlar: doğrulama yöntemleri, süreler, iptal, iç ad yasağı. Root programları BR uyumunu şart koşar.
- **Denetim:** Public CA'lar düzenli olarak bağımsız denetimden geçer (WebTrust / ETSI standartları). Denetimden geçemeyen CA'nın kökü root programından çıkarılır — bu, o CA'nın bastığı **tüm** sertifikaların güvenini kaybetmesi demektir.

> **Sysadmin özeti:** Public CA kullanmak, güven kararlarının bir kısmını başkasına devretmektir: kök dağıtımı tarayıcı/OS güncellemeleriyle otomatik yapılır, karşılığında CA'nın kurallarına ve denetimine bağımlı olursun. Özel CA'da her şeyi sen kontrol edersin ama kök dağıtımı (GPO, `update-ca-trust`) senin sorumluluğundadır.

### 2. DV / OV / EV: Doğrulama Düzeyleri

Üç düzey de **aynı şifrelemeyi** sağlar; fark, CA'nın sertifika sahibinin kimliğini ne kadar doğruladığıdır:

| Düzey | CA neyi doğrular? | Süreç | Kimlik güvencesi | Tipik kullanım |
| :--- | :--- | :--- | :--- | :--- |
| **DV (Domain Validation)** | Yalnızca domain kontrolü (DNS/HTTP/ACME challenge) | Dakikalar, tam otomatik | "Bu domaini kontrol eden biri" — kurum kimliği YOK | Web siteleri, ACME otomasyonu |
| **OV (Organization Validation)** | Domain + kurumun tüzel varlığı (sicil, telefon doğrulaması) | Günler, manuel | Kurum adı sertifikada doğrulanmış | Kurumsal web, partner portalı |
| **EV (Extended Validation)** | Domain + kurum + hukuki/operasyonel varlık, sıkı EV Guidelines | Günler-haftalar, en sıkı | En yüksek kimlik güvencesi | Finans, yüksek riskli işlemler |

> **Tarih notu (doğrulandı):** Chrome 77 (Eylül 2019) ve Firefox 70 (Ekim 2019), adres çubuğundaki **EV göstergesini (yeşil bar / kurum adı) kaldırdı**. EV sertifikalar hâlâ satılır ve daha sıkı doğrulanır; ancak tarayıcıda DV'den görsel olarak ayırt edilmez. "EV alırsam yeşil bar çıkar" beklentisi 2019'dan beri geçersizdir.

### 3. Certificate Transparency (CT): Yanlış Basımı Herkese Açık Kayıt

CT (RFC 6962), public CA'ların bastığı sertifikaları **herkese açık, append-only log'lara** kaydetmesidir:

- CA, sertifikayı log'a gönderir; log bir **SCT (Signed Certificate Timestamp)** imzalı makbuz döner.
- SCT, sertifikaya gömülür veya TLS ile taşınır (stapled OCSP yolu yalnız Chrome 148 öncesi sürümlerde kabul edilir). Chrome, public güvenilen sertifikalarda CT uyumu ister; güncel gereksinimler (sertifika ömrüne göre 2/3 SCT, en az iki farklı log operatörü, log durumları) Chrome CT Policy belgesinde yayımlanır (doğrulandı).
- **Operasyonel değer:** Domain sahibi, `crt.sh` gibi arayüzlerden kendi domainine basılmış **tüm** sertifikaları görür. Haberin olmayan bir sertifika = yanlış basım (misissuance) veya ele geçirilmiş bir CA hesabı sinyali. Modül 18'deki envanter/izleme pratiğinin public tarafı budur.

### 4. CAA (RFC 8659): DNS'te "Bu Domaine Kim Sertifika Basabilir?"

CAA (Certification Authority Authorization), domain sahibinin DNS'te hangi CA'ların yetkili olduğunu ilan etmesidir. Public CA'lar BR gereği issuance öncesi CAA kontrolü **yapmak zorundadır**:

```text
example.com.  IN  CAA  0 issue "letsencrypt.org"
example.com.  IN  CAA  0 issuewild ";"
example.com.  IN  CAA  0 iodef "mailto:security@example.com"
```

- `issue`: Bu CA, bu domain için sertifika basabilir. Birden fazla CA için satır tekrarlanır.
- `issuewild ";"`: Wildcard sertifikayı **tüm CA'lara yasaklar** (`;` = boş liste).
- `iodef`: Kural ihlali girişimlerinin bildirileceği adres.
- CAA kaydı yoksa CA'lar genel olarak issuance yapabilir; kayıt varsa **yalnızca listedeki CA'lar** basabilir. Yanlış/eksik CAA, "doğru parolayı girdim ama sertifika çıkmıyor" sınıfı issuance hatalarının sessiz nedenidir.

> **Windows DNS kısıtı (doğrulanmalı):** Windows Server DNS (2016+ dahil), GUI ve `Add-DnsServerResourceRecord` ile **yerleşik CAA desteği sunmaz**. CAA eklemek için RFC 3597 "unknown record type" (tip 257) yöntemi gerekir (`DOĞRULANMALI` — sözdizimi sürüme göre teyit edilmelidir). Pratikte CAA çoğunlukla public DNS sağlayıcısının panelinden yönetilir; iç DNS'te CAA gerekmez çünkü iç adlara public sertifika basılamaz.

### 5. Süreler Kısalıyor: SC-081v3 Takvimi

CA/Browser Forum'un **SC-081v3** oylaması (Nisan 2025), public TLS sertifikalarının azami ömrünü kademeli kısaltır (doğrulandı — cabforum.org):

| Tarih | Azami sertifika ömrü |
| :--- | :--- |
| Önceki dönem | 398 gün |
| **15 Mart 2026** | **200 gün** |
| 15 Mart 2027 | 100 gün |
| 15 Mart 2029 | 47 gün |

Let's Encrypt tarafı (doğrulandı — letsencrypt.org): varsayılan ömür **90 gün**; isteğe bağlı **6 günlük (160 saat)** kısa ömürlü sertifikalar ve IP adresi sertifikaları Ocak 2026'da genel kullanıma açıldı; varsayılan ömrün **2028'e kadar 45 güne** indirilmesi planlanıyor.

> **Sysadmin özeti:** "Yılda bir sertifika yenileme" devri kapanıyor. 47 günlük dünyada manuel yenileme sürdürülemez; **otomasyon (ACME, envanter, uyarı) zorunluluk** haline gelir. Bu modülün kavramları Modül 18'in (Otomasyon) gerekçesidir. Özel CA'da süreleri sen belirlersin (Modül 12, süre politikaları) — ama kısa ömür + otomasyon önerisi orada da geçerlidir.

### 6. Public CA mı, Özel CA mı? Karar Ağacı

```text
Sertifika ihtiyaci
  |
  +-- Ad, public DNS'te cozulen GERCEK bir domain mi?
  |     Hayir (.lab.local, .internal, RFC 1918 IP, kisa ad)
  |       -> PUBLIC CA YASAK (BR: 1 Kasim 2015'ten beri yeni issuance yok;
  |          1 Ekim 2016'da mevcutlar iptal/blok — dogrulandi)
  |       -> OZEL CA (Modul 04 / 06)
  |     Evet
  |       +-- Istemciler kurum disinda, kontrolsuz mu? (musteri tarayicisi)
  |       |     Evet -> PUBLIC CA (DV + ACME otomasyonu)
  |       +-- mTLS / istemci sertifikasi / cihaz / code signing / S/MIME mi?
  |       |     -> OZEL CA (public CA'lar bu profilleri sunmaz veya kisitlar;
  |       |        ClientAuth EKU degisikligi: Modul 11)
  |       +-- Ic servisler, kurum ici istemciler mi?
  |             -> OZEL CA + kok dagitimi (GPO / update-ca-trust)
  |             -> veya public domain + DNS-01 challenge ile PUBLIC CA
  |                (ic sunucu adini public sertifikaya YAZMADAN,
  |                 public adi SAN'a koyup ic DNS'te cozerek)
```

> **İç ad yasağı (doğrulandı — cabforum.org Internal Names Guidance):** 1 Kasım 2015'ten sonra public CA'lar iç ad veya reserved IP içeren sertifika basamaz; 1 Ekim 2016 itibarıyla mevcut bu tür sertifikaların iptali/blokajı öngörülmüştür. `app01.lab.local` SAN'lı bir sertifikayı public CA'dan alma girişimi bu yüzden **başarısız olur** — bu bir hata değil, kuraldır.

---

## Çözümlü örnekler

Örnekler `/lab/pki/10-public/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. İnternet gerektiren sorgular (CAA, public sertifika inceleme) temsilî olarak gösterilir.

### Örnek 1: Sorgu Aracını Kontrol Et (`dig`)

```bash
command -v dig || sudo apt-get install -y dnsutils
```

**Beklenen (Örnek 1):** `dig` yolunu basar (ör. `/usr/bin/dig`).

### Örnek 2: CAA Kaydını Sorgula (internet gerektirir)

> **Tahmin et:** `google.com` için CAA sorgusu ne döndürür? Hiç kayıt yok mu, yoksa belirli bir CA mı? Önce yaz, sonra beklenen çıktıyla karşılaştır.

```bash
dig +short CAA google.com
dig +short CAA letsencrypt.org
```

**Beklenen (Örnek 2):** `google.com` için `0 issue "pki.goog"` biçiminde bir kayıt görünür (örnek kayıt değeri zamanla değişebilir; önemli olan biçim: `flag tag "değer"`). Kayıt dönmüyorsa domain CAA ilan etmiyor demektir; bu da geçerli bir durumdur.

Kendi zone'una CAA eklemen gerekirse (public DNS sağlayıcısı veya bind) sözdizimi Kavram §4'teki gibidir. Windows DNS'e GUI'den CAA eklemeye çalışma — yerleşik destek yoktur (Kavram §4 notu).

**Geri alma:** Bu adım salt sorgudur, değişiklik yapmaz.

### Örnek 3: Public Sertifika Anatomisi — SCT ve Kısa Ömür (internet gerektirir)

Gerçek bir public sertifikayı çek ve alanlarını incele:

```bash
openssl s_client -connect letsencrypt.org:443 -servername letsencrypt.org </dev/null 2>/dev/null | \
  openssl x509 -out public-leaf.crt
openssl x509 -in public-leaf.crt -noout -subject -issuer -dates
openssl x509 -in public-leaf.crt -noout -text | grep -A 8 "CT Precertificate SCTs"
```

> **Tahmin et:** `Not Before` / `Not After` arası kaç gün olacak? SC-081v3 takvimine göre üst sınır ne?

**Beklenen (Örnek 3):**
- `issuer` bir public CA'dır (Let's Encrypt ara CA'sı, ör. `R10`/`E5` gibi — örnek ara CA adları zamanla değişir).
- Tarih aralığı **200 günden uzun değildir** (15 Mart 2026 sonrası BR üst sınırı); Let's Encrypt varsayılanı 90 gündür.
- `CT Precertificate SCTs` uzantısında en az bir SCT bloğu görünür: `Log ID`, `Timestamp`, `Signature` alanları. Bu, sertifikanın CT log'una kayıtlı olduğunun kanıtıdır.

Aynı domainin CT geçmişini tarayıcıdan `https://crt.sh/?q=letsencrypt.org` adresinde incele: basılmış tüm sertifikaları, log girişlerini ve SCT'leri görürsün. Kendi domainin için beklenmedik bir giriş, yanlış basım sinyalidir.

**Geri alma:** `public-leaf.crt` yalnızca inceleme kopyasıdır; silmek yeterlidir.

### Örnek 4: İç Ad Yasağını Özel CA Sertifikasında Gör

Modül 04 örneğindeki sertifikanın SAN'ına bak:

```bash
openssl x509 -in ../04-ca/inter-ca/certs/app01.crt -noout -ext subjectAltName
```

**Beklenen (Örnek 4):** `DNS:app01.lab.local` (ve Modül 03'teki ek adlar). Bu sertifika **özel CA** ürünüdür ve doğrudur; aynı SAN listesi bir public CA'ya gönderilseydi BR iç ad yasağı nedeniyle reddedilirdi. Sertifika, karar ağacının (Kavram §6) "özel CA" dalındadır.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 2:** `dig +short CAA` çıktısı `flag tag "değer"` biçimindedir (ör. `0 issue "pki.goog"`); boş çıktı = CAA ilanı yok.
2. **Örnek 3:** Public leaf sertifikada `CT Precertificate SCTs` uzantısı ve SCT blokları görünür; `Not After - Not Before` ≤ 200 gün (Let's Encrypt'te ~90 gün).
3. **Örnek 4:** Örnek sertifikanın SAN'ı `.lab.local` içerir — public CA'ya gönderilemez, özel CA ürünüdür.

---

## Sık hatalar

- **EV = yeşil bar beklentisi:** 2019'dan beri tarayıcılar EV göstergesi sunmuyor; EV satışı hâlâ "yeşil bar" vaadiyle yapılıyorsa bu güncel değildir.
- **İç ada public sertifika almaya çalışmak:** `.local`, `.lab`, RFC 1918 IP veya kısa ad SAN'lı istekler BR gereği reddedilir. Çözüm özel CA'dır; public CA isteniyorsa gerçek public domain + DNS-01 challenge kullanılır.
- **CAA'yı atlamak:** Issuance hatasında CSR/SAN/parola kontrol edilip DNS'teki CAA kaydı unutulur. İlk sorgu `dig CAA` olmalıdır.
- **Windows DNS'te CAA'yı GUI'den aramak:** Yerleşik destek yoktur; RFC 3597 unknown-type yöntemi veya public DNS paneli kullanılır.
- **Kısalan süreleri manuel süreçle karşılamak:** 200→100→47 gün takvimi, envanter + ACME + uyarı otomasyonunu zorunlu kılar (Modül 18).
- **CT'yi iptal mekanizması sanmak:** CT bir kayıt/şeffaflık sistemidir; sertifikayı iptal etmez. İptal CRL/OCSP'nin işidir (Modül 04/11).

Public PKI'nin kuralları ve kısalan süreler bu modülde ele alınır. Modül 11'de (TLS 1.2/1.3, mTLS ve OCSP) bu sertifikaların TLS el sıkışmasında fiilen nasıl kullanıldığı, mTLS'te istemci sertifikasının nasıl doğrulandığı ve OCSP/stapling ile iptal kontrolünün canlı bağlantıda nasıl yapıldığı incelenir.

---

## Kaynaklar

- CA/Browser Forum — *Ballot SC081v3: Reducing Validity and Data Reuse Periods*: `https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/`
- CA/Browser Forum — *Baseline Requirements (güncel)*: `https://cabforum.org/working-groups/server/baseline-requirements/requirements/`
- CA/Browser Forum — *Guidance on Internal Names*: `https://cabforum.org/working-groups/server/internal-names/`
- Let's Encrypt — *FAQ (90 gün)* ve *Certificate Lifetime Rationale and Plans*: `https://letsencrypt.org/docs/faq/`, `https://letsencrypt.org/docs/cert-lifetimes/`
- Let's Encrypt — *6-day and IP Address Certificates are Generally Available (Ocak 2026)*: `https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability`
- Let's Encrypt — *Decreasing Certificate Lifetimes to 45 Days (Aralık 2025)*: `https://letsencrypt.org/2025/12/02/from-90-to-45.html`
- IETF RFC 6962 — *Certificate Transparency*: `https://datatracker.ietf.org/doc/html/rfc6962`
- IETF RFC 8659 — *DNS Certification Authority Authorization (CAA) Resource Record*: `https://datatracker.ietf.org/doc/html/rfc8659`
- Chrome CT Policy: `https://github.com/GoogleChrome/CertificateTransparency/blob/master/ct_policy.md`
- CT log arama: `https://crt.sh/`
