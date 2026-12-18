# Modül 19: Kriz Yönetimi — Anahtar İhlali, Acil İptal, Kök Rotasyonu, Olay Müdahalesi

## Giriş

Bir **anahtar sızması veya CA ihlali** yaşandığında ne yapılacağını anlatır: iptal, yeni sertifika, kök rotasyonu ve olay tutanağı. Kriz anında okunacak bir runbook'tur.

**Ne zaman bu modüle gelirsin:**
- Bir private key sızdıysa veya sızdığından şüpheleniyorsan,
- Kriz öncesinde prosedür ve prova hazırlıyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Blast radius** | İhlalin etkilediği sertifika ve sistem kapsamı |
| **Acil iptal** | Sertifikayı hemen iptal edip CRL'i yeniden üretme ve yayımlama |
| **Reissue** | Eski anahtar yerine **yeni anahtarla** yeniden sertifika basma |
| **Kök rotasyonu / overlap** | Yeni kökü dağıtırken eskisinin bir süre daha güvenilmesi |
| **Runbook** | Olay anında adım adım izlenen yazılı prosedür |

**Önkoşul:** Modül 04, 12 ve 15.

---

## Hedef

Bu modülün sonunda:
- İhlal sınıfının (leaf/intermediate/root) belirlenmesini ve etki alanını,
- Acil iptal + kısa ömürlü CRL üretimi + yayın + doğrulama zincirini,
- İptal edilmiş anahtarı **asla yeniden kullanmadan** yeni anahtarla reissue akışını,
- Kök rotasyonu overlap drill'inin dosya tabanlı provasını,
- Olay tutanağının kanıt üçlüsüyle (Modül 12) kapatılmasını

öğrenmiş olacaksın.

---

## Kavram

### 1. İhlal Sınıfları ve Etki Alanı (Blast Radius)

| Sınıf | İptal edilecek | Etki alanı | Aciliyet |
| :--- | :--- | :--- | :--- |
| **Leaf anahtarı** | Yalnız o sertifika (`keyCompromise`) | Tek servis | Saatler |
| **Intermediate anahtarı** | Intermediate (`cACompromise`) + altındaki tüm leaf'ler yeniden | O CA'nın tüm issued sertifikaları | Dakikalar–saatler |
| **Root anahtarı** | Kök güven çapası + tüm zincir | **Tüm kuruluş** | Dakikalar; kriz masası |

- Intermediate ihlalinde leaf'leri tek tek iptal etmek yetersizdir: saldırgan intermediate anahtarıyla **yeni leaf üretebilir**. Kök, intermediate'ı iptal eder; tüm leaf'ler zincir doğrulamasından düşer.
- Root ihlalinde iptal listesi işe yaramaz — güven çapasının kendisi güvenilmezdir. Tek çözüm: yeni kök + tüm istemcilerden eski kökün kaldırılması (Modül 12).
- CRL reason kodları (RFC 5280 §5.3.1): `keyCompromise`, `cACompromise`, `affiliationChanged`, `superseded`, `cessationOfOperation`. Yanlış kod, olay analizini ve otomasyonu bozar.

### 2. Acil İptal ve Yayın Zinciri

```
tespit → kanıt dondur (log, anahtar hash'i) → revoke (doğru reason)
       → CRL üret (kısa nextUpdate: -crldays 1) → CDP'ye yayın
       → istemcide doğrula (-crl_check / certutil -verify)
       → yeni anahtar + reissue → deploy → post-mortem
```

- **Revoke ≠ koruma.** CRL üretilip dağıtım noktasına konmadan istemci iptali göremez (`-gencrl` + dağıtım noktasına kopya + yeniden doğrulama dörtlemesi bölünmez). OCSP responder da güncel veritabanından beslenir.
- Acil durumda CRL ömrü kısaltılır (`-crldays 1`); normal döngüde `default_crl_days` (Modül 04: 30) geçerlidir.
- Windows karşılığı: `certutil -Revoke <seri> <reason>` + `certutil -CRL` + CertEnroll/certdata kopyası (Modül 06/13); AD CS'te delta CRL yayın aralığı politika ile kısaltılır. İhlal edilen bir CA/kök Windows istemcilerinde GPO ile **Güvenilmeyen Sertifikalar (Untrusted Certificates / Disallowed)** deposuna dağıtılarak engellenir (Computer Configuration → Windows Settings → Security Settings → Public Key Policies); istemcide CRL önbelleği `certutil -urlcache * delete` ile temizlenir.

