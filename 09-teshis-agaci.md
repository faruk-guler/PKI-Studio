# Modül 09: Teşhis Ağacı — Belirtiden Nedene

## Hedef

Bu modülün sonunda:
- Bir TLS/sertifika hatasının **değişiklik yapmadan önce** kanıt toplanarak (`s_client`, `certutil -dump`, tarayıcı hata kodu) analizini,
- Hataların beş arıza sınıfına ayrılmasını: **süre**, **SAN/isim**, **zincir/güven**, **iptal/CRL**, **anahtar eşleşmesi/binding**,
- OpenSSL, Windows (`CRYPT_E_*`, `CERT_E_*`) ve tarayıcı (`ERR_CERT_*`) hata metinlerinin aynı teşhis ağacında eşleştirilmesini,
- Altı klasik arıza vakasında belirtiden nedeni bulma ve onarımı doğrulama zincirini

öğrenmiş olacaksın. Bu modül setin teşhis omurgasıdır: buradaki ağaç, Modül 01'deki `CA:TRUE` tuzağından Modül 07'deki LDAPS seçim sorununa kadar set boyunca görülen hataları tek bir zihinsel modelde birleştirir.

---

## Kavram

### 1. Beş Kontrol Modeli

Modül 01'de istemcinin üç sorusunu görmüştün (tarih, isim, zincir). Operasyonda buna iki kontrol daha eklenir: **iptal durumu** ve **anahtar sahipliği**. Her sertifika hatası bu beş kontrolden birinin düşmesidir:

| # | Kontrol | Soru | Düşerse arıza sınıfı |
| :--- | :--- | :--- | :--- |
| 1 | `Validity` | Sertifika (ve istemci saati) geçerli aralıkta mı? | **A — Süre / NTP** |
| 2 | `SAN` | Bağlanılan ad/IP sertifikanın SAN listesinde var mı? | **B — SAN / isim** |
| 3 | Zincir | İmza zinciri istemcinin Trusted Root deposuna ulaşıyor mu? | **C — Zincir / güven** |
| 4 | CRL/OCSP | Sertifika iptal edilmemiş mi ve iptal bilgisine erişilebiliyor mu? | **D — İptal / CRL** |
| 5 | Key eşleşmesi | Sunucu, sertifikadaki public key'in karşılığı olan private key'i kullanıyor mu? | **E — Key / binding** |

### 2. Teşhis Ağacı

```text
Belirti: TLS hatasi / "guvenilir degil" / servis baglanamiyor
  |
  +-- 1) KANIT TOPLA (hicbir sey degistirme!)
  |      openssl s_client -connect host:port -servername host -showcerts
  |      certutil -dump dosya.crt   /   tarayici hata kodu
  |
  +-- 2) Tarih gecerli mi? (sertifika + istemci saati)
  |      Hayir -> SINIF A  (error 10 / CERT_E_EXPIRED / ERR_CERT_DATE_INVALID)
  |
  +-- 3) Baglanilan ad SAN'da var mi?
  |      Hayir -> SINIF B  (error 62 / CERT_E_CN_NO_MATCH / ERR_CERT_COMMON_NAME_INVALID)
  |
  +-- 4) Zincir Trusted Root'a ulasiyor mu?
  |      Hayir -> SINIF C  (error 19-20 / CERT_E_UNTRUSTEDROOT / ERR_CERT_AUTHORITY_INVALID)
  |
  +-- 5) Iptal durumu temiz mi? (CRL/OCSP erisimi dahil)
  |      Hayir -> SINIF D  (error 23 / CRYPT_E_REVOKED / CRYPT_E_REVOCATION_OFFLINE)
  |
  +-- 6) Sunucu dogru anahtarla mi kullaniyor?
         Hayir -> SINIF E  (SHA-256 eslesmez / HasPrivateKey=False / error 183)
```

> **Altın kural:** Önce kanıt, sonra değişiklik. Hata metnini birebir kaydet; "güvenilir değil" deyip sertifikayı rastgele yenilemek teşhis değil, tahmindir. Yenileme yalnızca A ve B sınıflarında (süre/isim) doğrudan çözümdür; C, D ve E sınıflarında yeni sertifika almak sorunu **çözmez**.

### 3. Hata Metni → Sınıf Eşleme Tablosu

