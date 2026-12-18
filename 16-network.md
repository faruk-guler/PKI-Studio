# Modül 16: Network — 802.1X/EAP-TLS, VPN, Cihaz Sertifikaları, NDES/SCEP, EST

## Giriş

Ağ erişiminde **sertifikaların kullanımını** anlatır: 802.1X ile kablolu/kablosuz kimlik doğrulama, VPN ve cihazların otomatik sertifika alması.

**Ne zaman bu modüle gelirsin:**
- EAP-TLS ile cihaz kimlik doğrulaması kuracaksan,
- RADIUS/NPS veya VPN'de sertifika modu kullanacaksan,
- Cihazlara sertifikayı otomatik dağıtmak istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **802.1X / EAP-TLS** | Ağa girişte sertifikayla kimlik doğrulama |
| **RADIUS / NPS / FreeRADIUS** | Doğrulamayı yapan sunucu (Windows NPS veya Linux FreeRADIUS) |
| **`eapol_test`** | EAP-TLS'i RADIUS sunucuya karşı deneyen test aracı |
| **SCEP / NDES** | Cihazların sertifika alması için eski ve yaygın protokol; Windows tarafı NDES |
| **EST** | SCEP'in modern alternatifi |
| **Sertifika modu (VPN)** | Parola yerine sertifikayla bağlanma |

**Önkoşul:** Modül 04 ve 06.

---

## Hedef

Bu modülün sonunda:
- 802.1X/EAP-TLS akışını ve makine/kullanıcı kimliği ayrımını,
- NPS ve FreeRADIUS'un EAP-TLS yapılandırmasını ve `eapol_test` ile doğrulamasını,
- OpenVPN/strongSwan sertifika modu config'lerinin okunmasını ve doğrulanmasını,
- Cihaz enrollment protokollerinin (SCEP/NDES, EST, ACME) karşılaştırmasını ve NDES ucu doğrulamasını

öğrenmiş olacaksın.

---

## Kavram

### 1. 802.1X/EAP-TLS Akışı

```
Supplicant            Authenticator              RADIUS               CA
(istemci cihaz)       (switch / AP)              (NPS / FreeRADIUS)   (güven çapası)
    |                      |                          |                   |
    |--- EAPOL-Start ----->|                          |                   |
    |                      |--- RADIUS Access-Req --->|                   |
    |<-------------- EAP-TLS el sıkışma (karşılıklı) ------------------>|
    |   istemci sertifikası (clientAuth)  sunucu sertifikası (serverAuth)|
    |                      |<-- Access-Accept (+VLAN) |                   |
    |<--- port açılır -----|                          |                   |
```

- **Karşılıklı doğrulama:** istemci RADIUS'un sertifikasını, RADIUS istemcinin sertifikasını doğrular. İki tarafın da kökü güven deposunda olmalıdır.
- **Makine vs kullanıcı kimliği:** makine sertifikası (SAN: DNS `client01.lab.local`) cihazı, kullanıcı sertifikası (SAN: UPN `user@lab.local`) kişiyi doğrular. Kurumsal 802.1X'te ikisi birlikte istenir.
- **AD eşlemesi:** kullanıcı/makine sertifikasının AD hesabına bağlanması KB5014754 strong mapping kurallarına tabidir (Modül 13 Örnek 5); zayıf eşleme 802.1X'te de reddedilir.
- EAP-TLS standardı: RFC 5216. TLS 1.3 ile EAP-TLS ayrı bir güncelleme gerektirir (RFC 9190, EAP-TLS 1.3); örnekler TLS 1.2 EAP-TLS kullanır.

### 2. RADIUS Sertifika Gereksinimleri

| Taraf | EKU | Ad/SAN | Zincir |
| :--- | :--- | :--- | :--- |
| RADIUS sunucusu | `serverAuth` | CN/SAN, istemcinin bağlandığı adla eşleşmeli | İstemci köke güvenmeli; intermediate gönderilmeli |
| 802.1X istemcisi | `clientAuth` | Makine: DNS; kullanıcı: UPN (RFC822) veya SID uzantısı | RADIUS köke güvenmeli |

NPS, sunucu sertifikasını ağ politikasından seçer; istemci sertifikasını ise AD eşlemesi + iptal kontrolüyle denetler. FreeRADIUS'ta aynı iş `eap` modülünün `tls-config` bölümündedir. Örneklerdeki shared secret ve VPN anahtarı değerleri temsilîdir; üretimde güçlü secret + TLS korumalı dağıtım kullanılır. NPS/FreeRADIUS yapılandırması değiştirilmeden önce yedeklenir (`netsh nps export` / config kopyası) — geri alma bu yedektir.

