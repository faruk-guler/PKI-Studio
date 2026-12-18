# Modül 12: CA Yönetişimi — CP/CPS, Roller, Key Ceremony, Anahtar Saklama

## Hedef

Bu modülün sonunda:
- CP/CPS ayrımını RFC 3647 çerçevesinde ve örnek bir CP taslağının doldurulmasını,
- CA rollerinin görevler ayrılığı ilkesiyle tasarımını (AD CS karşılıkları dahil),
- Key ceremony'nin gündem, tanık ve kanıt üçlüsüyle işleyişini ve tutanak üretimini,
- Anahtar saklama hiyerarşisini ve saklama ihlalinin denetimle yakalanıp onarılmasını

öğrenmiş olacaksın.

---

## Kavram

### 1. CP ve CPS: Politika ile Pratiğin Ayrımı

RFC 3647, sertifika politikası belgelerini iki katmana ayırır:

| | CP (Certificate Policy) | CPS (Certification Practice Statement) |
| :--- | :--- | :--- |
| Soru | **Ne** vaat ediliyor? | **Nasıl** yapılıyor? |
| İçerik | Güven seviyesi, kullanım amaçları, sorumluluklar, OID | Operasyonel prosedürler: ceremony, saklama, denetim, iptal akışı |
| Yayın | Dışa yayımlanabilir; güvenen taraflar bunu okur | Genellikle iç belgedir; CP'nin vaatlerini nasıl karşıladığını anlatır |
| Örnek | "Sunucu sertifikaları yalnızca DNS SAN ile verilir" | "SAN kontrolü issuance onay checklist'inin 3. maddesidir; onaylayan: Certificate Manager" |