Aynı arıza, farklı platformlarda farklı metinlerle görünür. Ezberlenecek olan komut değil, bu eşlemedir:

| Sınıf | OpenSSL (`verify` / `s_client`) | Windows (`certutil` / CryptoAPI) | Tarayıcı | Servis logs |
| :--- | :--- | :--- | :--- | :--- |
| **A — Süre** | `error 10 ... certificate has expired` | `CERT_E_EXPIRED (0x800B0101)` | `ERR_CERT_DATE_INVALID` | — |
| **B — SAN** | `error 62 ... hostname mismatch` | `CERT_E_CN_NO_MATCH (0x800B010F)` | `ERR_CERT_COMMON_NAME_INVALID` | — |
| **C — Zincir** | `error 20 ... unable to get local issuer certificate` (ara CA eksik), `error 19 ... self signed certificate in certificate chain` (root güvenilmiyor) | `CERT_E_UNTRUSTEDROOT (0x800B0109)`, `CERT_E_CHAINING (0x800B010A)` | `ERR_CERT_AUTHORITY_INVALID` | Nginx: istemci tarafında zincir hatası |
| **D — İptal/CRL** | `error 23 ... certificate revoked`; CRL süresi: `openssl crl -nextupdate` | `CRYPT_E_REVOKED (0x80092010)`, `CRYPT_E_REVOCATION_OFFLINE (0x80092013)` | `ERR_CERT_REVOKED` | LDAPS: `Event ID 1220 / 36870` (CRL erişilemez) |
| **E — Key/binding** | `key values mismatch` (Nginx başlangıç hatası); SHA-256 özetleri farklı | `HasPrivateKey = False`; IIS `error 183`; LDAPS `Event ID 36870` | — | Schannel: `The certificate does not have a private key` |

*(Hata numaraları OpenSSL 3.x ve Windows Server 2019/2022 içindir; örnek metinlerdir, farklı sürümlerde değişebilir.)*

---

## Çözümlü örnekler

Örnekler `/lab/pki/09-teshis/` dizini ve Modül 04'ün CA dosyalarına **referans** varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Vakalarda CA'nın kendisi bozulmaz; yalnızca üretilen kopyalar üzerinden ilerlenir.

### Örnek 1: Kanıt Toplama Kiti ve Sağlam Zemin

Önce **sağlam** sertifikanın doğrulandığı görülür (teşhisin referans noktası budur):

```bash
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt \
  ../04-ca/inter-ca/certs/app01.crt
```

**Beklenen (Örnek 1):** `../04-ca/inter-ca/certs/app01.crt: OK`. Bu satır düşüyorsa Modül 04 örneklerine dönülür; teşhis sağlam zemin ister.

Canlı bir servisten kanıt toplama kiti (her vakada ilk bakılacak komut):
```bash
openssl s_client -connect app01.lab.local:443 -servername app01.lab.local -showcerts </dev/null 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```
*(Canlı servis örneği olarak bu komut Modül 07'deki vCenter/IIS/LDAPS hedeflerine uygulanabilir; `-showcerts` sunucunun gönderdiği **tüm** zinciri basar — C sınıfı teşhisin birinci kanıtı budur.)*

### Örnek 2: Sınıf A — Süresi Dolmuş Sertifika

**1) Bozuk durum — geçmiş tarihli bir sertifika imzalanır** (`openssl ca` tarih biçimi `YYYYMMDDHHMMSSZ`):
```bash
openssl ca -config ../04-ca/inter-ca/openssl-inter.cnf \
  -extensions server_cert -notext -md sha256 \
  -startdate 20200101000000Z -enddate 20210101000000Z \
  -in ../03-csr/app01.csr -out expired.crt
```

**2) Belirti — önce tahmin et, sonra beklenen çıktıyla karşılaştır:**
```bash
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt expired.crt
```

**Beklenen (Örnek 2):** `error 10 at 0 depth lookup: certificate has expired`.

**3) Teşhis:** Ağacın 2. dalı. İki olası neden vardır: sertifika gerçekten dolmuştur **veya istemcinin saati yanlıştır** (NTP kayması). Ayrım: `openssl x509 -in expired.crt -noout -dates` ile tarihleri oku ve istemcide `date` komutuna bak. Sertifika tarihleri doğruysa suçlu saatidir; Windows'ta aynı hata `CERT_E_EXPIRED`, tarayıcıda `ERR_CERT_DATE_INVALID` olarak görünür.