### 3. VPN Sertifikaları

- **OpenVPN:** `ca`, `cert`, `key` üçlüsü + `remote-cert-tls server` (istemcinin sunucu EKU kontrolü) + `verify-x509-name` (ad eşlemesi). `tls-crypt` kontrol kanalını şifreler; sertifika doğrulamasının yerini tutmaz, ek katmandır.
- **strongSwan (IKEv2/IPsec):** `leftcert`/`leftca` ile sertifika kimliği; EAP-TLS ile kullanıcı kimliği birleştirilebilir. Sertifika süresi dolarsa IKE SA yeniden kurulamaz — tünel "bir anda" düşer (Modül 09 A/D sınıfları).

### 4. Cihaz Enrollment: SCEP/NDES, EST, ACME

| Protokol | Standart | Tipik kullanım | Not |
| :--- | :--- | :--- | :--- |
| SCEP | RFC 8894 | Ağ cihazları, MDM (Intune) | Windows karşılığı **NDES**; challenge password ile yetki |
| EST | RFC 7030 | Modern cihaz/iot enrollment | HTTPS + HTTP kimlik doğrulama; `/est/simpleenroll` |
| ACME | RFC 8555 | Sunucu/web otomasyonu | Modül 17/18; cihazlar için de kullanılabilir |

SCEP eski ama yaygın (network cihazları hâlâ ister); EST daha temiz tasarımdır; yeni projede EST/ACME tercih edilir. NDES, AD CS'e SCEP ucunu ekler: `http://<sunucu>/certsrv/mscep/mscep.dll`.

---

## Çözümlü örnekler

Örnekler `RADIUS01`, `NPS01`, `SUBCA01` rolündeki temsilî makinelerde `/lab/pki/16-network/` dizini varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Modül 04 CA'sı ön kabul edilir. Fiziksel switch/AP gerektiren senaryolar **config + sanal test** düzeyinde anlatılır; sanal AP için `hostapd` seçeneği Örnek 3'tedir.

### Örnek 1: RADIUS Sunucu ve İstemci Sertifikası Üretimi

```bash
cp /lab/pki/04-ca/root-ca/certs/root-ca.crt .
cp /lab/pki/04-ca/inter-ca/certs/inter-ca.crt .
```

Sunucu sertifikası (Modül 04 `server_cert` profili):
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out radius01.key
chmod 600 radius01.key
openssl req -new -key radius01.key -out radius01.csr \
  -subj "/C=TR/O=PKI Lab/CN=radius01.lab.local" \
  -addext "subjectAltName=DNS:radius01.lab.local,DNS:localhost"
openssl ca -config /lab/pki/04-ca/inter-ca/openssl-inter.cnf \
  -extensions server_cert -days 365 -notext -md sha256 -batch \
  -in radius01.csr -out radius01.crt
cat radius01.crt inter-ca.crt > radius01-fullchain.crt
cat root-ca.crt inter-ca.crt > ca-chain.crt   # sunucu tarafı güven dosyası: kök + intermediate
```

İstemci sertifikası (`clientAuth` — profil extfile ile):
```bash
cat > client-ext.cnf <<'EOF'
[client_ext]
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out client01.key
chmod 600 client01.key
openssl req -new -key client01.key -out client01.csr \
  -subj "/C=TR/O=PKI Lab/CN=client01.lab.local" \
  -addext "subjectAltName=DNS:client01.lab.local"
openssl ca -config /lab/pki/04-ca/inter-ca/openssl-inter.cnf \
  -extfile client-ext.cnf -extensions client_ext \
  -days 365 -notext -md sha256 -batch -in client01.csr -out client01.crt
