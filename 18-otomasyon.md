# Modül 18: Otomasyon — certbot, ACME İstemcileri, Renewal Hook'ları, step-ca Operasyonu

## Giriş

Sertifika yenilemeyi **elle yapmaktan çıkarıp otomatiğe** almayı anlatır: certbot, step-ca operasyonu ve Windows'ta win-acme.

**Ne zaman bu modüle gelirsin:**
- Sertifika süreleri kısaldıkça elle yenileme sürdürülemez olduğu için,
- Let's Encrypt veya kendi ACME sunucundan sertifika alacaksan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **certbot** | Linux'ta ACME ile sertifika alan ve yenileyen istemci |
| **Webroot modu** | Alan doğrulamasını web sunucusunun bir dizinine dosya koyarak yapma |
| **Deploy hook** | Yenilenen sertifika alındıktan sonra servisi yeniden yükleyen betik |
| **Renewal conf** | certbot'un her sertifika için yenileme ayarını tuttuğu dosya |
| **Provisioner (step-ca)** | step-ca'ya hangi yöntemle talep gelebileceğini tanımlayan ayar |
| **win-acme** | Windows/IIS'te ACME istemcisi |

**Önkoşul:** Modül 17 ve 21.

---

## Hedef

Bu modülün sonunda:
- certbot'un yerel ACME sunucusuna bağlanmasını ve webroot moduyla sertifika alınmasını,
- Renewal envanterinin (`certbot certificates`, renewal conf, systemd timer) okunmasını,
- Deploy hook ile yenilenen sertifikanın servise taşınmasını ve doğrulanmasını,
- step-ca'nın health/yedek/provisioner operasyonunu,
- win-acme ile Windows/IIS tarafında unattended issuance ve scheduled task yenilemesini

öğrenmiş olacaksın.

---

## Kavram

### 1. Yenileme Yaşam Döngüsü

```
envanter + süre uyarısı  →  ACME renew (süre bitmeden ~30 gün kala)
        →  deploy hook (dosyayı servise taşı + reload)
        →  doğrulama (curl/s_client, Modül 09 kontrolleri)
        →  izleme (Modül 08 izleme temeli + bu modülün envanter/uyarı döngüsü)
```

- certbot varsayılan olarak süresi **30 günden az** kalan sertifikaları yeniler; dolmayı beklemez.
- Yenileme sonrası sertifika **yerinde değişmez**: `/etc/letsencrypt/live/<ad>/` symlink'leri güncellenir; servisin dosyayı yeniden okuması (reload) gerekir. Hook'suz yenileme = eski sertifika sunmaya devam (Modül 14 WinRM thumbprint tuzağının ACME karşılığı).
- Modül 10 takvimi (47 güne iniş) bu döngüyü manuel takibi imkânsız kılar.

### 2. certbot Modları ve Hook Sözleşmesi

| Mod | Challenge | Gereksinim |
| :--- | :--- | :--- |
| `--standalone` | http-01 | 80 portu boş (kendi sunucusunu açar) |
| `--webroot -w <dizin>` | http-01 | Çalışan web sunucusu + yazılabilir kök |
| `--nginx` / `--apache` | http-01 | Plugin, config'i geçici değiştirir |
| `--manual --preferred-challenges dns` | dns-01 | TXT kaydı (wildcard tek yol); `--manual` yenilemede kendiliğinden çalışmaz, otomasyon için DNS sağlayıcı eklentisi (`certbot-dns-*`), `--manual-auth-hook` veya acme.sh/Posh-ACME gerekir |

- Hook dizinleri: `/etc/letsencrypt/renewal-hooks/{pre,deploy,post}/`. **Deploy hook yalnız başarılı yenilemede** çalışır ve `$RENEWED_LINEAGE` (yeni sertifika dizini) ortam değişkenini alır; pre/post her denemede çalışır.
- Hook script'leri **root yetkisiyle** çalışır; içine konan komutlar production etkisi taşır — önce `nginx -t` gibi doğrulama, sonra reload yapılır.
- **`--dry-run` deploy hook'ları çalıştırmaz** (certbot issue #9916); hook testi gerçek yenileme (`--force-renewal`) ile yapılır. Public CA'da rate limit'e dikkat; yerel step-ca'da limit yoktur.
- `--dry-run` public Let's Encrypt **staging** ucunu kullanır; CLI'da veya `cli.ini`'de `--server` verilirse o uç kullanılır (certbot User Guide ile doğrulandı).

### 3. step-ca Operasyonu