### 3. Kök Rotasyonu: Overlap Zorunluluğu

Sıra: **yeni kökü üret (ceremony) → yeni kökü tüm istemcilere dağıt → yeni zinciri kur/issue et → istemcileri doğrula → eski kökü kaldır.** Eski kök, yeni kök her yerde güvenilmeden silinirse eski zincirli her sertifika bir anda düşer. Cross-signing (eski kökün yeni kökü imzalaması) geçiş köprüsüdür ama her istemci bunu desteklemez; örneklerde overlap bundle yöntemi kullanılır.

### 4. Olay Müdahalesi Runbook'u

1. **Tespit/sınıflandırma:** hangi anahtar, hangi sınıf (§1 tablosu), etki alanı listesi.
2. **Kanıtları dondur:** loglar, anahtar dosyası hash'i, tespit zamanı — değiştirmeden sakla.
3. **Kontrol altına al:** revoke + acil CRL + yayın; gerekirse servisi geçici kapat.
4. **Kurtar:** yeni anahtar (asla eskisi), reissue, deploy, doğrula.
5. **Kapat:** tutanak + fingerprint + sürüm kaydı (Modül 12 kanıt üçlüsü); post-mortem: kök neden, tekrarını önleyecek kontrol.

---

## Çözümlü örnekler

Örnekler `/lab/pki/19-kriz/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Modül 04 CA'sı (`/lab/pki/04-ca/`) girdi kabul edilir; root anahtarı şifreli olduğu için komutlar passphrase sorar. Gerçek çalıştırmada iptal örnekleri Modül 04 dosyalarını **değiştirir**: `app01.crt` iptal edilir ve Örnek 3'te Modül 04 Örnek 8 kalıbıyla yeniden üretilir. Drill'ler üretim CA'sında yapılmaz; root rotasyonu provası ayrı demo kökle yapılır (Modül 12 ceremony kalıbı). Sistem güven deposuna dokunulmaz; rotasyon provası dosya tabanlı bundle ile anlatılır. İptal/reissue komutlarının göreli yolları `/lab/pki/04-ca/`, Örnek 6'nın göreli yolları `19-kriz/yeni-root/` dizini esaslıdır.

### Örnek 1: Senaryo — Leaf Anahtarı İhlali

```bash
mkdir -p compromised tutanak
cp /lab/pki/04-ca/inter-ca/certs/app01.crt compromised/
openssl pkey -in /lab/pki/03-csr/app01.key -pubout | openssl dgst -sha256 > tutanak/anahtar-ozeti.txt
date -u > tutanak/tespit-zamani.txt
```

Olay kaydı başlatılır:
```bash
cat > tutanak/olay.md <<'EOF'
# Olay: app01 leaf anahtar ihlali (örnek simülasyonu)
- Sınıf: leaf / keyCompromise
- Etki: app01.lab.local TLS servisi
- Kanıt: anahtar-ozeti.txt, tespit-zamani.txt
- Plan: revoke -> acil CRL -> yayın -> yeni anahtar -> reissue -> doğrula
EOF
```

**Beklenen (Örnek 1):** `compromised/app01.crt` kopyası, SHA-256 özet dosyası ve olay tutanağı oluşur. Kanıt dondurulmadan iptale geçilmez.

### Örnek 2: Acil İptal + Kısa Ömürlü CRL + Yayın

```bash
openssl ca -config inter-ca/openssl-inter.cnf \
  -revoke inter-ca/certs/app01.crt -crl_reason keyCompromise
