# Modül 17: Modern Protokoller — SSH Sertifikaları, ACME, step-ca

## Hedef

Bu modülün sonunda:
- SSH kullanıcı/host sertifikası üretimini ve imzalanmasını, kısa ömür ve principal kavramlarını,
- Test sshd'de `TrustedUserCAKeys` + `AuthorizedPrincipalsFile` ile sertifika girişinin doğrulanmasını,
- KRL ile anahtar/sertifika iptalini,
- ACME akışını (RFC 8555) ve step-ca'da ACME ucunun açılmasını,
- Principal uyuşmazlığı arızasının log'dan teşhis ve onarımını

öğrenmiş olacaksın.

---

## Kavram

### 1. SSH Sertifikası vs X.509

| Özellik | X.509 (Modül 01–16) | SSH sertifikası |
| :--- | :--- | :--- |
| Format | ASN.1/DER, PEM | OpenSSH özel formatı (`*-cert.pub`) |
| Güven modeli | Zincir + kök deposu | **Zincir yok**: CA public key doğrudan `TrustedUserCAKeys` ile güvenilir |
| Kimlik alanı | Subject + SAN | **principals** (`-n`) + key ID (`-I`) |
| Süre | notBefore/notAfter | `-V` geçerlilik aralığı (ör. `+1h`) |
| İptal | CRL / OCSP | **KRL** (Key Revocation List) |
| Tür | CA:TRUE/FALSE ayrımı | user / host (`-h`) bayrağı |

- SSH CA, X.509 CA'dan **bağımsızdır**; aynı kuruluş ikisini ayrı yönetir (step-ca ikisini tek sunucuda birleştirebilir).
- Kısa ömür felsefesi: `+1h`/`+8h` sertifikalarda iptal altyapısına bağımlılık azalır; süre bitince sertifika kendiliğinden geçersizdir.
- Host sertifikası (`-h`): istemci `known_hosts` yerine `@cert-authority` satırıyla CA'ya güvenir; MITM'de "host key changed" uyarısı yerine CA doğrulaması devreye girer.
- Sürüm notu: OpenSSH 8.8+ `ssh-rsa` (SHA-1) imzalarını varsayılan olarak kapatır; örnekler `ed25519` kullanır.

### 2. KRL: SSH'ın İptal Listesi

`ssh-keygen -k` ile üretilen ikili dosya; anahtarları **veya** sertifikaları (seri/key ID ile) iptal eder. `sshd_config` → `RevokedKeys` ile yüklenir. CRL'den farkı: CA imzası yerine KRL'yi üreten anahtarla imzalanır ve `-u` ile güncellenir. Boş KRL üretmek geri alma yoludur.

### 3. ACME Akışı (RFC 8555)

```
istemci                          ACME sunucusu
   |-- GET /directory ------------->|   uçların listesi
   |-- POST newNonce -------------->|
   |-- POST newAccount ------------>|   hesap anahtarıyla kayıt
   |-- POST newOrder (identifiers)->|   sipariş + authorization URL'leri
   |-- GET authz ------------------>|   challenge seçenekleri
   |-- challenge çözümü ----------->|   http-01: /.well-known/acme-challenge/<token>
   |                                |   dns-01: _acme-challenge TXT kaydı
   |                                |   tls-alpn-01: ALPN "acme-tls/1" sertifikası
   |-- POST finalize (CSR) -------->|   imzalı sertifika
   |-- POST certificate ----------->|   PEM indirme
```

- http-01: **sunucuya erişimi** kanıtlar (80 portu gerekir); dns-01: **DNS kontrolünü** kanıtlar (wildcard alabilen tek yöntem); tls-alpn-01: 443'te özel ALPN sertifikası.
- Hesap anahtarı (account key) ile sertifika anahtarı farklıdır; hesap anahtarı ACME işlemlerini imzalar.
- Süre kısalığı (Modül 10: 47 güne iniş) ACME otomasyonunu zorunlu kılar; certbot ve renewal hook'ları **Modül 18**'dedir.

### 4. step-ca: Özel ACME/SSH Sunucusu

step-ca, küçük bir CA sunucusudur; **provisioner** adı verilen kimlik doğrulama kanallarıyla sertifika verir: JWK (tek kullanımlık token), ACME, OIDC, SSH. Örneklerde `localhost:9000`'de çalışır; kendi kökünü üretir (Modül 04 CA'sından bağımsız). Modül 18'de certbot bu ACME ucuna bağlanır; Modül 20'de üretim mimarisi ve alternatiflerle (Vault PKI, HSM) karşılaştırması ele alınır.

---

## Çözümlü örnekler

