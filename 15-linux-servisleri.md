# Modül 15: Linux Servisleri ve Güven Deposu — Nginx/Apache TLS, Trust Store, CRL Dağıtımı, SAML

## Hedef

Bu modülün sonunda:
- Linux sistem güven deposuna kök eklenmesini, doğrulanmasını ve geri alınmasını,
- Nginx/Apache'e fullchain + anahtar bağlanmasını ve `curl` ile uçtan uca doğrulamayı,
- CRL'nin HTTP üzerinden dağıtımını ve istemciye indirilmesini,
- SAML metadata'sındaki gömülü sertifikanın incelenmesini ve TLS/imza sertifikası ayrımını,
- Eksik zincir arızasının `nginx -t`'nin yakalayamadığını görerek teşhis edilmesini

öğrenmiş olacaksın.

---

## Kavram

### 1. Linux'ta Güven Deposu Mimarisi

Windows'taki tek merkezi deponun (Modül 05) Linux karşılığı **dağıtım ailesine göre** değişir:

| Aile | Kök ekleme dizini | Güncelleme komutu | Bundle (istemcilerin okuduğu) |
| :--- | :--- | :--- | :--- |
| Debian/Ubuntu | `/usr/local/share/ca-certificates/*.crt` | `update-ca-certificates` | `/etc/ssl/certs/ca-certificates.crt` |
| RHEL/Alma/Fedora | `/etc/pki/ca-trust/source/anchors/` | `update-ca-trust` | `/etc/pki/tls/certs/ca-bundle.crt` |

- Debian'da dosya uzantısı **`.crt` olmalıdır**; `.pem` uzantılı dosya sessizce atlanır.
- **Uygulama bazlı depolar** sistem deposunu kullanmaz:

| Uygulama | Kendi deposu | Yönetim |
| :--- | :--- | :--- |
| Firefox | NSS profil deposu | Ayarlar → sertifikalar veya kurumsal politika |
| Java | `cacerts` / `jssecacerts` | `keytool -importcert` |
| Python (requests) | `certifi` paketi | Paket güncellemesi veya `REQUESTS_CA_BUNDLE` |
| Node.js | Derlenmiş kök listesi | `NODE_EXTRA_CA_CERTS` ortam değişkeni |

- Bu yüzden "sistem deposuna ekledim ama uygulama hâlâ güvenmiyor" en sık Linux teşhis bulgusudur (Modül 09 C sınıfı genişletmesi).

### 2. Nginx/Apache TLS Binding

- Nginx: `ssl_certificate` = **fullchain** (önce Leaf, sonra Intermediate; Root gerekmez — istemcinin güven deposunda zaten olmalıdır), `ssl_certificate_key` = private key. Sıra tersse Nginx yanlış sertifikayı sunucu sertifikası sanır (Modül 04 Sık hatalar).
- Anahtar eşleşmesi Modül 09 E sınıfı kontrolüyle yapılır: public key SHA-256 özetleri karşılaştırılır.
- Apache 2.4.8+: `SSLCertificateFile` zinciri de yükler; `SSLCertificateChainFile` **kullanımdan kaldırılmıştır** (resmî mod_ssl belgesi).
- `nginx -t` / `apachectl configtest` sözdizimini ve anahtar eşleşmesini kontrol eder; **zincir tamlığını kontrol etmez** — eksik intermediate ile de "ok" der (Örnek 6 vakası).
- Değişiklik sonrası `reload` (kesintisiz) yeterlidir; `restart` aktif bağlantıları keser.

### 3. CRL'nin HTTP Dağıtımı

Modül 04'te CRL dosya olarak üretilmişti; istemcinin `-crl_check` yapabilmesi için CRL'ye **CDP URL'sinden** erişebilmesi gerekir. Linux karşılığı: Nginx'te bir `location /crl/` bloğu CA'nın ürettiği `.crl` dosyasını sunar. Windows tarafındaki IIS `certdata` kalıbının (Modül 06) aynısıdır. CRL yayın aralığı `nextUpdate` ile istemciye bildirilir; süresi geçmiş CRL, iptal kontrolünü düşürür (Modül 09 D sınıfı).