openssl x509 -in client01.crt -noout -ext extendedKeyUsage
```

**Beklenen (Örnek 1):** `radius01.crt` serverAuth; `client01.crt` çıktısında `X509v3 Extended Key Usage: TLS Web Client Authentication`.

### Örnek 2: NPS ile EAP-TLS (NPS01)

`NPS01`'de (AD CS zinciri Modül 06'dan hazır):
1. `nps.msc` → RADIUS Clients: switch/AP (veya test istemcisi) IP + shared secret ile eklenir.
2. Network Policies → yeni politika: koşul NAS Port Type = Wireless/Ethernet; authentication method = **EAP-TLS**; sunucu sertifikası olarak `LabServerAuth`'tan issued, CN/SAN'ı NPS adıyla eşleşen sertifika seçilir.
3. İstemci tarafında kök + intermediate güveni ve `clientAuth` sertifikası (Örnek 1 kalıbı, AD eşlemeli) bulunmalıdır.
4. Doğrulama: Olay Görüntüleyici → Security: **6272** (erişim verildi) / **6273** (reddedildi, reason code ile).

Yedek ve geri alma:
```powershell
netsh nps export filename="C:\lab\pki\16-network\nps-yedek.xml" exportPSK=YES
# Geri alma: netsh nps import filename="...\nps-yedek.xml"
```

### Örnek 3: FreeRADIUS + eapol_test

```bash
command -v radiusd || sudo apt-get install -y freeradius   # Debian: /etc/freeradius/3.0/
```

`mods-available/eap` içinde `tls-config` bölümü şöyle düzenlenir:
```text
tls-config tls-common {
    private_key_file = /lab/pki/16-network/radius01.key
    certificate_file = /lab/pki/16-network/radius01-fullchain.crt
    ca_file          = /lab/pki/16-network/ca-chain.crt
}
```
> **Neden `ca-chain.crt`:** İstemci sertifikasını Intermediate imzaladı ve istemci yalnızca kendi yaprağını gönderir. Doğrulayan taraf (RADIUS/VPN sunucusu) güven dosyasında yalnız kök tutarsa zinciri kuramaz ve `error 20` alır (Modül 09 C sınıfı). İstemci ise sunucunun gönderdiği fullchain sayesinde yalnızca köke ihtiyaç duyar.

`clients.conf` içinde test istemcisi:
```text
client localhost {
    ipaddr = 127.0.0.1
    secret = testing123
}
```

`eapol_test` (wpa_supplicant/hostapd projesinin aracı) için config:
```text
network={
    ssid="lab-test"
    key_mgmt=WPA-EAP
    eap=TLS
    identity="client01.lab.local"
    ca_cert="/lab/pki/16-network/root-ca.crt"
    client_cert="/lab/pki/16-network/client01.crt"
    private_key="/lab/pki/16-network/client01.key"
}
```

> **Ortam notu:** `eapol_test` Debian'da ayrı paket olarak bulunmayabilir; gerekirse wpa_supplicant kaynağından `CONFIG_EAPOL_TEST=y` ile derlenir (hostapd belgeleri). Paketin bulunabilirliği hedef dağıtımda kontrol edilir.

```bash
sudo systemctl stop freeradius 2>/dev/null; sudo radiusd -X &   # debug mod, ön plan log
eapol_test -c eapol_test.conf -s testing123 -a 127.0.0.1
```

**Beklenen (Örnek 3):** `eapol_test` çıktısı `SUCCESS` ile biter; `radiusd -X` logunda `Login OK` ve istemci CN'i görünür. Sanal AP istenirse `hostapd` ile aynı CA sertifikaları kullanılır (config düzeyi, fiziksel AP gerekmez).

### Örnek 4: OpenVPN Sertifika Modu (config düzeyi)

Sunucu tarafı (VPN01):
```text
ca   /lab/pki/16-network/ca-chain.crt
cert /lab/pki/16-network/radius01-fullchain.crt   # ayrı VPN sertifikası önerilir
key  /lab/pki/16-network/radius01.key
remote-cert-tls client
```
İstemci tarafı:
```text
ca   root-ca.crt
cert client01.crt
key  client01.key
remote-cert-tls server
verify-x509-name radius01.lab.local name
```

Doğrulama (canlı tünel kurmadan):
```bash
openssl verify -CAfile root-ca.crt -untrusted inter-ca.crt client01.crt
openssl x509 -in radius01.crt -noout -ext extendedKeyUsage   # serverAuth
```

**Beklenen (Örnek 4):** `client01.crt: OK`; `remote-cert-tls` karşı tarafın EKU'sunu, `verify-x509-name` adını zorunlu kılar — ikisi Modül 09 B/E kontrollerinin VPN karşılığıdır.

### Örnek 5: NDES/SCEP Ucu ve EST Karşılaştırması (SUBCA01)

NDES rolü: üretimde CA'dan **ayrı bir sunucuya** kurulması önerilir (Intune SCEP senaryosunda CA ile aynı sunucuya kurulamaz); örnekte sadelik için `SUBCA01` varsayılır. NDES ayrıca özel bir servis hesabı ve SCEP şablon eşlemesi ister, ucu HTTPS arkasına alınır:
```powershell
Install-WindowsFeature ADCS-Device-Enrollment -IncludeManagementTools
```
Kurulum sihirbazı CA'yı ve challenge politikasını sorar. Uç doğrulama:
```powershell
Invoke-WebRequest "http://subca01.lab.local/certsrv/mscep/mscep.dll?op=GetCACert" -UseBasicParsing |
  Select-Object StatusCode