Örnekler `/lab/pki/17-modern/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. SSH CA ayrı bir güven alanıdır; Modül 04 bağımlılığı yoktur. SSH örneklerinde **ana sshd'ye dokunulmaz**, test için 2222 portunda ikinci bir sshd örneği kullanılır (yalnız `127.0.0.1`'i dinler; iş sonunda kapatılır — Örnek 2 geri alma). `useradd`/`userdel` yalnızca test ortamında yapılır; üretim sunucusunda test kullanıcısı açılmaz. SSH CA anahtarı (`ssh-user-ca`) örnek ortamı dışında taşınmaz.

### Örnek 1: SSH Kullanıcı CA'sı ve Kısa Ömürlü Sertifika

```bash
ssh-keygen -t ed25519 -f ssh-user-ca -N "" -C "PKI Lab SSH User CA"
ssh-keygen -t ed25519 -f user01 -N "" -C "user01 lab key"
ssh-keygen -s ssh-user-ca -I user01@lab.local -n user01 -V +1h user01.pub
ssh-keygen -L -f user01-cert.pub
```

> **Tahmin et:** `-V +1h` yerine `-V +52w` yazsaydın iptal yönetimi açısından ne değişirdi?

**Beklenen (Örnek 1):** `user01-cert.pub` oluşur; `-L` çıktısında `Type: user certificate`, `Principals: user01`, geçerlilik ~1 saat ve `Signing CA: ED25519 SHA256:...` görünür.

### Örnek 2: Test sshd ile Sertifika Girişi (ana sshd değiştirilmez)

```bash
mkdir -p sshd-test principals
sudo useradd -m user01 2>/dev/null || true
ssh-keygen -t ed25519 -f sshd-test/host_key -N ""
echo "user01" > principals/user01
cat > sshd-test/sshd_config <<EOF
Port 2222
ListenAddress 127.0.0.1
HostKey /lab/pki/17-modern/sshd-test/host_key
TrustedUserCAKeys /lab/pki/17-modern/ssh-user-ca.pub
AuthorizedPrincipalsFile /lab/pki/17-modern/principals/%u
PidFile /lab/pki/17-modern/sshd-test/sshd.pid
LogLevel VERBOSE
EOF
sudo /usr/sbin/sshd -t -f /lab/pki/17-modern/sshd-test/sshd_config
sudo /usr/sbin/sshd -f /lab/pki/17-modern/sshd-test/sshd_config
ssh -i user01 -o CertificateFile=user01-cert.pub \
  -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no \
  -p 2222 user01@127.0.0.1 "id"
```

**Beklenen (Örnek 2):** `sshd -t` sessiz (config geçerli); `ssh` çıktısı `uid=...(user01)` — parola/authorized_keys olmadan **sertifika ile** giriş.

**Geri alma:**
```bash
sudo kill "$(cat /lab/pki/17-modern/sshd-test/sshd.pid)"
# test kullanıcısı istenmiyorsa: sudo userdel -r user01  (yalnızca test ortamında!)
```

### Örnek 3: Host Sertifikası ve KRL İptali

Host sertifikası:
```bash
ssh-keygen -s ssh-user-ca -I host01 -h -n localhost,127.0.0.1 -V +52w sshd-test/host_key.pub
ssh-keygen -L -f sshd-test/host_key-cert.pub | head -n 8
```
Test sshd config'ine `HostCertificate /lab/pki/17-modern/sshd-test/host_key-cert.pub` eklenip örnek yeniden başlatılırsa istemci `@cert-authority` satırıyla host'u CA üzerinden doğrular:
```bash
echo "@cert-authority * $(cat ssh-user-ca.pub)" > known_hosts_ca
ssh -i user01 -o CertificateFile=user01-cert.pub -o UserKnownHostsFile=known_hosts_ca \
  -p 2222 user01@127.0.0.1 "id"
```

KRL ile iptal:
```bash
ssh-keygen -k -f revoked.krl user01.pub
echo "RevokedKeys /lab/pki/17-modern/revoked.krl" >> sshd-test/sshd_config
sudo kill "$(cat sshd-test/sshd.pid)"; sudo /usr/sbin/sshd -f sshd-test/sshd_config
ssh -i user01 -o CertificateFile=user01-cert.pub -o UserKnownHostsFile=/dev/null \
  -o StrictHostKeyChecking=no -p 2222 user01@127.0.0.1 "id"
```

> **Tahmin et:** Sertifika süresi hâlâ geçerli; giriş neden düşecek?

**Beklenen (Örnek 3):** Host sertifikası `Type: host certificate`; KRL sonrası `Permission denied (publickey)` — süre dolmadan **iptal** girişi engelledi (D sınıfının SSH karşılığı).

**Geri alma:** boş KRL üret + config'ten `RevokedKeys` satırını kaldır + sshd'yi yeniden başlat:
```bash
ssh-keygen -k -f revoked.krl   # boş KRL
```

### Örnek 4: step-ca ve ACME Ucu (isteğe bağlı, internet gerekir)

smallstep belgelerindeki güncel paket/indirme adımıyla `step` ve `step-ca` kurulur (sürüme göre değişir; kaynak: smallstep docs). Sonra:

```bash
step ca init   # etkileşimli: isim "PKI Lab CA", DNS localhost, adres 127.0.0.1:9000
step ca provisioner add acme --type ACME
step-ca "$(step path)/config/ca.json" &
curl --cacert "$(step path)/certs/root_ca.crt" https://127.0.0.1:9000/acme/acme/directory
```

**Beklenen (Örnek 4):** `directory` JSON'unda `newNonce`, `newAccount`, `newOrder`, `revokeCert` uçları görünür — özel ACME sunucusu hazırdır. certbot'un bu uca bağlanması ve renewal otomasyonu **Modül 18**'de ele alınır.

### Örnek 5: Vaka (boz-onar) — Principal Uyuşmazlığı

**1) Bozuk durum — sertifika yanlış principal ile yeniden imzalanır:**
```bash
ssh-keygen -s ssh-user-ca -I user01@lab.local -n admin -V +1h user01.pub
```

**2) Belirti:**
```bash
ssh -i user01 -o CertificateFile=user01-cert.pub -o UserKnownHostsFile=/dev/null \
  -o StrictHostKeyChecking=no -p 2222 user01@127.0.0.1 "id"
