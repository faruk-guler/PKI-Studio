# Modül 24: Sertifika Envanteri ve Süre İzleme

## Giriş

Sertifikaların **envanterini çıkarmayı ve süre izlemeyi** anlatır: nerede ne olduğunu bulma, süre dolmadan uyarma ve CRL süresi takibi.

**Ne zaman bu modüle gelirsin:**
- Kaç sertifikan olduğunu ve kimin sorumlu olduğunu bilmiyorsan,
- Süre dolmasından kaynaklı kesintileri önlemek istiyorsan.

**Bu modülde sık geçen terimler:**

| Terim | Ne demek |
| :--- | :--- |
| **Envanter** | Her sertifikanın adı, yeri, CA'sı, bitiş tarihi ve sahibi |
| **Tarayıcı (scanner)** | Ağdaki TLS portlarına bağlanıp sertifikayı okuyan betik |
| **`-checkend`** | OpenSSL'in süre kontrolü; bağlantı hatasında da `1` döner |
| **CT log** | Public sertifikaların herkese açık kaydı; beklenmeyen sertifikayı yakalar |
| **blackbox_exporter** | Prometheus'un uzaktan TLS kontrolü yapan bileşeni |
| **`nextUpdate`** | CRL'in geçerliliğinin bittiği an |

**Önkoşul:** Modül 08 ve 09.

---

## Hedef

Bu modülün sonunda:
- Ortamdaki sertifikaları hangi kaynaklardan (ağ taraması, Windows depoları, CA veritabanı, CT logları) bulacağını ve her kaynağın kör noktasını,
- Envanterde hangi alanların tutulması gerektiğini (özellikle **sahip**),
- Uyarı eşiklerini sertifika ömrüne göre nasıl seçeceğini,
- Bash ve PowerShell ile TLS sertifika tarayıcısı yazmayı ve `openssl x509 -checkend` çıkış kodunun tuzağını,
- Prometheus blackbox_exporter ile süre uyarısı kurmayı

öğrenmiş olacaksın.

> **Doğrulama durumu:** Bash tarayıcısı (`certscan.sh`), PowerShell tarayıcısı ve `-checkend` çıkış kodu davranışı OpenSSL 3.5.5 ile denendi. `certutil -view`, Prometheus ve CT servisleri örnekleri **referanstır, denenmemiştir.**

---

## Kavram

### 1. Envanter Olmadan İzleme Olmaz

Süre dolması kaynaklı kesintilerin ortak nedeni "sertifikanın var olduğunu bilmemek"tir. Önce bul, sonra izle.

| Kaynak | Ne bulur | Kör noktası |
| :--- | :--- | :--- |
| **Ağ taraması** (TLS el sıkışma) | Dışarıdan görünen sertifikayı | Bilmediğin host/port; SNI gerektiren siteler; ağ dışı hizmetler |
| **Windows depoları** (`Cert:\LocalMachine\My`) | Makineye kurulu sertifikalar | Ağ taramasında görünmeyen istemci/kod imzalama sertifikaları; erişilemeyen makineler |
| **CA veritabanı** (AD CS `certutil -view`) | Kendi CA'nın verdiği tüm sertifikalar | Başka CA'dan ve public CA'dan alınanlar |
| **CT logları** (crt.sh, Cert Spotter) | Public CA'dan **adına** verilmiş her sertifika | Özel CA, iç adlar |
| **ACME/otomasyon yapılandırması** (`certbot certificates`, win-acme) | Otomatik yenilenen sertifikalar | Elle kurulanlar |

Tek kaynak yetmez; ağ taraması + CT logu birlikte "bilinmeyen" sertifikaları, CA veritabanı + depo taraması "kendi" sertifikaları yakalar.

### 2. Envanter Alanları

En az şu sütunlar tutulur (tablo, e-tablo veya CMDB):

| Alan | Neden |
| :--- | :--- |
| Ad / SAN listesi | Hangi hizmet |
| Host, port, ürün | Nerede bağlı (Modül 23) |
| İhraççı (CA) | Hangi güven zinciri; CA değişikliği etkisi |
| Bitiş tarihi | İzleme temeli |
| Anahtar tipi / boyut | RSA/ECC politikası (Modül 22) |
| Yenileme yöntemi | Otomatik (ACME/autoenrollment) / elle |
| **Sahip (kişi/ekip)** | Uyarıyı kim alacak; en sık eksik alan |

> **Sahipsiz sertifika = bir gün kesinti.** Sahibi olmayan satır, ilk işte sahibi bulunacak bir iştir.

### 3. Uyarı Eşikleri Ömre Göre Seçilir