- Sağlık: `GET /health` → `{"status":"ok"}`; ACME uçları `/acme/<provisioner>/directory`.
- Yedeklenecekler: `config/ca.json` (provisioner'lar, politika), `certs/` (kök + intermediate), `db/` (issued kayıtları). Kök anahtarının yedeği Modül 12 ceremony kurallarına tabidir.
- Provisioner yönetimi: `step ca provisioner list/add/remove`; her provisioner ayrı kimlik doğrulama kanalıdır (JWK, ACME, OIDC, SSH).
- Kök rotasyonu planlı iş ister: yeni kök dağıtılmadan eski kök kaldırılırsa tüm istemciler düşer (Modül 12 CP/CPS).

### 4. win-acme (Windows/IIS Tarafı)

- win-acme, Windows için **ACMEv2 istemcisidir** (`wacs.exe`); basit IIS senaryosundan tam unattended CLI otomasyonuna kadar ölçeklenir. Kurulum: resmî siteden .zip açılıp `wacs.exe` çalıştırılır veya `dotnet tool install win-acme --global` (win-acme.com).
- İlk başarılı sertifikadan sonra program **tek bir scheduled task** oluşturur: her gün 09:00'da SYSTEM olarak çalışır ve yalnız gerektiğinde yeniler (süre eşiği — varsayılan **55 gün**, `settings.json`'dan değişir; domain listesi değişimi; CA'nın yenileme isteği). certbot'un systemd timer'ının Windows karşılığıdır.
- Unattended örnek (bayraklar CLI referansından doğrulanmıştır; komut referans niteliğindedir):
```cmd
wacs.exe --source iis --siteid 1 --installation iis --accepttos --emailaddress admin@example.com
```
  `--source iis` site binding'lerinden host listesini çıkarır; `--installation iis` yeni sertifikayı binding olarak bağlar (`--installationsiteid` verilmezse kaynak site, `--sslport` varsayılanı 443). Varsayılan store `certificatestore`'dur; modern Windows'ta **WebHosting** deposuna yazar. Alternatif store'lar: `pemfiles`, `pfxfile`, `centralssl`, `keyvault`.
- Manuel yenileme testi: `wacs.exe --renew --force --verbose`. İzleme: Windows Event Viewer + `%programdata%\win-acme\$baseuri$\Log` dizini; yenileme kayıtları .json olarak tutulur (envanterin Windows tarafı).
- **Bakım notu (doğrulanmalı):** Kurulumdan önce win-acme'nin ana projesinin güncel bakım durumunu ve devam eden forkunu (simple-acme) kontrol et; alternatifler Posh-ACME ve Certify The Web'dir. 55 günlük varsayılan eşik 47 günlük sertifika döneminde de yeniden ayarlanmalıdır (Modül 10).
- **Risk ve geri alma:** `--installation iis` production binding'ini değiştirir; önce test sitesinde denenir. Geri alma: IIS Manager'dan binding eski sertifikaya döndürülür (Modül 07 binding pratiği); yenileme kaydı `wacs.exe --cancel` ile iptal edilir. Public CA'da rate limit ve staging kuralları bu istemci için de geçerlidir (Modül 10).

---

## Çözümlü örnekler

Örnekler `/lab/pki/18-otomasyon/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Modül 17'nin step-ca'sı (`127.0.0.1:9000`, ACME provisioner'lı) ve deploy hook için Modül 15'in Nginx'i ön kabul edilir. Public ACME (Let's Encrypt) gerçek domain + internet ister; örnekler bunun yerine **yerel step-ca** kullanır.

### Örnek 1: certbot ile step-ca'dan Sertifika Alma (webroot)

```bash
command -v certbot || sudo apt-get install -y certbot
sudo env REQUESTS_CA_BUNDLE="$(step path)/certs/root_ca.crt" \
  certbot certonly --webroot -w /lab/pki/15-linux-servis/www \
  --server https://127.0.0.1:9000/acme/acme/directory \
  -d localhost --register-unsafely-without-email --agree-tos --non-interactive
sudo certbot certificates
```

> **Tahmin et:** `REQUESTS_CA_BUNDLE` verilmezse certbot hangi hatayı verir? (Modül 09 C sınıfının istemci tarafı.)

**Beklenen (Örnek 1):** `Successfully received certificate`; `Certificate Name: localhost`, dizin `/etc/letsencrypt/live/localhost/`, geçerlilik step-ca varsayılanı (24h — kısa ömür felsefesi, Modül 17).

Not: `--standalone` alternatifi 80 portunu ister; Modül 15 Nginx'i 80'i dinliyorsa çakışır. Webroot bu yüzden tercih edilir.

### Örnek 2: Renewal Envanteri ve Zamanlayıcı

```bash
sudo cat /etc/letsencrypt/renewal/localhost.conf
systemctl list-timers 'certbot*' 2>/dev/null || ls /etc/cron.d/ | grep certbot
```

**Beklenen (Örnek 2):** conf içinde `server = https://127.0.0.1:9000/acme/acme/directory`, `authenticator = webroot`, webroot path; Debian paketinde `certbot.timer` aktif (günde iki deneme). WSL'de systemd yoksa cron satırı kontrol edilir.

### Örnek 3: Deploy Hook — Yenilenen Sertifikanın Nginx'e Taşınması

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
sudo tee /etc/letsencrypt/renewal-hooks/deploy/pki-lab.sh > /dev/null <<'EOF'
#!/bin/bash
set -e
cp "$RENEWED_LINEAGE/fullchain.pem" /lab/pki/15-linux-servis/web01-fullchain.crt
cp "$RENEWED_LINEAGE/privkey.pem" /lab/pki/15-linux-servis/web01.key
chmod 600 /lab/pki/15-linux-servis/web01.key
nginx -t && service nginx reload
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/pki-lab.sh
sudo certbot renew --force-renewal
curl --cacert "$(step path)/certs/root_ca.crt" -v https://localhost/ 2>&1 | \
  grep -E "issuer:|SSL certificate verify"
```

**Beklenen (Örnek 3):** `--force-renewal` yeni sertifika alır **ve hook'u çalıştırır**; `curl` issuer'ı step-ca kökü/intermediate'ı olur, `verify ok`. Hook olmasaydı Nginx eski (Modül 04) sertifikayı sunmaya devam ederdi — yenileme sessiz kalırdı.

### Örnek 4: step-ca Operasyon Kontrolü

```bash
step ca provisioner list
curl --cacert "$(step path)/certs/root_ca.crt" https://127.0.0.1:9000/health
mkdir -p /lab/pki/18-otomasyon/step-ca-yedek
cp -r "$(step path)/config" "$(step path)/certs" "$(step path)/db" /lab/pki/18-otomasyon/step-ca-yedek/
```

**Beklenen (Örnek 4):** provisioner listesinde `acme` (tip ACME) görünür; `/health` → `{"status":"ok"}`; yedek dizininde `ca.json`, `root_ca.crt`, `db` kopyaları. Kök anahtarı yedeği şifreli saklanır (Modül 12).

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** `Successfully received certificate` + `certbot certificates` localhost kaydı.
2. **Örnek 2:** renewal conf'ta server/webroot satırları + aktif timer/cron.
3. **Örnek 3:** force-renewal + hook sonrası `curl` issuer değişimi ve `verify ok`.
4. **Örnek 4:** provisioner listesi, `{"status":"ok"}`, yedek dosyaları.

---

## Sık hatalar

- **Hook'suz yenileme:** Sertifika yenilenir ama servis eski dosyayı okur; kesinti, yenilemeden sonra "eski sertifika" şikâyetiyle gelir. Deploy hook + reload zorunludur.
- **`--dry-run` ile hook testi:** Dry-run deploy hook'ları atlar (issue #9916); "test başarılı" sanılıp hook hiç çalışmamış olur.
- **Challenge yolunu redirect'e kurban etmek:** `/.well-known/acme-challenge/` HTTPS'e yönlendirilirse http-01 token'ı 301 alır ve doğrulama düşer; redirect kuralları bu yolu **istisna** tutmalıdır (Nginx'te bu yol için ayrı `location` bloğu tanımlanır).
- **Wildcard dizin tuzağı:** `live/` dizini ilk domain adıyla oluşur (`example.com`), `*.example.com` ile değil; hook sabit yanlış yol beklerse `cannot load certificate` alınır.
- **standalone + çalışan web sunucusu:** 80 portu doluyken `--standalone` bind edemez; webroot veya plugin modu seçilir.
- **Public ACME'de e-postasız kayıt:** Süre uyarıları ve hesap kurtarma e-postaya bağlıdır; `--register-unsafely-without-email` yalnız yerel örnek ortam içindir.
- **Rate limit'i unutmak:** Let's Encrypt üretim ucunda haftalık limitler vardır; testler staging (`https://acme-staging-v02.api.letsencrypt.org/directory`) ile yapılır.

Otomasyon döngüsü bu modülle kurulur: issuance → yenileme → deploy → doğrulama. Modül 19'da (Kriz Yönetimi — Anahtar İhlali, Acil İptal, Kök Rotasyonu, Olay Müdahalesi) bu döngünün bozulduğu senaryolar ele alınır: anahtar sızıntısı, yanlış issuance ve kök compromise durumunda saatler içinde yapılacaklar.

---

## Kaynaklar

- Certbot — *User Guide* (modlar, hook'lar, renew): `https://eff-certbot.readthedocs.io/en/stable/using.html`
- smallstep — *Configure ACME Clients with step-ca* (`--server`, `REQUESTS_CA_BUNDLE`): `https://smallstep.com/docs/tutorials/acme-protocol-acme-clients/`
- Let's Encrypt — *Staging Environment*: `https://letsencrypt.org/docs/staging-environment/`
- Let's Encrypt — *Rate Limits*: `https://letsencrypt.org/docs/rate-limits/`
- certbot issue #9916 — *dry-run does not execute renewal-hooks/deploy/*: `https://github.com/certbot/certbot/issues/9916`
- win-acme — *Command line arguments* (`--source iis`, `--installation iis`, `--renew --force`, store varsayılanları): `https://www.win-acme.com/reference/cli`
- win-acme — *Automatic renewal* (scheduled task, 55 gün eşiği, log dizini): `https://www.win-acme.com/manual/automatic-renewal`
- RFC 8555 — *ACME*: `https://www.rfc-editor.org/rfc/rfc8555`