```

**Beklenen (Örnek 5):** `Permission denied (publickey)`. Test sshd VERBOSE logunda (journalctl veya sshd çıktısı) sertifikanın principal'ının `admin` olduğu, `principals/user01` dosyasının ise `user01` beklediği görülür.

**3) Teşhis:**
```bash
ssh-keygen -L -f user01-cert.pub | grep -A 2 Principals
cat principals/user01
```
İki liste kesişmiyor — kimlik eşleşmesi hatası (X.509'daki SAN uyuşmazlığının SSH karşılığı, B sınıfı mantığı).

**4) Onarım:** `-n user01` ile yeniden imzalanır → giriş `uid=...(user01)`. Alternatif onarım: `principals/user01` dosyasına `admin` satırı eklemek (yetki genişletmesi — üretimde onay gerektirir). Geri alma: doğru principal'lı sertifika zaten onarımdır; principals dosyası değiştirildiyse eski haline döndürülür.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** `Type: user certificate`, `Principals: user01`, ~1 saat geçerlilik.
2. **Örnek 2:** `sshd -t` sessiz + `uid=...(user01)`.
3. **Örnek 3:** host certificate çıktısı; KRL sonrası `Permission denied`; boş KRL ile dönüş.
4. **Örnek 4:** ACME directory JSON uçları.
5. **Örnek 5:** principal `admin` vs beklenen `user01` → onarım sonrası başarılı giriş.

---

## Sık hatalar

- **Ana sshd config'ini değiştirmek:** Örnekler ikinci sshd örneği (2222) üzerinde yapılır; ana servise `TrustedUserCAKeys` eklemek üretimde tüm erişimi etkiler.
- **`AuthorizedPrincipalsFile` yolunda `%u` unutmak:** Sabit dosya adı tüm kullanıcılara aynı principal listesini uygular; kullanıcı bazlı yetki bozulur.
- **Host sertifikasında `-h` bayrağını unutmak:** `-h` bayrağı olmadan imzalanan sertifika user tipindedir; sshd host sertifikası olarak kabul etmez.
- **KRL'yi güncellemeyi unutmak:** `ssh-keygen -k -f krl -u <yeni>` ile mevcut liste güncellenir; sıfırdan `-k` eski iptalleri düşürür (geri alma dışında tehlikeli).
- **ssh-rsa (SHA-1) beklemek:** OpenSSH 8.8+ varsayılan olarak kapalıdır; örnekler ve yeni üretim ed25519/ecdsa kullanmalıdır.
- **step-ca kökünü sistem deposuna eklemek:** step-ca kendi kökünü üretir; test kökü yalnızca test istemcisine eklenir (Modül 15 Örnek 2 geri alma kalıbı).

Modern protokol katmanı bu modülle tamamlanır: SSH kısa ömürlü sertifikalarla, web ACME ile ölçeklenir. Modül 18'de (Otomasyon — certbot, ACME istemcileri, renewal hook'ları, step-ca operasyonu) bu uçlar gerçek yenileme döngüsüne bağlanır: sertifika ömrü kısaldıkça otomasyon zorunlu hale gelir.

---

## Kaynaklar

- OpenSSH — *ssh-keygen(1)* (sertifika imzalama, KRL): `https://man.openbsd.org/ssh-keygen.1`
- OpenSSH — *sshd_config(5)* (`TrustedUserCAKeys`, `AuthorizedPrincipalsFile`, `RevokedKeys`, `HostCertificate`): `https://man.openbsd.org/sshd_config.5`
- OpenSSH — *Release Notes 8.8* (ssh-rsa/SHA-1 varsayılan kapalı): `https://www.openssh.com/releasenotes.html#8.8`
- RFC 8555 — *Automatic Certificate Management Environment (ACME)*: `https://www.rfc-editor.org/rfc/rfc8555`
- smallstep — *Configure Certificate Provisioners in step-ca* (ACME provisioner): `https://smallstep.com/docs/step-ca/provisioners/`
- smallstep — *Run your own private CA & ACME server using step-ca*: `https://smallstep.com/blog/private-acme-server/`