Sabit "30 gün kala uyar" kısa ömürlü sertifikalarda hep uyarı verir. Eşiği **ömrün oranı** olarak düşün:

| Sertifika ömrü | Önerilen uyarı | Not |
| :--- | :--- | :--- |
| 1 yıl ve üstü (iç CA, kök/ara CA) | 90 / 60 / 30 / 14 gün | Kök/ara CA için erken ve çok uyar (Modül 13) |
| 90 gün (Let's Encrypt) | 30 / 14 / 7 | Otomatik yenileme 30 günde olmalı; 14'te hâlâ uyarı = yenileme bozuk |
| 47 gün (CA/B Forum 2029 sonrası) | 14 / 7 / 3 | Elle yenileme pratik değil; otomasyon şart (Modül 18) |
| 24 saat (step-ca vb. kısa ömür) | Süreyi değil **yenileme başarısını** izle | Süre dolması izlenmez, yenileme işi izlenir |

İki katman iyi çalışır: erken uyarı (bilgi, e-posta) ve son uyarı (sayfa/acil çağrı).

---

## Çözümlü örnekler

Örnekler Linux/Git Bash'te `~/pki-izleme/` ve Windows'ta `C:\lab\pki\24-izleme\` dizinlerini varsayar.

### Örnek 1: Bash ile TLS Tarayıcı (`certscan.sh`)

`hosts.txt` (satır başına `host:port`, port yoksa 443, `#` yorum):
```text
example.com:443
mail.example.com:465
# iç hizmet
intranet.lab.local
```

`certscan.sh`:
```bash
#!/usr/bin/env bash
# Kullanim: ./certscan.sh hosts.txt   (WARN=14 ./certscan.sh hosts.txt)
WARN=${WARN:-30}
printf 'host,port,cn,issuer_cn,not_after,days_left,status\n'
while IFS=: read -r host port; do
  [[ -z "$host" || "$host" == \#* ]] && continue
  port=${port:-443}
  pem=$(timeout 10 openssl s_client -connect "$host:$port" -servername "$host" </dev/null 2>/dev/null | openssl x509 2>/dev/null)
  if [[ -z "$pem" ]]; then
    printf '%s,%s,,,,,UNREACHABLE\n' "$host" "$port"; continue
  fi
  cn=$(openssl x509 -noout -subject -nameopt RFC2253 <<<"$pem" | sed -E 's/.*CN=([^,]+).*/\1/')
  icn=$(openssl x509 -noout -issuer -nameopt RFC2253 <<<"$pem" | sed -E 's/.*CN=([^,]+).*/\1/')
  end=$(openssl x509 -noout -enddate <<<"$pem" | cut -d= -f2)
  days=$(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 ))
  status=OK
  (( days < WARN )) && status=WARN
  (( days < 0 )) && status=EXPIRED
  openssl x509 -noout -checkhost "$host" <<<"$pem" | grep -q "does match" || status="$status+NAME_MISMATCH"
  printf '%s,%s,%s,%s,%s,%s,%s\n' "$host" "$port" "$cn" "$icn" "$(date -d "$end" +%F)" "$days" "$status"
done < "$1"
```

Çalıştır:
```bash
chmod +x certscan.sh
./certscan.sh hosts.txt
WARN=14 ./certscan.sh hosts.txt > rapor.csv
```

Satır başına durum: `OK`, `WARN` (eşiğin altı), `EXPIRED`, `UNREACHABLE` (bağlanılamadı veya sertifika okunamadı), `NAME_MISMATCH` (sertifika bu hostname'i kapsamıyor; diğer durumla `+` ile birleşir).

> `date -d` **GNU date** özelliğidir (Linux, Git Bash). macOS/BSD'de `date -j -f` gerekir. `-servername` ile SNI gönderilir; **IP ile taramak varsayılan sertifikayı gösterir** (Sık hatalar).

### Örnek 2: PowerShell ile TLS Tarayıcı

```powershell
function Get-TlsCertificate {
    param([string]$HostName, [int]$Port = 443, [int]$WarnDays = 30)
    $client = New-Object System.Net.Sockets.TcpClient
    try {
        $iar = $client.BeginConnect($HostName, $Port, $null, $null)
        if (-not $iar.AsyncWaitHandle.WaitOne(10000)) { throw "timeout" }
        $client.EndConnect($iar)
        # Doğrulamayı bilerek kapatıyoruz: amaç sertifikayı OKUMAK, güvenmek değil
        $ssl = New-Object System.Net.Security.SslStream($client.GetStream(), $false, { $true })
        $ssl.AuthenticateAsClient($HostName)
        $c = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2($ssl.RemoteCertificate)
        $days = [int]($c.NotAfter - (Get-Date)).TotalDays
        $status = if ($days -lt 0) { 'EXPIRED' } elseif ($days -lt $WarnDays) { 'WARN' } else { 'OK' }
        [pscustomobject]@{ Host=$HostName; Port=$Port; Subject=$c.Subject; Issuer=$c.Issuer; NotAfter=$c.NotAfter; DaysLeft=$days; Status=$status }
    } catch {
        [pscustomobject]@{ Host=$HostName; Port=$Port; Subject=''; Issuer=''; NotAfter=$null; DaysLeft=$null; Status='UNREACHABLE' }
    } finally { $client.Close() }
}

$sonuc = foreach ($h in 'example.com','intranet.lab.local') { Get-TlsCertificate -HostName $h }
$sonuc | Format-Table -AutoSize
$sonuc | Export-Csv C:\lab\pki\24-izleme\rapor.csv -NoTypeInformation -Encoding utf8
```

Not: `foreach` ifadesini doğrudan `|` ile boruya bağlayamazsın; önce `$sonuc = foreach ...` ile topla.

**Birden çok Windows makinenin deposunu tara** (WinRM açık ve yetkin olmalı):
```powershell
$sunucular = 'srv01','srv02'
Invoke-Command -ComputerName $sunucular -ScriptBlock {
    Get-ChildItem Cert:\LocalMachine\My | Select-Object @{n='Host';e={$env:COMPUTERNAME}}, Subject, Thumbprint, NotAfter,
        @{n='DaysLeft';e={[int]($_.NotAfter - (Get-Date)).TotalDays}}
} | Where-Object DaysLeft -lt 60 | Sort-Object DaysLeft
```

### Örnek 3: AD CS Veritabanından Süresi Yaklaşanlar

CA sunucusunda, verilmiş ve yakında dolacak sertifikalar:
```powershell
certutil -view -restrict "Disposition=20,NotAfter<=now+30:00:00,NotAfter>now" -out "RequestID,CommonName,NotAfter,CertificateTemplate" csv
```
`Disposition=20` "verilmiş" demektir. `now+30:00:00` ifadesi "şu andan 30 gün sonrası" anlamındadır; tarih ve ondalık ayırıcı sözdizimi bölgesel ayara göre değişebilir, hata alırsan `certutil -view -?` ve tarih biçimini kontrol et. Bu komut **denenmemiştir**.

Bu liste kendi CA'nın sertifikalarını verir; yenilemesi şablon/autoenrollment (Modül 13) ile otomatik olmalıdır. Yenilenmemiş çıkanlar bozuk autoenrollment'ın işaretidir.

### Örnek 4: Prometheus blackbox_exporter ile Süre Uyarısı

Blackbox modülü (`blackbox.yml`):
```yaml
modules:
  tls_connect:
    prober: tcp
    tcp:
      tls: true
```

Prometheus hedefleri (`prometheus.yml`):
```yaml
scrape_configs:
  - job_name: tls-expiry
    metrics_path: /probe
    params:
      module: [tls_connect]
    static_configs:
      - targets: ['example.com:443', 'mail.example.com:465']
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

Uyarı kuralı (14 günden az kaldıysa):
```yaml
groups:
  - name: sertifika
    rules:
      - alert: SertifikaYakindaDoluyor
        expr: probe_ssl_earliest_cert_expiry - time() < 86400 * 14
        for: 1h
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.instance }} sertifikasi 14 gunden az kaldi"
```
`probe_ssl_earliest_cert_expiry` zincirdeki **en erken** bitiş zamanıdır; ara CA'nın bitişi de yakalanır (yaprak sağlam görünse bile). Bu yapılandırma **denenmemiştir**; metrik adı için exporter belgesine bak.

### Örnek 5: CT Logu ile Beklenmeyen Sertifikaları Yakalamak

Alan adın için verilmiş sertifikalara bak:
```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json" | head -c 2000
```
Beklenmeyen bir CA veya bilmediğin bir alt alan adı görürsen: ya bilmediğin bir ekip sertifika aldı ya da biri senin adına sertifika çıkardı (Modül 19). Sürekli izlemek için crt.sh'ı el ile sorgulamak yerine Cert Spotter gibi bir bildirim servisi veya kendi CT izleyicini kullan. `%25` URL'de `%` karakteridir (joker). crt.sh yoğun olabilir ve bazen yanıt vermez; servis bağımlılığı kabul edilmelidir.

### Örnek 6: Envanteri Sıfırdan Çıkarmak (Keşif)

`hosts.txt` elinde yoksa önce ağda TLS konuşan portları bul. **nmap** kuruluysa (denenmedi):
```bash
nmap -p 443,465,636,993,995,8443,3389 --open --script ssl-cert 10.0.0.0/24 -oG - | grep -E "Ports|Host"
```
Çıktıdaki açık `host:port` çiftlerini `hosts.txt` biçimine çevirip Örnek 1'e ver. nmap yoksa bash ile aynı fikir (yavaş ama bağımlılıksız; yalnızca TCP portunun açık olduğunu gösterir, TLS konuştuğunu değil):
```bash
for ip in 10.0.0.{1..254}; do
  for p in 443 8443 636; do
    timeout 1 bash -c "</dev/tcp/$ip/$p" 2>/dev/null && echo "$ip:$p"
  done