- Her CP bir **OID** ile tanımlanır (ör. kurumun private enterprise arc'ı altında `1.3.6.1.4.1.<kurum>.1.1`). Sertifikaya `certificatePolicies` uzantısı olarak konabilir; zorunlu değildir.
- RFC 3647'nin iskeleti 9 bölümdür: giriş, yayın/depo sorumlulukları, kimlik doğrulama, sertifika yaşam döngüsü operasyonları, tesis/yönetim/operasyonel kontroller, teknik güvenlik kontrolleri, profil/uzantılar, denetim, diğer hukuki hükümler. Örnek taslak bu iskeleti kullanır (Örnek 2).
- Küçük iç PKI'da CP+CPS tek belgede birleşebilir; önemli olan **yazılı ve onaylı** olmasıdır. Yazılı olmayan politika, denetimde "politika yok" sayılır.

### 2. Roller ve Görevler Ayrılığı

CA, ortamın tamamının güvendiği kimlikleri üretebilir; tek bir aşırı yetkili hesap hem politikayı gevşetip hem sertifika verebilir. Bu yüzden roller ayrılır (Microsoft Learn'in güncel AD CS rol modeli):

| Rol | Yetki | Sınır |
| :--- | :--- | :--- |
| **CA Administrator** | CA servisi, konfigürasyon, yedek/geri yükleme | Üyelik dar tutulur; host yönetimi yüksek ayrıcalıktır |
| **Certificate Manager** | Talep inceleme, issuance, red, iptal | Yalnızca onaylı şablon/kitle kapsamı; CA'yı yönetemez |
| **Enrollment Agent** | Başkası adına talep gönderme (agent sertifikası) | Taklit yeteneğidir; hedef şablon/kitle sınırlanır |
| **Auditor** | Denetim kanıtını okuma | Okuma için CA yönetimi veya issuance yetkisi verilmez |
| **Backup Custodian** | Yedek materyalini koruma/test | Medya ve parola saklaması politikaya göre ayrılır |
| **Key Recovery Agent (KRA)** | Arşivlenmiş şifreleme anahtarını çözme | KRA anahtarı rutin CA yönetiminden ayrı tutulur (Modül 13) |

- **İki kişi kuralı (dual control):** Kritik işlem (ceremony, root açılışı, iptal) tek kişiyle yapılmaz; operatör + tanık/onaylayan bulunur. **Split knowledge:** Anahtar/parola parçalara bölünür, hiçbiri tek başına tam yetki vermez (HSM'lerde M-of-N kart seti olarak uygulanır).
- AD CS'te enterprise CA'nın varsayılan yönetici kümesi geniştir (local Administrators + Enterprise Admins + Domain Admins); sıkılaştırma Modül 08/13 konusudur. Rol bilgisi `certutil -CAInfo role` ile sorgulanır. **Role separation** (bir hesabın birden fazla rolü yasaklanması) kavram olarak vardır; ancak Learn'in *Secure, Delegate, Audit AD CS Administration* rehberi WS2025 için etkinleştirme prosedürü veya desteklenen `RoleSeparationEnabled` registry değeri yayımlamadığını açıkça belirtir — eski belgelerdeki registry ayarları doğrulanmadan uygulanmaz.
- OpenSSL tarafında roller dosya sistemi ve prosedürle temsil edilir: CA anahtarına erişim (operatör), tutanak/denetim (tanık), config değişikliği (CA admin). Örneklerde tek kişi iki rolü sırayla oynar; üretimde bu ayrım gerçek kişilerdir.

### 3. Key Ceremony: Anahtar Üretiminin Töreni

Key ceremony; CA anahtarının **script'lenmiş, prova edilmiş, tanıklı ve kayıtlı** bir prosedürle üretilmesidir. Amaç: anahtarın üretim anından itibaren kimin elinde olduğunun kanıtlanabilir olması.

Tipik gündem:
1. Açılış: roller yoklaması, gündemin onayı, önceki tutanakların kontrolü.
2. Ortam doğrulama: makine temiz mi, ağ izole mi, saat senkron mu, araç sürümleri kayda geçer.
3. Anahtar üretimi: algoritma/uzunluk kararlaştırılır (ör. RSA 4096 veya ECDSA P-384), parola etkileşimli girilir.
4. Sertifika üretimi: root self-signed; uzantılar (Basic Constraints, Key Usage, süre) CP'ye göre kontrol edilir.
5. Yedek: şifreli yedek alınır, parola ayrı kanaldan saklanır.
6. Saklama: anahtar kasaya/offline depoya girer; erişim kaydı açılır.
7. Kapanış: kanıtlar (fingerprint, log, tutanak) imzalanır; sonraki ceremony tarihi belirlenir.

- **Süre kararları:** Root uzun ömürlüdür (örneklerde 10 yıl / 3650 gün; üretimde 10–20 yıl görülebilir) çünkü anahtarı offline'dır ve kök değişimi tüm güven dağıtımını yeniden yapmayı gerektirir. Issuing CA daha kısa (ör. 3–5 yıl), leaf en kısa (Modül 10: public tarafta 47 güne inen trend). CRL süresi ayrı karardır (Modül 04: 30 gün).
- Ceremony'nin çıktısı yalnızca anahtar değildir: **tutanak + fingerprint + sürüm kaydı** kanıt üçlüsüdür. Kanıtsız ceremony, denetimde yapılmamış sayılır.

### 4. Anahtar Saklama ve İhlal Durumu

Saklama hiyerarşisi (güçlüden zayıfa):

| Katman | Koruma | Kullanım |
| :--- | :--- | :--- |
| HSM (FIPS 140-3 CMVP sertifikalı, Level 3+) | Anahtar cihazdan çıkmaz; M-of-N erişim | Kurumsal root/issuing CA |
| Offline + şifreli dosya | Parolalı PKCS#8, `chmod 400`, ağsız makine/kasa | Örnek root CA (Modül 04 kalıbı), küçük iç PKI |
| Online + şifreli dosya | Parolalı anahtar, servis hesabı erişimi | Issuing CA (risk kabulüyle) |
| Düz metin anahtar | Korumasız | **Hiçbir CA anahtarı için kabul edilmez** |

- Yedek kuralları: şifreli (PKCS#12/PFX veya HSM yedeği), parola **ayrı kanaldan**, medya ve parola farklı saklama noktalarında, geri yükleme yılda en az bir kez izole ortamda test edilir. AD CS tarafında `Backup-CARoleService` CA veritabanı + anahtarı `.p12` olarak yedekler (Modül 13).
- **Anahtar ihlali (compromise) şüphesi:** İptal + acil CRL yayını + yeni güven çapası dağıtımı + olay kaydı gerekir; "yeniden üretip devam etmek" yeterli değildir. Kök ihlalinde tüm alt hiyerarşi etkilenir. Tam prosedür Modül 19 (Kriz Yönetimi) konusudur.
- Örneklerde de geçerli kurallar: parola komut satırına yazılmaz, anahtar dışarı taşınmaz, test CA'sı günlük makinenin Trusted Root deposuna eklenmez.

---

## Çözümlü örnekler

Örnekler `/lab/pki/12-yonetisim/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Modül 04'ün CA dosyaları **değiştirilmez**; yalnızca public sertifika okunur.

### Örnek 1: Mevcut Root CA'nın Yönetişim Denetimi

```bash
openssl x509 -in ../04-ca/root-ca/certs/root-ca.crt -noout \
  -subject -dates -ext basicConstraints,keyUsage
```

> **Tahmin et:** Root'un süresi kaç gün? `keyUsage` içinde hangi değerler olmalı?

**Beklenen (Örnek 1):** `subject=C=TR, O=PKI Lab, CN=PKI Lab Root CA`; `notAfter` yaklaşık 10 yıl sonrası (3650 gün); `X509v3 Basic Constraints: critical / CA:TRUE`; `X509v3 Key Usage: critical / Digital Signature, Certificate Sign, CRL Sign` (Modül 04 `[v3_ca]` profilinde `digitalSignature` da bulunur).

Bu çıktı karar tablosuna işlenir (örnek CP kararları):

| Karar | Örnek değeri | Kaynak |
| :--- | :--- | :--- |
| Root algoritma/uzunluk | RSA 4096, SHA-256 imza | Modül 04 Örnek 3 |
| Root geçerlilik | 3650 gün | Modül 04 Örnek 3 |
| Leaf geçerlilik | 365 gün | Modül 04 `default_days` |
| CRL yayın aralığı | 30 gün | Modül 04 `default_crl_days` |
| Root anahtar koruması | AES-256 parolalı PKCS#8, `chmod 400` | Modül 04 Örnek 3 |

### Örnek 2: CP Taslağını Yaz (RFC 3647 İskeleti)

```bash
cat > cp-taslagi.md <<'EOF'
# PKI Lab — Sertifika Politikası (CP) Taslağı
OID: 1.3.6.1.4.1.99999.1.1 (örnek OID; üretimde kurumun IANA enterprise arc'ı kullanılır)

## 1. Giriş
Kapsam: lab.local iç servis sertifikaları. Güvenen taraflar: lab VM'leri.

## 2. Yayın ve depo sorumlulukları
CRL/AIA: SUBCA01 IIS noktası (Modül 06). Yayın aralığı: 30 gün.

## 3. Kimlik doğrulama
Talep sahibi: lab envanterindeki makine/hesap. SAN zorunlu; yalnız CN ile issuance yok.

## 4. Sertifika yaşam döngüsü
Issuance onayı: Certificate Manager. İptal gerekçeleri: keyCompromise, cessationOfOperation.
Yenileme: süreden 30 gün önce (Modül 18 envanteri).

## 5. Tesis / yönetim / operasyonel kontroller
Roller: CA Admin, Cert Manager, Auditor (ayrı kişiler). Ceremony: yılda bir prova.
Log: issuance/iptal kayıtları saklanır; denetçi salt okur.

## 6. Teknik güvenlik kontrolleri
Anahtar: RSA 4096 + SHA-256 (lab). Root offline, parolalı, chmod 400.
Yedek: şifreli PFX; parola ayrı kanalda; yılda bir geri yükleme testi.

## 7. Sertifika profilleri
basicConstraints CA:FALSE (leaf), keyUsage digitalSignature+keyEncipherment,
extendedKeyUsage serverAuth; SAN: DNS.

## 8. Denetim
Yıllık iç denetim: rol ayrımı testi, saklama denetimi (Örnek 4), ceremony tutanak kontrolü.

## 9. Diğer hukuki hükümler
Lab belgesidir; üretim CPS'i kurum onayı gerektirir.
EOF
```

**Beklenen (Örnek 2):** `cp-taslagi.md` oluşur. Üretimde bu taslak CPS ile eşleştirilir: her "ne" maddesinin "nasıl" karşılığı prosedürde yazılır. OID'deki `99999` bilinçli olarak örnek bir enterprise numarasıdır; gerçek kurum OID'i IANA'dan alınır.

### Örnek 3: Key Ceremony Provası (Demo Root)

Modül 04'ün root anahtarı **yeniden üretilmez** (zinciri bozulur); ceremony, ayrı bir demo kök üzerinde prova edilir. Tek kişi iki rolü sırayla oynar: **Operatör** (komutları çalıştırır) ve **Tanık** (checklist'i işaretler, kanıtı doğrular).

**1) Gündem/checklist'i aç ve ortamı doğrula:**
```bash
openssl version > ceremony-kanit.txt
date -u >> ceremony-kanit.txt
```
Checklist (tutanağa işlenir): roller belirlendi mi, ağ izole mi, saat doğru mu, araç sürümü kayda geçti mi, parola politikası hatırlatıldı mı.

**2) Operatör: anahtarı üret** (parola etkileşimli sorulur; komut satırına yazılmaz):
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -aes-256-cbc \
  -out ceremony-root.key
chmod 400 ceremony-root.key
```

**3) Operatör: demo root sertifikasını üret:**
```bash
openssl req -new -x509 -key ceremony-root.key -days 3650 -sha256 \
  -subj "/C=TR/O=PKI Lab/CN=PKI Lab Ceremony Demo Root" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:1" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -out ceremony-root.crt
```

**4) Tanık: kanıt üçlüsünü kaydet ve doğrula:**
```bash
openssl x509 -in ceremony-root.crt -noout -fingerprint -sha256 >> ceremony-kanit.txt
openssl x509 -in ceremony-root.crt -noout -subject -dates -ext basicConstraints,keyUsage
```

**Beklenen (Örnek 3):** `ceremony-kanit.txt` içinde OpenSSL sürümü, UTC tarih ve `sha256 Fingerprint=...` satırı; sertifika `CA:TRUE, pathlen:1` ve `Certificate Sign, CRL Sign` gösterir; süre 3650 gündür.

**5) Operatör: şifreli yedek al** (export parolası etkileşimli girilir; anahtar parolasından farklı olmalıdır):
```bash
openssl pkcs12 -export -inkey ceremony-root.key -in ceremony-root.crt \
  -out ceremony-root-backup.pfx
openssl pkcs12 -in ceremony-root-backup.pfx -noout -info
```

**Beklenen (Örnek 3, yedek):** İkinci komut import parolasını sorar ve `MAC: sha256, Iteration 2048` benzeri bilgiyle şifreli yapıyı gösterir (örnek iterasyon/MAC algoritması OpenSSL sürümüne göre değişir). Yedek dosyası dışarı taşınmaz; parola ayrı kanalda saklanır kuralı tutanağa yazılır.

**6) Tanık: tutanağı kapatır.** `ceremony-tutanak.md` dosyasına gündem maddeleri, rol oynayan kişiler, kanıt fingerprint'i ve "sonraki prova" tarihi yazılır. Kanıtsız ceremony tamamlanmış sayılmaz.

### Örnek 4: Vaka (boz-onar) — Anahtar Saklama İhlali

**1) Bozuk durum — anahtar izinleri gevşetilir:**
```bash
chmod 644 ceremony-root.key
```