### 4. SAML: İmza Sertifikası TLS Sertifikası Değildir

SAML'de IdP, assertion'ları **imza sertifikasıyla** imzalar; SP bu sertifikayı metadata'daki `<ds:X509Certificate>` alanından tanır. Bu sertifika TLS sunucu sertifikasından **farklıdır** (EKU gerekmez, ad eşleşmesi aranmaz; önemli olan metadata'daki güven bağıdır). Sertifika yenilemede **rollover**: eski ve yeni sertifika bir süre birlikte metadata'da yayınlanır, SP'ler geçiş yapar, sonra eski kaldırılır. Ani değişim = federation kesintisi.

---

## Çözümlü örnekler

Örnekler `WEB01` rolündeki temsilî makinede `/lab/pki/15-linux-servis/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Modül 04'ün CA'sı (`/lab/pki/04-ca/`) girdi kabul edilir. WSL2'de `systemctl` çalışmayabilir; servis yönetimi için `service nginx ...` veya ön planda `nginx` kullanılır.

### Örnek 1: Web Sertifikası Üretimi ve Anahtar Eşleşmesi Kanıtı

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out web01.key
chmod 600 web01.key
openssl req -new -key web01.key -out web01.csr \
  -subj "/C=TR/O=PKI Lab/CN=web01.lab.local" \
  -addext "subjectAltName=DNS:web01.lab.local,DNS:localhost"
openssl ca -config /lab/pki/04-ca/inter-ca/openssl-inter.cnf \
  -extensions server_cert -days 365 -notext -md sha256 -batch \
  -in web01.csr -out web01.crt
cat web01.crt /lab/pki/04-ca/inter-ca/certs/inter-ca.crt > web01-fullchain.crt
openssl verify -CAfile /lab/pki/04-ca/root-ca/certs/root-ca.crt \
  -untrusted /lab/pki/04-ca/inter-ca/certs/inter-ca.crt web01.crt
```

> **Tahmin et:** SAN'a `localhost` eklemeseydik Örnek 3'teki `curl https://localhost` ne hatası verirdi? (Modül 09 B sınıfı.)

Anahtar eşleşmesi (Modül 09 E kalıbı):
```bash
openssl pkey -in web01.key -pubout | openssl dgst -sha256
openssl x509 -in web01.crt -pubkey -noout | openssl dgst -sha256
```

**Beklenen (Örnek 1):** `web01.crt: OK`; iki SHA-256 satırı **birebir aynı**.

### Örnek 2: Kökün Sistem Güven Deposuna Eklenmesi (Debian)

Test kökü yalnızca **test ortamının (VM/WSL dağıtımı)** güven deposuna eklenir; günlük kullanılan çalışma makinesinin deposuna asla (00 rehberindeki Güvenlik Kuralları). İşlem sonunda kök depodan kaldırılabilir (aşağıdaki geri alma).

```bash
sudo cp /lab/pki/04-ca/root-ca/certs/root-ca.crt /usr/local/share/ca-certificates/pki-lab-root.crt
sudo update-ca-certificates
openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt \
  -untrusted /lab/pki/04-ca/inter-ca/certs/inter-ca.crt web01.crt
```

**Beklenen (Örnek 2):** `1 added, 0 removed; done.` ve `web01.crt: OK` — artık `-CAfile` olarak test kökü değil, **sistem bundle'ı** kullanılır.

RHEL/Alma alternatifi: `sudo cp root-ca.crt /etc/pki/ca-trust/source/anchors/pki-lab-root.crt && sudo update-ca-trust`.

**Geri alma:**
```bash
sudo rm /usr/local/share/ca-certificates/pki-lab-root.crt
sudo update-ca-certificates --fresh
```

### Örnek 3: Nginx TLS Binding ve Uçtan Uca Doğrulama

```bash
command -v nginx || sudo apt-get install -y nginx
mkdir -p www/crl
echo "PKI Lab web" > www/index.html
```