done > hosts.txt
```
**Dikkat:** Ağ taramasını yalnızca yetkin olduğun ağda ve izinle yap; güvenlik duvarı/IDS uyarı üretebilir. IP ile taranan host'ta SNI olmadığı için varsayılan sertifika gelir (Sık hatalar); adı bildiğin hostlar için DNS adıyla tara. Keşfi periyodik tekrarla; yeni çıkan hostlar "bilinmeyen sertifika" sinyalidir.

### Örnek 7: Zamanlama ve Bildirim

Betik tek başına bir izleme değildir; düzenli çalışıp sonucu birine ulaştırmalıdır.

**Linux (cron + e-posta)**, her sabah 07:00, yalnız sorunlu satırları gönder:
```bash
# crontab -e
0 7 * * * /opt/pki/certscan.sh /opt/pki/hosts.txt | grep -v ',OK$' | grep -v '^host,' | mail -s "Sertifika uyarilari" ekip@example.com
```
`grep -v ',OK$'` yalnızca sorunlu satırları bırakır; boş çıktıda `mail` göndermez (`mailx` sürümüne göre `-E` seçeneği gerekebilir). Sistemde `mail` yoksa webhook kullan:
```bash
sorun=$(./certscan.sh hosts.txt | grep -v ',OK$' | grep -v '^host,')
[ -n "$sorun" ] && curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"text\": \"Sertifika uyarilari:\n$sorun\"}" "$WEBHOOK_URL"
```
`$WEBHOOK_URL` Teams/Slack gelen webhook adresidir; adresi betiğe düz yazma, ortam değişkeni veya gizli yönetimiyle ver. Bu bölüm **denenmedi**.

**Windows (Görev Zamanlayıcı)**, Örnek 2 betiğini `C:\lab\pki\24-izleme\scan.ps1` olarak kaydet:
```powershell
$a = New-ScheduledTaskAction -Execute powershell.exe -Argument '-NoProfile -File C:\lab\pki\24-izleme\scan.ps1'
$t = New-ScheduledTaskTrigger -Daily -At 7am
Register-ScheduledTask -TaskName 'Sertifika Tarama' -Action $a -Trigger $t -User 'SYSTEM'
```
Betik sonunda sorunlu satır varsa `Send-MailMessage` (artık önerilmiyor, kuruma uygun SMTP/webhook yolunu kullan) veya webhook çağır. **Denenmedi.**

### Örnek 8: CRL Süresini İzle (Sık Unutulan Kesinti Nedeni)

Sertifika sağlam olsa da **CRL'in `nextUpdate` süresi dolarsa** doğrulama kırılır (`certificate revoked/CRL has expired`, Modül 09 D sınıfı). Özellikle çevrimdışı Root'un CRL'i yıllık yenilenir ve unutulur.

```bash
end=$(openssl crl -in inter-ca.crl -noout -nextupdate | cut -d= -f2)
echo "CRL kalan gun: $(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 ))"
```
Bu komut denendi: `nextUpdate=Jan 17 08:40:25 2027 GMT` okundu ve gün hesabı doğru çıktı. CRL DER ise `-inform DER` ekle. Canlı CRL için önce indir (`curl -s http://pki.lab.local/crl/inter-ca.crl -o inter-ca.crl`), sonra aynı komutu uygula.