```

**Beklenen (Örnek 5):** `200` — SCEP ucu CA sertifikasını döndürür. Cihaz challenge password'ü `/certsrv/mscep_admin` sayfasından alınır; tek kullanımlık/süreli politika üretimde zorunludur.

EST tarafı: RFC 7030 uçları (`/est/ca`, `/est/simpleenroll`) step-ca gibi sunucularda bulunur — Modül 17/18'de ele alınır. Yeni cihaz projelerinde SCEP yerine EST/ACME tercih gerekçesi Kavram §4 tablosunda karşılaştırılabilir.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** serverAuth/clientAuth EKU doğrulamaları.
2. **Örnek 2:** NPS 6272 olayı (başarılı 802.1X); olay yoksa config checklist'i.
3. **Örnek 3:** `eapol_test` `SUCCESS` + `radiusd -X` `Login OK`.
4. **Örnek 4:** `client01.crt: OK` + EKU satırları.
5. **Örnek 5:** SCEP `GetCACert` → `200`.

---

## Sık hatalar

- **RADIUS sunucu sertifikasında ad eşleşmemesi:** İstemci `radius01.lab.local`'a bağlanırken sertifika CN/SAN'ı farklıysa EAP-TLS düşer (B sınıfı); NPS'te politika sertifikası elle seçilir, yanlış seçim sessiz kalabilir.
- **İstemci sertifikasında serverAuth EKU:** 802.1X istemcisi `clientAuth` taşımalıdır; Modül 11'deki EKU kuralının ağ karşılığı.
- **Intermediate'i RADIUS'a vermemek:** `certificate_file` fullchain olmalı; leaf-only config istemcide error 20 üretir (Modül 15 eksik zincir notuyla aynı kök neden).
- **Zayıf AD eşlemesi:** UPN/SAN eşlemesi KB5014754 strong kurallarına uymuyorsa NPS reddeder; registry workaround'u 9 Eylül 2025'ten beri desteklenmez (Modül 13).
- **NDES challenge'ı süresiz bırakmak:** Tek kullanımlık/süreli challenge politikası kurulmazsa SCEP ucu yetkisiz issuance'a açılır.
- **VPN sertifikasını yenilemeden tüneli sürdürmek:** Süre bitince IKE SA düşer; envanter + uyarı (Modül 18) VPN için de zorunludur.

Ağ katmanı bu modülle tamamlanır: sertifikalar yalnız servisleri değil, **ağa erişimi** de kontrol eder. Modül 17'de (Modern Protokoller — SSH Sertifikaları, ACME, step-ca) manuel yenileme döngüsünün yerini otomasyon ve kısa ömürlü sertifikalar alır.

---

## Kaynaklar

- RFC 5216 — *The EAP-TLS Authentication Protocol*: `https://www.rfc-editor.org/rfc/rfc5216`
- RFC 9190 — *EAP-TLS 1.3*: `https://www.rfc-editor.org/rfc/rfc9190`
- RFC 8894 — *Simple Certificate Enrolment Protocol (SCEP)*: `https://www.rfc-editor.org/rfc/rfc8894`
- RFC 7030 — *Enrollment over Secure Transport (EST)*: `https://www.rfc-editor.org/rfc/rfc7030`
- Microsoft Learn — *Network Policy Server (NPS)*: `https://learn.microsoft.com/en-us/windows-server/networking/technologies/nps/nps-top`
- FreeRADIUS — *EAP module / TLS configuration*: `https://www.freeradius.org/documentation/`
- hostapd / wpa_supplicant — *eapol_test*: `https://w1.fi/wpa_supplicant/`
- OpenVPN — *HOWTO / reference manual*: `https://openvpn.net/community-docs/`
- strongSwan — *IKEv2 certificate configuration*: `https://docs.strongswan.org/`