`/etc/nginx/sites-available/pki-lab` dosyası şöyle yazılır:
```nginx
server {
    listen 80;
    listen 443 ssl;
    server_name web01.lab.local localhost;

    ssl_certificate     /lab/pki/15-linux-servis/web01-fullchain.crt;
    ssl_certificate_key /lab/pki/15-linux-servis/web01.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        root /lab/pki/15-linux-servis/www;
        index index.html;
    }
    location /crl/ {
        alias /lab/pki/15-linux-servis/www/crl/;
    }
}
```

```bash
sudo ln -sf /etc/nginx/sites-available/pki-lab /etc/nginx/sites-enabled/pki-lab
sudo nginx -t
sudo service nginx reload   # WSL'de: sudo service nginx start
curl -v https://localhost/ 2>&1 | grep -E "subject:|issuer:|SSL certificate verify|PKI Lab web"
```

**Beklenen (Örnek 3):** `nginx -t` → `syntax is ok / test is successful`; `curl` → `subject: CN=web01.lab.local`, `issuer: ...PKI Lab Intermediate CA 01`, `SSL certificate verify ok` ve `PKI Lab web` gövdesi.

Apache alternatifi (2.4.8+, zincir tek dosyada):
```apache
SSLEngine on
SSLCertificateFile    /lab/pki/15-linux-servis/web01-fullchain.crt
SSLCertificateKeyFile /lab/pki/15-linux-servis/web01.key
```
Doğrulama: `apachectl configtest`. `SSLCertificateChainFile` kullanılmaz (deprecated).

### Örnek 4: CRL'nin HTTP Üzerinden Dağıtımı

```bash
openssl ca -config /lab/pki/04-ca/inter-ca/openssl-inter.cnf -gencrl \
  -out www/crl/inter-ca.crl
curl -s http://localhost/crl/inter-ca.crl -o /tmp/inter-ca.crl
openssl crl -in /tmp/inter-ca.crl -noout -lastupdate -nextupdate
```

**Beklenen (Örnek 4):** İndirilen CRL okunur; `lastUpdate` bugüne yakın, `nextUpdate` +30 gün (Modül 04 `default_crl_days`). Bu URL, sertifikadaki CDP uzantısına yazılacak dağıtım noktasıdır (Modül 06'daki IIS `certdata` karşılığı).

### Örnek 5: SAML Metadata'sındaki Sertifikanın İncelenmesi

Örnek metadata, Örnek 1'in sertifikasıyla üretilir (base64 DER gömülür):
```bash
openssl x509 -in web01.crt -outform DER | base64 -w0 > cert.b64
cat > metadata.xml <<EOF
<EntityDescriptor entityID="https://idp.lab.local">
  <IDPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <KeyDescriptor use="signing">
      <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:X509Data><ds:X509Certificate>$(cat cert.b64)</ds:X509Certificate></ds:X509Data>
      </ds:KeyInfo>
    </KeyDescriptor>
  </IDPSSODescriptor>
</EntityDescriptor>
EOF
sed -n 's/.*<ds:X509Certificate>\(.*\)<\/ds:X509Certificate>.*/\1/p' metadata.xml | \
  base64 -d | openssl x509 -inform DER -noout -subject -dates
```

**Beklenen (Örnek 5):** `subject=C=TR, O=PKI Lab, CN=web01.lab.local` ve geçerlilik tarihleri — metadata'dan çıkarılan sertifika birebir doğrulanır. Gerçek SAML'de bu alan **imza sertifikası** taşır (TLS sertifikası değil); rollover'da iki sertifika yan yana yayınlanır (Kavram §4).

### Örnek 6: Vaka (boz-onar) — Eksik Zincir

**1) Bozuk durum — fullchain yerine yalnız leaf sunulur:**
`/etc/nginx/sites-available/pki-lab` içinde `ssl_certificate` satırı `web01.crt` (leaf) olarak değiştirilir.

**2) Belirti:**
```bash
sudo nginx -t && sudo service nginx reload
curl https://localhost/
```

> **Tahmin et:** `nginx -t` ne der? `curl` ne hatası verir?