**4) Onar — geçerli tarihlerle yeniden imzalanır ve kanıtlanır:**
```bash
openssl ca -config ../04-ca/inter-ca/openssl-inter.cnf \
  -extensions server_cert -days 365 -notext -md sha256 \
  -in ../03-csr/app01.csr -out app01-taze.crt
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt app01-taze.crt
```

**Beklenen:** `app01-taze.crt: OK`.

### Örnek 3: Sınıf B — SAN Uyuşmazlığı

**1) Bozuk durum — doğru sertifikaya yanlış adla bağlanılır:** Sertifika sağlamdır; hata, istemcinin kullandığı addadır. `app01-taze.crt` SAN listesinde `portal2.lab.local` **yoktur**:
```bash
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt \
  -verify_hostname portal2.lab.local app01-taze.crt
```

**2) Belirti:** `error 62 at 0 depth lookup: hostname mismatch` (`-verify_hostname` OpenSSL 1.1.1+ `verify` parametresidir — 1.1.1 man sayfasında doğrulandı; 1.0.x'te bulunmaz).

**3) Teşhis:** Ağacın 3. dalı. SAN'ı oku ve bağlanılan adla karşılaştır:
```bash
openssl x509 -in app01-taze.crt -noout -ext subjectAltName
```
Gerçek hayatta bu hata, servise kısa ad yerine FQDN ile (veya tersi) bağlanınca, ya da yük dengeleyici arkasındaki ad sertifikaya yazılmayınca çıkar. Tarayıcıdaki karşılığı `ERR_CERT_COMMON_NAME_INVALID`'dır — adında "COMMON_NAME" geçse de modern istemciler **SAN'a** bakar; CN'nin doğru olması kurtarmaz.

**4) Onar:** İki seçenek: istemci SAN'da yazan adla bağlanır **veya** Modül 03'teki gibi eksik adlar SAN'a eklenip CSR yeniden imzalatılır. Doğrulama:
```bash
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt \
  -verify_hostname app01.lab.local app01-taze.crt
```

**Beklenen:** `app01-taze.crt: OK`.

### Örnek 4: Sınıf C — Eksik Ara CA ve Güvenilmez Root

**1) Bozuk durum — ara CA denklem dışı bırakılır:** Yalnızca Root'a güvenilip Intermediate verilmediğinde "istemci ara CA'yı bulamıyor" durumu oluşur:
```bash
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt app01-taze.crt
```

**2) Belirti:** `error 20 at 0 depth lookup: unable to get local issuer certificate`.

**3) Teşhis:** Ağacın 4. dalı. `error 20` iki farklı kökten gelebilir ve ayrım **sunucunun gönderdiği zincire** bakılarak yapılır:
- Sunucu yalnızca leaf gönderiyorsa (`s_client -showcerts` çıktısında tek sertifika) → **sunucu tarafında fullchain eksiktir** (Modül 04: `cat app01.crt inter-ca.crt > fullchain`; sıra Leaf → Intermediate).
- Sunucu zinciri tam gönderiyor ama istemcide Root yoksa → **güven deposu eksiktir**; Windows'ta Root CA `Root`, ara CA `CA` deposunda olmalıdır (Modül 05). Kurumsal dağıtım GPO iledir; test VM'de `certutil -addstore` kullanılır, üretim makinesine test CA eklenmez.

**4) Onar — ara CA `-untrusted` ile geri verilir:**
```bash
openssl verify -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt app01-taze.crt
```

**Beklenen:** `app01-taze.crt: OK`. Windows karşılığı: `certutil -verify -urlfetch app01.crt` çıktısında Leaf → Intermediate → Root adımlarının üçü de listelenir.

### Örnek 5: Sınıf D — İptal Edilmiş Sertifika ve Bayat CRL

**1) Bozuk durum — yeni bir kopya imzalanır ve iptal edilir** (Modül 04 Örnek 7 akışının tekrarı):
```bash
openssl ca -config ../04-ca/inter-ca/openssl-inter.cnf \
  -extensions server_cert -days 365 -notext -md sha256 \
  -in ../03-csr/app01.csr -out revoke-test.crt
openssl ca -config ../04-ca/inter-ca/openssl-inter.cnf \
  -revoke revoke-test.crt -crl_reason keyCompromise
openssl ca -config ../04-ca/inter-ca/openssl-inter.cnf -gencrl \
  -out ../04-ca/inter-ca/crl/inter-ca.crl
```

