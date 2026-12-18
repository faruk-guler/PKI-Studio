# Modül 00: Başlangıç ve Kullanım Kılavuzu

## Bu Set Nedir?

PKI Studio; anahtar çifti ve X.509 sertifika kavramlarından başlayıp OpenSSL ile CA kurulumuna, Windows `certutil` ve AD CS tarafına, servis sertifikalarına (TLS, RDP, WinRM, VPN, 802.1X), otomasyona ve kriz yönetimine uzanan, bir sistem ve ağ yöneticisinin sertifika ve PKI işlerinde yaptığı her şeyi öğreten bir öğrenme setidir.

Set boyunca iki araç ailesinin sözdizimi referans alınır:
- **OpenSSL 3.x (Linux/WSL):** Kavramlar, format dönüşümleri, CSR akışı, Root + Intermediate CA kurulumu.
- **Windows (certutil, certreq, AD CS, PowerShell):** Kurumsal sertifika depoları, iki katmanlı CA, servis binding'leri ve yaşam döngüsü operasyonları.

> **Nasıl çalışılır:** Modüllerdeki komutları test ortamında kendin çalıştırıp `Beklenen:` çıktıyla karşılaştırarak ilerle. Örneklerdeki `/lab/pki/...` ve `C:\lab\pki\...` yolları, `lab.local` adları ve `PKI Lab` kuruluş adı temsilîdir. Amaç komut ezberlemek değil; sertifika işini anlayıp kendi başına yapabilmek ve bir sorunla karşılaştığında belirtiden nedeni bulabilmektir.

## Kimler İçin?

- TLS/HTTPS kullanan ama sertifika tarafının nasıl işlediğini bilmeyen sistem yöneticileri,
- Kurum içi CA (AD CS veya OpenSSL) kurması ya da mevcut sertifikaları yenilemesi gereken altyapı yöneticileri,
- Sertifika süresi dolma, zincir doğrulama ve CRL erişim sorunlarını teşhis etmek isteyenler.

Ön koşul olarak PKI bilgisi gerekmez; temel Linux ve Windows komut satırı aşinalığı örnekleri izlemeyi kolaylaştırır. Kavramlar Modül 01'de sıfırdan ele alınır.

## Çalışma Döngüsü

Her modül aynı yapıyı izler:

1. **Giriş:** Modülün ne olduğu, ne zaman açılacağı, sık geçen terimler ve önkoşul. Bir konuya bakacaksan buradan başla.
2. **Hedef ve Kavram:** Ne öğreneceğin; konunun zihinsel modeli, tablolar ve karar ölçütleri.
3. **Çözümlü örnek:** Komut + beklenen çıktı. "Tahmin et" kutularında cevabını önce kendin yaz, sonra örneğin beklenen çıktısıyla karşılaştır.
4. **Beklenen çıktı, Sık hatalar, Kaynaklar:** Örneklerin özeti, en yaygın yanlışlar ve doğru kalıplar, ek okuma.

Çıktı yorumlama takıldığında Modül 09'un teşhis ağacına dönülür; terimler için Terminoloji.md referanstır.

## Çalışma Sırası

Modüller numaralı sırayla öğrenilecek şekilde yazılmıştır:

- **01–04 (kavram + OpenSSL):** Anahtar/sertifika, formatlar, CSR, CA hiyerarşisi. Modül 02, Modül 01'in örnek dosyalarını kullanır; Modül 04'ün CA'sı sonraki birçok modülün girdisidir.
- **05–08 (Windows kurumsal taraf):** Depolar, iki katmanlı AD CS, servis yenileme, izleme/güvenlik. Modül 05'in depo/PFX bilgisi 06–07'nin temelidir.
- **09 (teşhis):** Belirtiden nedene karar ağacı; önceki modüllerin doğrulama komutlarını birleştirir.
- **10–13 (ekosistem + yönetim):** Public PKI, TLS/mTLS/OCSP, CA yönetişimi, AD CS yaşam döngüsü.
- **14–16 (servisler + ağ):** Windows servisleri, Linux servisleri/güven deposu, 802.1X/VPN/cihaz enrollment.
- **17–18 (modern + otomasyon):** SSH sertifikaları, ACME, step-ca, certbot ve yenileme döngüsü.
- **19–20 (kriz + ileri konular):** İhlal/iptal/rotasyon runbook'u ve karar düzeyinde ileri konular.
- **21–25 (tamamlayıcı):** Public sertifika alma, ECC anahtarlar, ürün bazlı sertifika (Exchange/SQL/ADFS/RDS), envanter ve süre izleme, demo ve test ortamları (self-signed, mini CA, güven deposu).

## Güvenlik Kuralları

Komutlar gerçek bir ortamda çalıştırılırsa bu kurallar bağlayıcıdır:

- Test CA sertifikaları üretim sunucularının veya günlük çalışma makinesinin **Trusted Root** deposuna eklenmez; eklendiyse işlem sonunda kaldırılır.
- Gerçek üretim verisi, kurum adı veya parola kullanılmaz; örnek kimlikler `lab.local` ve `PKI Lab` üzerine kuruludur.
- Private key dosyaları sunucu dışına çıkarılmaz; `chmod 600` ile korunur. Paylaşılan dosya `.crt`, `.pub` veya parola korumalı `.pfx`'tir.
- Parolalar komut satırına yazılmaz; aracın etkileşimli sormasına izin verilir. Üretimde private key dışa aktarırken `-noenc` kullanılmaz.
- Riskli işlemler (CA yenileme, iptal, binding değişikliği) gerçek ortamda yedek/snapshot + geri alma planı olmadan uygulanmaz; modül içi risk ve geri alma notları bu işler içindir.

## Sık Karışıklıklar (okurken)

- **OpenSSL sürümü:** Örnekler 3.x sözdizimidir. `-addext` 1.1.1 ve sonrasında vardır (1.0.2'de yoktur); `-noenc` yalnızca 3.x'te bulunur, 1.x'te karşılığı `-nodes`'dır.
- **PEM/DER/PFX ayrımı:** Uzantı değil içerik belirleyicidir; Modül 02'nin dönüşüm tabloları referanstır.
- **CN vs SAN:** Modern istemciler adı SAN'dan doğrular; yalnız CN yeterli değildir (Modül 01/03).
- **Root offline ilkesi:** İki katmanlı hiyerarşide kök anahtarın offline tutulma gerekçesi Modül 04/06/12'de tekrar ele alınır.

---

Başlangıç noktası **Modül 01: Anahtar Çifti ve Sertifika Kavramı**'dır: anahtar çifti üretimi, dijital imza doğrulaması ve bir X.509 sertifikasının alanları çözümlü örneklerle incelenir.