openssl ca -config inter-ca/openssl-inter.cnf -gencrl -crldays 1 \
  -out inter-ca/crl/inter-ca.crl
openssl crl -in inter-ca/crl/inter-ca.crl -noout -text | grep -A 2 "Revoked Certificates"
cp inter-ca/crl/inter-ca.crl /lab/pki/15-linux-servis/www/crl/
```

> **Tahmin et:** `-crldays 1` yerine varsayılan 30 kullanılsaydı acil durumda ne riskli olurdu?

**Beklenen (Örnek 2):** `Revoking Certificate <seri>`; CRL'de seri + `Key Compromise` reason; `nextUpdate` +1 gün; CRL, Modül 15'in HTTP dağıtım noktasına kopyalanır.

Doğrulama:
```bash
openssl verify -crl_check -CAfile root-ca/certs/root-ca.crt \
  -untrusted inter-ca/certs/inter-ca.crt -CRLfile inter-ca/crl/inter-ca.crl \
  inter-ca/certs/app01.crt
```
**Beklenen:** `error 23 at 0 depth lookup: certificate revoked`.

### Örnek 3: Yeni Anahtarla Reissue (eski anahtar asla)

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ../03-csr/app01.key
chmod 600 ../03-csr/app01.key
openssl req -new -key ../03-csr/app01.key -out ../03-csr/app01.csr -config ../03-csr/app01.cnf
openssl ca -config inter-ca/openssl-inter.cnf -extensions server_cert \
  -days 365 -notext -md sha256 -in ../03-csr/app01.csr -out inter-ca/certs/app01.crt
cat inter-ca/certs/app01.crt inter-ca/certs/inter-ca.crt > inter-ca/certs/app01-fullchain.crt
openssl verify -crl_check -CAfile root-ca/certs/root-ca.crt \
  -untrusted inter-ca/certs/inter-ca.crt -CRLfile inter-ca/crl/inter-ca.crl \
  inter-ca/certs/app01.crt
```