**2) Denetim rutini (Tanık rolü):**
```bash
stat -c "%a %n" ceremony-root.key
head -n 1 ceremony-root.key
```

> **Tahmin et:** Denetim hangi iki bulguyu raporlar? İkinci komut neyi kanıtlar?

**Beklenen (Örnek 4, bozuk durum sonrası):** `644 ceremony-root.key` — ihlal: CA anahtarı yalnızca sahibi tarafından okunabilir olmalıdır (`400`). `head` çıktısı `-----BEGIN ENCRYPTED PRIVATE KEY-----` ise parola koruması yerindedir; `-----BEGIN PRIVATE KEY-----` görülseydi bu **ikinci ve daha ağır ihlal** olurdu (düz metin CA anahtarı).

**3) Onar — izinler düzeltilir ve yeniden denetlenir:**
```bash
chmod 400 ceremony-root.key
stat -c "%a %n" ceremony-root.key
```

**Beklenen (Örnek 4, onarım):** `400 ceremony-root.key`. Bulgu ve onarım tutanağa işlenir; denetim izi olmadan kapatma yapılmaz.

**4) Senaryo:** Demo root anahtarının dışarı sızdığı bildirildi. İzlenecek sıra Kavram §4'tedir: iptal + acil CRL yayını + yeni güven çapası dağıtımı + olay kaydı; tam prosedür Modül 19'dadır.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** Root CA `CA:TRUE` + `Digital Signature, Certificate Sign, CRL Sign`, 3650 gün; karar tablosu dolu.
2. **Örnek 2:** `cp-taslagi.md` — RFC 3647'nin 9 bölümü, örnek kararlarla doldurulmuş.
3. **Örnek 3:** `ceremony-kanit.txt` (sürüm + UTC tarih + SHA-256 fingerprint), `ceremony-root-backup.pfx` (şifreli), `ceremony-tutanak.md`.
4. **Örnek 4:** `644` bulgusu → `400` onarımı; `ENCRYPTED PRIVATE KEY` başlık doğrulaması.