**2) Belirti:**
```bash
openssl verify -crl_check -CAfile ../04-ca/root-ca/certs/root-ca.crt \
  -untrusted ../04-ca/inter-ca/certs/inter-ca.crt \
  -CRLfile ../04-ca/inter-ca/crl/inter-ca.crl revoke-test.crt
```

**Beklenen (Örnek 5):** `error 23 at 0 depth lookup: certificate revoked`.

**3) Teşhis:** Ağacın 5. dalı, iki alt durum:
- **Sertifika gerçekten iptal edilmiş** (`error 23`, `CRYPT_E_REVOKED`): Bu bir arıza değil, güvenlik kontrolünün **doğru çalışmasıdır**. Onarım sertifikayı "düzeltmek" değil, iptal nedenini (burada `keyCompromise`) ortadan kaldırıp **yeni anahtarla** yeni sertifika almaktır.
- **CRL'e erişilemiyor veya CRL bayat** (`CRYPT_E_REVOCATION_OFFLINE`, LDAPS `Event ID 1220`): Yaprak sertifika sağlam olsa bile istemci iptal kontrolü yapamadığı için bağlantıyı keser. Kontrol:
```bash
openssl crl -in ../04-ca/inter-ca/crl/inter-ca.crl -noout -lastupdate -nextupdate
```
`NextUpdate` geçmişteyse CA yeni CRL yayınlamamış demektir (Modül 08'deki izleme konusu). Windows istemcide güncel CRL indiği halde eski hata sürüyorsa önbellek temizlenir: `certutil -urlcache * delete`.

**4) Onar:** Yeni anahtar + CSR + imza (Modül 04 Örnek 8) ve `-gencrl` ile taze CRL. Doğrulama: yeni sertifika için `-crl_check` çıktısı `OK` olmalıdır.

### Örnek 6: Sınıf E — Anahtar Eşleşmiyor