Windows'ta aynısı:
```powershell
certutil -URL http://pki.lab.local/crl/inter-ca.crl     # CRL URL'i erişilebilir mi (GUI)
certutil -dump inter-ca.crl | Select-String "NextUpdate|ThisUpdate"
```
**Eşik önerisi:** Root CRL için 90/60/30 gün, Issuing CA CRL için (kısa ömürlü) yenileme aralığının yarısına gelmeden uyar. CRL yayın görevi başarısızsa süre dolmadan haber ver (Modül 13 yayın zamanlaması).

### Örnek 9: Envanter Şablonu (CSV)

Başlangıç dosyası; e-tablo veya CMDB'ye de aynı sütunlarla aktarılır:
```csv
ad,san,host,port,urun,issuer,not_after,anahtar,yenileme,sahip,not
www.example.com,"www.example.com,example.com",web01,443,nginx,Let's Encrypt,2027-03-01,ECDSA P-256,ACME (certbot),web-ekibi,
mail.lab.local,"mail.lab.local,autodiscover.lab.local",exch01,443,Exchange,PKI-Lab Issuing CA,2027-06-15,RSA 2048,elle,mesaj-ekibi,SMTP de ayni sertifika
```
Tarayıcı çıktısı (`host,port,cn,issuer_cn,not_after,...`) ile envanteri `host,port` üzerinden eşleştir: tarayıcıda görünen ama envanterde olmayan satır **bilinmeyen sertifikadır**, envanterde olup taramada çıkmayan satır **kaybolmuş/kapanmış hizmettir**; ikisi de kontrol edilir.