---

## Sık hatalar

- **CP/CPS'i tek belge sanıp yayınlamamak:** İç PKI'da birleşik belge olabilir ama onaysız/yazısız politika denetimde yok sayılır; OID ve sürüm tarihi konmalıdır.
- **Tek hesapta rol birleştirmek:** CA admin + auditor aynı kişiyse denetim bağımsızlığı kaybolur; AD CS varsayılan geniş yönetici kümesi (Domain/Enterprise Admins) sıkılaştırılmadan bırakılmaz.
- **Ceremony'yi "anahtar üretme komutu" sanmak:** Gündem, tanık ve tutanak yoksa işlem ceremony değildir; fingerprint kanadı olmadan anahtarın üretim anı kanıtlanamaz.
- **Modül 04'ün root anahtarını yeniden üretmek:** Mevcut zincir geçersizleşir; ceremony provası ayrı demo kökle yapılır, gerçek root yalnızca planlı ceremony'de yenilenir.
- **Yedek parolasını anahtarla aynı yerde saklamak:** Şifreli yedek + aynı kasada parola = şifresiz yedek. Parola ayrı kanalda/ayrı saklama noktasında olmalıdır.
- **OpenSSL 3.x PFX'inin eski Windows'ta reddedilmesi:** Modern AES-256-CBC/PBES2 varsayılanı güncellenmemiş eski sistemlerce açılmayabilir; `-legacy` notu Modül 02'dedir.