**1) Bozuk durum — sertifika yabancı bir anahtarla eşleştirilir:**
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out yanlis.key
chmod 600 yanlis.key
openssl pkey -in yanlis.key -pubout | openssl dgst -sha256
openssl x509 -in app01-taze.crt -pubkey -noout | openssl dgst -sha256
```

**2) Belirti:** İki SHA-256 özeti **farklıdır**. Bu sertifika bu anahtarla kullanılamaz: Nginx bu ikiliyle başlatılırsa `SSL_CTX_use_PrivateKey_file ... key values mismatch` hatası verir; TLS el sıkışması düşer.

**3) Teşhis:** Ağacın 6. dalı. Windows'taki üç görünümü:
- `HasPrivateKey = False` → sertifika key'siz yüklenmiştir; CSR aynı makinede üretildiyse `certutil -repairstore My <THUMBPRINT>` (Modül 05).
- LDAPS'te doğru sertifika dururken yanlış olan sunuluyordur → `My` deposunda birden fazla `ServerAuth` sertifikası vardır; seçim öngörülemez. Kesin çözüm `NTDS\Personal` deposudur (Modül 07).
- IIS'te `error 183` → binding'de eski HTTP.SYS kaydı duruyordur; önce `netsh http delete sslcert`, sonra `AddSslCertificate` (Modül 07).

**4) Onar — doğru anahtarla eşleşme kanıtlanır:**
```bash
openssl pkey -in ../03-csr/app01.key -pubout | openssl dgst -sha256
openssl x509 -in app01-taze.crt -pubkey -noout | openssl dgst -sha256
```

**Beklenen (Örnek 6):** İki özet **birebir aynıdır**. Bu iki satır, Modül 01'den beri kullandığın "sertifika bu anahtara ait" kanıtının ta kendisidir.

### Örnek 7: Windows Tarafında Aynı Ağaç

Modül 04/05 dosyalarının test makinesinde olduğu varsayımıyla teşhis kitinin Windows karşılığı:

```cmd
certutil -dump C:\lab\pki\09-teshis\app01-taze.crt
certutil -verify -urlfetch C:\lab\pki\09-teshis\app01-taze.crt
```

- `-dump` → kontroller 1, 2 (tarih, SAN) ve sertifikanın kendisi.
- `-verify -urlfetch` → kontroller 3, 4 (zincir + AIA/CDP erişimi); hata kodu eşleme tablosundaki sınıfa gider.
- Depo/binding şüphesinde: `Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey` ve `netsh http show sslcert`.

**Beklenen (Örnek 7):** `-verify -urlfetch` çıktısında Leaf → Intermediate → Root zinciri tamamlanır; CRL URL'si tanımlı değilse `CRYPT_E_NO_REVOCATION_CHECK` uyarısı görülebilir (bu, Modül 05'teki notla aynıdır — zincir doğrulamasının düştüğü anlamına gelmez).

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1 (sağlam zemin):** `app01.crt: OK`.
2. **Örnek 2 (Sınıf A):** `error 10 at 0 depth lookup: certificate has expired`; onarım sonrası `app01-taze.crt: OK`.
3. **Örnek 3 (Sınıf B):** `-verify_hostname portal2.lab.local` → `error 62 ... hostname mismatch`; doğru adla `OK`.
4. **Örnek 4 (Sınıf C):** `-untrusted` olmadan → `error 20 ... unable to get local issuer certificate`; ara CA eklenince `OK`.
5. **Örnek 5 (Sınıf D):** `-crl_check` → `error 23 ... certificate revoked`; `index.txt`'de `revoke-test.crt` kaydı `R` olur.
6. **Örnek 6 (Sınıf E):** Yabancı anahtarla SHA-256 özetleri farklı, doğru anahtarla birebir aynı.

---

## Sık hatalar

- **Kanıt toplamadan müdahale etmek:** Hatayı görür görmez sertifikayı yenilemek veya depoya sertifika eklemek. C, D ve E sınıflarında yeni sertifika sorunu çözmez; önce hata metnini kaydet ve sınıfa karar ver.
- **`error 20`'yi her zaman "root eksik" sanmak:** Aynı hata, sunucunun ara CA'yı göndermemesinden de gelir. Ayrım `s_client -showcerts` ile sunucunun fiilen gönderdiği zincire bakarak yapılır.
- **İptal hatasını CRL silerek "çözmek":** CRL'i kaldırmak iptal kontrolünü kapatır; bu bir onarım değil, güvenlik kontrolünü devre dışı bırakmaktır.
- **SAN yerine CN'ye bakmak:** `ERR_CERT_COMMON_NAME_INVALID` adındaki "COMMON_NAME" ifadesine aldanıp CN'yi düzeltmek. Modern istemciler yalnızca SAN'a bakar.
- **İstemci saatini atlamak:** Sertifika tarihleri doğruyken NTP kayması yüzünden A sınıfı hata alınabilir; `date` / `w32tm /query /status` kontrolü teşhisin parçasıdır.
- **`-checkend` birimini gün sanmak:** Modül 08'deki gibi değer saniyedir; izleme eşiği kurarken 30 gün = `2592000`.

Teşhis disiplini bu modülle kurulur: bir hata metni artık tek bir ağaçta sınıflandırılır — kanıt topla → beş kontrol → sınıf → onar → kanıtla. Modül 10'da (Public PKI Ekosistemi) bu doğrulama zincirinin internet tarafı ele alınır: root programları, CA/Browser Forum kuralları, Certificate Transparency, CAA ve kısalan sertifika süreleri.

---

## Kaynaklar

- OpenSSL Man Sayfaları (`man 1 openssl-verify`, `man 1 openssl-s_client`, `man 1 openssl-ca`, `man 1 openssl-crl`): `https://docs.openssl.org/3.0/man1/`
- OpenSSL 1.1.1 Man — *openssl-verify* (`-verify_hostname` seçeneğinin 1.1.1'de varlığı): `https://www.openssl.org/docs/man1.1.1/man1/verify.html`
- IETF RFC 5280 — *Internet X.509 PKI Certificate and CRL Profile* (zincir doğrulama algoritması): `https://datatracker.ietf.org/doc/html/rfc5280`
- Microsoft Learn — *COM Error Codes (Security and Setup)* (`CRYPT_E_*` kodları, örn. CRYPT_E_REVOKED 0x80092010): `https://learn.microsoft.com/en-us/windows/win32/com/com-error-codes-4`