---

## Beklenen çıktı (toplu özet)

1. **Örnek 1:** `rapor.csv` başlık satırı ve her host için `OK`/`WARN`/`EXPIRED`/`UNREACHABLE` durumu; ulaşılamayan host `UNREACHABLE` olarak görünür.
2. **Örnek 2:** `Status` sütunlu tablo (`OK`, `WARN`, `UNREACHABLE`); kalan gün sayısı doğru hesaplanır.
3. **Örnek 3:** (Denenmedi) Verilmiş, 30 gün içinde dolacak sertifikaların CSV listesi.
4. **Örnek 4:** (Denenmedi) 14 günden az kalan hedef için `SertifikaYakindaDoluyor` uyarısı.
5. **Örnek 6-7:** (Denenmedi) Keşiften `hosts.txt` listesi; zamanlanmış çalışma sorunlu satırları e-posta/webhook ile iletir.
6. **Örnek 8:** CRL `nextUpdate` okunur ve kalan gün hesaplanır (denendi).
7. **Örnek 9:** Taramada olup envanterde olmayan satırlar bilinmeyen sertifika olarak ayrılır.

---

## Sık hatalar

- **Bağlantı hatasını "süre doluyor" saymak:** `-checkend` çıkış kodu `1` iki anlama gelir; okunamayan girdiyi ayrı yakala (`UNREACHABLE`, Örnek 1).
- **IP ile tarayıp SNI göndermemek:** Sunucu varsayılan sertifikayı döner; sanal host'ların gerçek sertifikası görünmez. Her zaman `-servername` kullan ve host adıyla tara.
- **Yalnızca yaprağı izlemek:** Ara CA süresi dolunca zincir kırılır; blackbox'ın `probe_ssl_earliest_cert_expiry` değeri bunu yakalar, elle taramada zincirdeki tüm sertifikaları kontrol et.
- **Eşiği ömre göre ayarlamamak:** 47 gün ömürlü sertifikada 30 günlük eşik sürekli uyarı verir; ömre oranla eşik seç.
- **Sahip alanını boş bırakmak:** Uyarı kimseye gitmez; "sahipsiz" sertifika listesi düzenli gözden geçirilir.
- **Doğrulamayı kapatan tarayıcıyı güven kararı için kullanmak:** Tarayıcı sertifikayı **okur**; güvenilir olup olmadığına karar vermez. Zincir güveni ayrı doğrulanır (`openssl verify`, Modül 03).
- **GNU `date`'i her yerde varsaymak:** `date -d` macOS/BSD'de çalışmaz; betiği orada çalıştıracaksan uyarla.

Bu modülle set tamamlanır: kendi CA'nı kurup (Modül 04/06), public sertifikayı alıp (Modül 21), ürünlere bağlayıp (Modül 23), sonunda hepsinin süresini **izleyip yenilemeyi unutmayan** bir düzen oluşturmuş olursun.

---

## Kaynaklar

- OpenSSL: `openssl x509` (`-checkend`, `-checkhost`, `-enddate`) ve `openssl s_client` (`-servername`): `https://docs.openssl.org/master/man1/openssl-x509/`
- Prometheus `blackbox_exporter` (TCP probe, `probe_ssl_earliest_cert_expiry`): `https://github.com/prometheus/blackbox_exporter`
- Microsoft Learn — `certutil -view` ve `-restrict`: `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil`
- Certificate Transparency: crt.sh (`https://crt.sh`) ve Cert Spotter (`https://sslmate.com/certspotter/`)
- CA/Browser Forum — Baseline Requirements (kısalan sertifika ömürleri, SC-081v3): `https://cabforum.org/working-groups/server/baseline-requirements/`