**Beklenen (Örnek 3):** Yeni sertifika `OK` (yeni seri, CRL'de yok); eski anahtarın public key özeti tutanaktakiyle **farklı**. Modül 04 Örnek 8 kalıbının kriz versiyonudur.

### Örnek 4: Intermediate İhlali — Etki Alanı Demonstrasyonu

> **Dikkat:** Bu örnek Modül 04 intermediate'ını iptal eder; tüm alt sertifikalar düşer. Gerçek çalıştırmada zincir, Modül 04 Örnek 5–8 akışı yeniden uygulanarak onarılır. Önce snapshot/yedek alınır (`cp -r /lab/pki/04-ca /lab/pki/19-kriz/04-ca-yedek`).

```bash
openssl ca -config root-ca/openssl-root.cnf \
  -revoke inter-ca/certs/inter-ca.crt -crl_reason cACompromise
openssl ca -config root-ca/openssl-root.cnf -gencrl -crldays 1 -out root-ca/crl/root-ca.crl
openssl verify -crl_check_all -CAfile root-ca/certs/root-ca.crt \
  -untrusted inter-ca/certs/inter-ca.crt \
  -CRLfile root-ca/crl/root-ca.crl -CRLfile inter-ca/crl/inter-ca.crl \
  inter-ca/certs/app01.crt
```

**Beklenen (Örnek 4):** `error 23 at 1 depth lookup: certificate revoked` — leaf sağlam olsa bile **depth 1** (intermediate) iptali tüm zinciri düşürür. Tek tek leaf iptalinin neden yetersiz olduğunun kanıtı.

Geri alma: yedekten `04-ca` dizini geri konur (`cp -r` ile) veya Modül 04 Örnek 5–8 akışı yeniden uygulanır; CRL'ler normal `-gencrl` ile tazelenir.

### Örnek 5: Kök Rotasyonu Overlap Drill'i (demo kök, offline)

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -aes-256-cbc -out new-root.key
chmod 400 new-root.key
openssl req -new -x509 -key new-root.key -sha256 -days 3650 \
  -subj "/C=TR/O=PKI Lab/CN=PKI Lab New Root" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:1" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" -out new-root.crt
cat /lab/pki/04-ca/root-ca/certs/root-ca.crt new-root.crt > ../trusted-bundle.pem
openssl verify -CAfile ../trusted-bundle.pem \
  -untrusted /lab/pki/04-ca/inter-ca/certs/inter-ca.crt \
  /lab/pki/04-ca/inter-ca/certs/app01.crt
```

**Beklenen (Örnek 5):** Bundle ile eski zincir hâlâ `OK` — overlap döneminde iki kök birlikte güveniliyor. Runbook'a yazılacak sıra: yeni kök dağıtımı → yeni zincir issuance → istemci doğrulama → **en son** eski kök kaldırma. Demo kök anahtarı örnek ortamı dışında kullanılmaz; gerçek rotasyon Modül 12 ceremony disipliniyle yapılır.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** kanıt dosyaları + olay tutanağı.
2. **Örnek 2:** `Key Compromise` reason'lı CRL, `nextUpdate` +1 gün, `error 23`.
3. **Örnek 3:** yeni seri `OK`, eski anahtar özetiyle farklı public key.
4. **Örnek 4:** `error 23 at 1 depth` — intermediate iptalinin blast radius'u.
5. **Örnek 5:** overlap bundle ile eski zincir `OK`.

---

## Sık hatalar

- **Revoke'u koruma sanmak:** CRL üretilip yayınlanmadan (ve OCSP beslenmeden) iptal istemciye görünmez; dörtleme bölünemez.
- **Sızan anahtarı yeniden kullanmak:** "Yeni sertifika aldım" yetmez; anahtar aynıysa saldırgan yeni sertifikayı da taklit eder. Reissue **yeni anahtarla** yapılır.
- **Yanlış reason kodu:** `keyCompromise` yerine `superseded` yazmak olay analizini ve otomatik tepkileri bozar; ihlal sınıfına doğru kod seçilir.
- **Intermediate iptalini leaf sanmak:** Etki alanı tüm alt sertifikalardır; kesinti planı buna göre kurulur, tek servis onarımı yetmez.
- **Eski kökü erken silmek:** Overlap bitmeden kök kaldırılırsa eski zincirli her şey düşer; sıra Kavram §3'teki gibidir.
- **Kanıt dondurmadan müdahale:** Log/anahtar hash'i/zaman kaydı olmadan post-mortem yapılamaz; tutanak (Modül 12) ilk adımdır.
- **Drill'i üretimde yapmak:** İptal/rotasyon provaları test/demo kökle yapılır; bu modülün Örnek 4'ü bile gerçek CA dizini yedeklenmeden çalıştırılmaz.

Kriz döngüsü bu modülle tamamlanır: tespit → iptal → yayın → reissue → doğrulama → tutanak. Modül 20'de (İleri Konular — HSM, Smart Card/WHfB, step-ca, Vault PKI, Post-Kuantum Hazırlığı) setin kavramsal ufku genişler: anahtarlar donanıma taşınır, kimlik doğrulama phishing'e dirençli hale gelir ve kuantum sonrası geçiş planlanır. Modül 20 "ne zaman gerekir" düzeyindedir; derin uygulama değil, karar kriterleri ve tanıtım demoları içerir.

---

## Kaynaklar

- RFC 5280 §5.3.1 — *CRL reason codes*: `https://www.rfc-editor.org/rfc/rfc5280#section-5.3.1`
- OpenSSL — *openssl-ca(1)* (`-revoke`, `-crl_reason`, `-gencrl`, `-crldays`): `https://docs.openssl.org/3.0/man1/openssl-ca/`
- Modül 04 — CA kurulumu ve Örnek 8 reissue kalıbı; Modül 12 — ceremony/kanıt üçlüsü; Modül 15 — CRL HTTP dağıtımı; Modül 06/13 — AD CS iptal/yayın karşılıkları (set içi).