**Beklenen (Örnek 6):** `nginx -t` **başarılı** (zincir tamlığını kontrol etmez); `curl` → `SSL certificate problem: unable to get local issuer certificate` (OpenSSL error 20, Modül 09 C sınıfı).

**3) Teşhis — sunucunun gönderdiği zinciri say:**
```bash
openssl s_client -connect localhost:443 -servername localhost -showcerts </dev/null 2>/dev/null | \
  grep -c "BEGIN CERTIFICATE"
```
`1` döner: Intermediate eksik. Sağlam sunucuda `2` olmalıdır.

**4) Onarım ve geri alma:** `ssl_certificate` satırı `web01-fullchain.crt`'ye geri yazılır → `nginx -t` → `reload` → `curl` yeniden `verify ok`. Geri alma adımı bozuk durumun tersidir; config dosyasının yedeğini almak (`cp ... .bak`) daha hızlı dönüş sağlar.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** `web01.crt: OK` + iki eşit SHA-256 public key özeti.
2. **Örnek 2:** `1 added` + sistem bundle'ıyla `OK`.
3. **Örnek 3:** `curl` `SSL certificate verify ok`, doğru subject/issuer.
4. **Örnek 4:** HTTP'den indirilen CRL'de `lastUpdate`/`nextUpdate`.
5. **Örnek 5:** Metadata'dan çıkarılan sertifikanın subject/tarih çıktısı.
6. **Örnek 6:** `nginx -t` ok ama `curl` error 20 → `s_client` 1 sertifika → fullchain onarımı → 2 sertifika + `verify ok`.

---

## Sık hatalar

- **`.pem` uzantısıyla kök eklemek (Debian):** `update-ca-certificates` yalnızca `.crt` dosyalarını işler; dosya sessizce atlanır, "1 added" görülmez.
- **Fullchain sırasını ters yazmak:** Önce Intermediate gelirse Nginx onu sunucu sertifikası sanır; anahtar eşleşmez, servis başlamaz (Modül 04).
- **`nginx -t`'yi zincir doğrulaması sanmak:** Sözdizimi/anahtar kontrolüdür; zincir tamlığı istemci tarafında (`curl`, `s_client -showcerts`) test edilir.
- **Uygulama deposunu atlamak:** Firefox/Java/Python sistem bundle'ını kullanmaz; "her yere ekledim" değil, "ilgili uygulamanın deposuna ekledim" denmelidir.
- **Test kökünü günlük makineye eklemek:** Güvenlik kuralı ihlali; kök yalnızca test ortamına eklenir ve işlem sonunda kaldırılır.
- **SAML imza sertifikasını TLS sertifikasıyla değiştirmek:** Metadata'daki imza sertifikası ani değişirse SP'ler assertion'ları doğrulayamaz; rollover overlap süresi zorunludur.

Linux tarafı bu modülle tamamlanır: güven deposu, TLS binding, CRL dağıtımı ve federation imzası aynı disiplinin parçalarıdır. Modül 16'da (Network — 802.1X/EAP-TLS, VPN, Cihaz Sertifikaları, NDES/SCEP, EST) sertifikalar ağ erişim kontrolüne girer: makineler ve kullanıcılar ağa sertifika ile bağlanır.

---

## Kaynaklar

- Debian Manpages — *update-ca-certificates*: `https://manpages.debian.org/bookworm/ca-certificates/update-ca-certificates.8.en.html`
- Nginx — *ngx_http_ssl_module* (`ssl_certificate`, zincir sırası): `https://nginx.org/en/docs/http/ngx_http_ssl_module.html`
- Apache — *mod_ssl* (`SSLCertificateFile` zincir desteği, `SSLCertificateChainFile` deprecated 2.4.8+): `https://httpd.apache.org/docs/current/mod/mod_ssl.html`
- Red Hat — *Using shared system certificates* (RHEL 9, `update-ca-trust`): `https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/securing_networks/using-shared-system-certificates_securing-networks`
- OASIS — *SAML V2.0 Metadata Specification* (`KeyDescriptor`, rollover): `https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf`