Yönetişim katmanı bu modülle tamamlanır: politika, roller, ceremony ve saklama yazılı ve kanıtlı hale gelir. Modül 13'te (AD CS Yaşam Döngüsü) bu ilkelerin Windows tarafındaki operasyonel karşılığı ele alınır: yedek/geri yükleme, CA yenileme, migration ve anahtar arşivleme.

---

## Kaynaklar

- IETF RFC 3647 — *Internet X.509 PKI Certificate Policy and Certification Practices Framework*: `https://datatracker.ietf.org/doc/html/rfc3647`
- IETF RFC 5280 — *Internet X.509 PKI Certificate and CRL Profile*: `https://datatracker.ietf.org/doc/html/rfc5280`
- Microsoft Learn — *Secure, Delegate, Audit AD CS Administration* (rol tablosu, `certutil -CAInfo role`, role separation sınırı; Windows Server 2025, güncelleme 2026-10-02): `https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/secure-delegate-audit-certification-authority`
- Microsoft Learn — *Backup-CARoleService*: `https://learn.microsoft.com/en-us/powershell/module/adcsadministration/backup-caroleservice`
- NIST CMVP — *Cryptographic Module Validation Program (FIPS 140-3)*: `https://csrc.nist.gov/projects/cryptographic-module-validation-program`
- OpenSSL Man Sayfaları (`man 1 openssl-genpkey`, `man 1 openssl-pkcs12`): `https://docs.openssl.org/3.0/man1/`
