# Terminoloji Sözlüğü (TR-EN)

> **Kullanım notu:** Bu sözlük terimin set içindeki anlamını tek satırda verir. Derinlik ilgili modüldedir; son sütun terimin ayrıntılı anlatıldığı modülü gösterir. Anlatım dili Türkçe, teknik terimler İngilizce bırakılmıştır (set kuralı); bu tablo ikisi arasındaki köprüdür.

## 1. Temeller

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| Anahtar çifti | key pair | Matematiksel bağlı public + private anahtar ikilisi | 01 |
| Özel anahtar | private key | Gizli yarı; imzalama ve çözme; sahibinden çıkmaz | 01 |
| Açık anahtar | public key | Paylaşılan yarı; imza doğrulama ve şifreleme | 01 |
| Simetrik şifreleme | symmetric encryption | Tek anahtarla şifrele/çöz (AES); hızlı, asıl trafik için | 01 |
| Asimetrik şifreleme | asymmetric encryption | Anahtar çiftiyle; el sıkışması kimlik doğrulama ve imza için | 01 |
| Özet / hash | digest / hash | Verinin sabit uzunluklu parmak izi; tek yönlü (SHA-256) | 01 |
| Dijital imza | digital signature | Özetin private key ile işlenmesi; kimlik + bütünlük kanıtı | 01 |
| Sertifika (X.509) | certificate (X.509) | Public key'i kimliğe bağlayan, CA imzalı belge; alanları Subject, Issuer, Validity, uzantılar | 01 |
| Kendinden imzalı | self-signed | Issuer = Subject; dış güven yok; test ve kök kullanımı | 01, 25 |
| Konu / DN | subject / distinguished name | Sertifika sahibinin alanları: CN, O, OU, C | 01 |
| CN | common name | DN içindeki ad alanı; modern istemciler adı SAN'dan doğrular | 01, 03 |
| Veren | issuer | Sertifikayı imzalayan CA'nın adı | 01 |
| SAN | subjectAltName | Sertifikayı geçerli kılan ad/IP listesi; CN tek başına yetmez | 01, 03 |
| Basic Constraints | basicConstraints | Sertifikanın CA olup olmadığını bildirir (`CA:TRUE` / `CA:FALSE`) ve `pathlen` taşır | 01, 04 |
| pathlen | pathlen | Bir CA'nın altında kaç CA katmanı daha olabileceğini sınırlayan değer | 04 |
| Key Usage | key usage | Anahtarın temel amaçları: digitalSignature, keyEncipherment, keyCertSign... | 01 |
| EKU | extendedKeyUsage | Ayrıntılı amaçlar: serverAuth, clientAuth, codeSigning, OCSPSigning... | 01, 04 |
| CSR | certificate signing request | Public key + ad bilgisiyle CA'ya giden talep paketi | 03 |
| PKCS#10 | PKCS#10 | CSR'ın standart biçimi | 03 |
| Geçerlilik | validity | notBefore / notAfter penceresi | 01 |
| Seri numarası | serial number | CA'nın verdiği benzersiz tanımlayıcı; iptal kaydının anahtarı | 01, 04 |
| Parmak izi | thumbprint / fingerprint | Sertifika DER'inin özeti; hızlı kimlik karşılaştırma | 01, 05 |
| Güven zinciri | chain of trust | Leaf → intermediate → root imza yolu | 01, 04 |
| Kök CA | root CA | Güven çapası; kendinden imzalı; depolara dağıtılır | 01, 04 |
| Ara CA | intermediate CA | Kökün imzaladığı CA; günlük sertifikayı genellikle bu basar. Alt katman sertifika basıyorsa o issuing CA'dır; kökü offline tutmayı sağlar | 04 |
| Yaprak sertifika | leaf / end-entity certificate | Sunucu/istemci sertifikası; CA:FALSE | 01, 04 |

## 2. Algoritmalar, Formatlar ve Depolar

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| RSA | RSA | Klasik anahtar algoritması; 2048 bit ≈ 112 bit güvenlik, 3072 ≈ 128 bit; her istemcide çalışır | 22 |
| ECC / ECDSA | elliptic curve cryptography / ECDSA | Küçük anahtarlı, hızlı imzalayan algoritma; yaprakta `keyUsage` yalnız `digitalSignature` | 22 |
| P-256 / P-384 | P-256 / P-384 | Yaygın NIST eğrileri; P-256 = `prime256v1` = `secp256r1` | 22 |
| Ed25519 | Ed25519 | Eğri tabanlı hızlı imza algoritması; SSH için uygun, web sertifikasında kullanılmaz | 17, 22 |
| PEM | PEM | Base64 metin zırh; BEGIN/END başlıklı | 02 |
| DER | DER | İkili kodlama | 02 |
| PKCS#1 / PKCS#8 | PKCS#1 / PKCS#8 | Private key biçimleri: `RSA PRIVATE KEY` (eski, yalnız RSA) / `PRIVATE KEY` (tüm tipler); parolalısı `ENCRYPTED PRIVATE KEY` | 02 |
| PFX / P12 | PKCS#12 | Parolalı konteyner: private key + sertifika + zincir | 02, 05 |
| P7B | PKCS#7 | Sertifika + zincir paketi; private key içermez | 02 |
| JKS / JCEKS | Java KeyStore | Java'ya özgü anahtar/sertifika deposu; PKCS#12 dönüşümü `keytool -importkeystore` | 02, 23 |
| keytool | keytool | Java'nın anahtar/sertifika aracı | 02, 23 |
| Tam zincir | fullchain | Leaf + intermediate birleşik PEM; sunucu bunu sunar | 04, 15 |
| Ara zincir | intermediate chain | Yaprağı imzalayan ara CA sertifikaları; sunucuda yaprakla birlikte sunulur | 21 |
| Güven deposu | trust store | OS/uygulamanın güvendiği kökler listesi; tarayıcı ve Java ayrı depo kullanabilir | 15, 25 |
| Güven çapası | trust anchor | Depoya konan kök sertifika | 15 |
| Depo tazeleme | update-ca-certificates / update-ca-trust | Debian/RHEL sistem güven bundle'ını yenileme komutları | 15 |
| LocalMachine / CurrentUser | LocalMachine / CurrentUser | Windows sertifika deposunun makine / kullanıcı kapsamı; servisler yalnız LocalMachine'e bakar | 05 |
| certutil / certreq | certutil / certreq | Windows yerleşik sertifika araçları: inceleme, doğrulama, depo / CSR üretme ve kabul | 05 |
| CNG / KSP | CNG / key storage provider | Windows'un ECC destekleyen anahtar depolama altyapısı | 22 |
| SECLEVEL | security level | OpenSSL güvenlik seviyesi; 2 = 2048 bit altı RSA ve zayıf algoritmalar reddedilir | 15 |
| DH parametresi | DH parameters | `ssl_dhparam`; yalnız TLS 1.2 ve altı için, TLS 1.3 gerek duymaz | 15 |

## 3. TLS ve İptal

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| El sıkışması | handshake | TLS pazarlığı: sürüm, cipher, sertifika, anahtar uzlaşması | 11 |
| SNI | server name indication | İstemcinin hedef adını el sıkışmada göndermesi; tek IP'de çok sertifika | 11, 24 |
| mTLS | mutual TLS | İki tarafın da sertifika sunup doğrulanması | 11 |
| Cipher suite | cipher suite | El sıkışması + trafik algoritma kümesi | 11 |
| İptal | revocation | Süresi dolmadan sertifikayı geçersiz kılma | 04, 19 |
| CRL | certificate revocation list | CA imzalı iptal edilmiş seri listesi | 04, 19 |
| OCSP | online certificate status protocol | Seri bazlı anlık durum sorgusu | 11 |
| Stapling | OCSP stapling | Sunucunun taze OCSP yanıtını el sıkışmada sunması | 11 |
| Must-staple | OCSP must-staple | Sertifikada stapling'i zorunlu kılan uzantı | 11 |
| AIA | authority information access | Üst CA sertifikası + OCSP URL uzantısı | 04, 06 |
| CDP | CRL distribution point | CRL indirme URL uzantısı | 04, 06 |
| CT / SCT | certificate transparency / signed certificate timestamp | Herkese açık basım kaydı ve imzalı makbuzu | 10 |
| CAA | certification authority authorization | DNS'te "bu domaine kim basabilir" ilanı | 10, 21 |
| DV / OV / EV | domain / organization / extended validation | CA'nın kimlik doğrulama düzeyleri | 10, 21 |
| Wildcard | wildcard certificate | `*.example.com`; yalnız tek seviye alt adı kapsar, apex'i (`example.com`) kapsamaz | 21 |
| Alan doğrulama | domain validation | Alan sahipliğini HTTP, DNS veya e-posta ile kanıtlama | 21 |
| Root program | root program | Microsoft, Apple, Mozilla, Google'ın güvendiği CA kök listeleri | 10 |
| CA/B Forum, BR | CA/Browser Forum, Baseline Requirements | Public CA'ların uyması gereken kurallar topluluğu ve kuralları | 10 |
| SC-081v3 | SC-081v3 | Public sertifika ömrünü kademeli kısaltan karar: 200 gün (15 Mart 2026), 100 gün (2027), 47 gün (2029) | 10 |
| Yanlış basım | misissuance | Domain sahibinin haberi olmadan basılmış sertifika | 10 |
| İç ad yasağı | reserved / internal names | BR kuralı: `.local` gibi iç adlar ve özel IP'ler için public sertifika basılmaz | 10 |

## 4. CA Operasyonu ve AD CS

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| Standalone Root CA | standalone root CA | AD'ye bağlı olmayan, çevrimdışı tutulan kök CA | 06 |
| Enterprise Subordinate CA | enterprise subordinate (issuing) CA | AD'ye bağlı, şablonla ve otomatik sertifika basan alt CA | 06 |
| Enterprise Root CA | enterprise root CA | Domain üyesi, çevrimiçi, kendini imzalayan kök; kök çevrimdışı tutulamadığı için üretimde önerilmez | 06 |
| Standalone Subordinate CA | standalone subordinate CA | AD'ye bağlı olmayan alt CA; şablon ve autoenrollment kullanmaz | 06 |
| Mini CA | mini CA | Demo için kurulan tek kademeli küçük CA; kök bir kez güvendirilir | 25 |
| Basım | issuance | CA'nın CSR'yi imzalayıp sertifikaya çevirmesi | 04, 06 |
| Yenileme | renewal | Süresi dolmadan yeni sertifika; yeni anahtarla önerilir | 13, 18 |
| Reissue | reissue | İptal edilen anahtar yerine yeni anahtarla yeniden sertifika basma | 19 |
| Şablon | template | AD CS sertifika profili: EKU, izinler, enrollment kuralları | 06 |
| Autoenrollment | autoenrollment | GPO ile otomatik sertifika alma/yenileme | 06 |
| GPO | group policy object | AD politika dağıtım nesnesi | 06 |
| CAPolicy.inf | CAPolicy.inf | CA kurulum parametrelerini tanımlayan dosya | 06 |
| ReuseKeys | ReuseKeys | CA sertifikası yenilenirken aynı anahtar çiftinin kullanılması | 13 |
| KRA / key archival | key recovery agent / key archival | Kullanıcı özel anahtarının CA'da saklanıp gerektiğinde kurtarılması | 13 |
| KB5014754 / güçlü eşleme | KB5014754 / strong mapping | Sertifika ile AD hesabı eşlemesini sıkılaştıran güncelleme; SID uzantısı veya açık eşleme (`altSecurityIdentities`) ister | 13 |
| CRL süresi | CRL lifetime / nextUpdate | CRL geçerlilik penceresi; bayat CRL = iptal kontrolü düşer | 08, 24 |
| Ceremony | key ceremony | Kök anahtar üretiminin tanıklı, kayıtlı prosedürü | 12 |
| CP / CPS | certificate policy / certification practice statement | Sertifikaların hangi kurallarla basıldığı / CA'nın bunu pratikte nasıl uyguladığı (RFC 3647 iskeleti) | 12 |
| Görevler ayrılığı | separation of duties | Aynı kişinin hem isteyip hem onaylayamaması ilkesi | 12 |
| HSM | hardware security module | Private key'in dışarı çıkmadığı donanım | 20 |
| PKCS#11 | PKCS#11 | HSM/token erişim standardı API | 20 |
| SoftHSM | SoftHSM2 | Yazılımdan HSM taklidi; deneme amaçlı | 20 |
| ESC sınıfları | ESC classes | AD CS yanlış yapılandırma sınıfları | 08 |
| LOLBin | living off the land binary | Sistemde zaten var olan ve saldırganların kötüye kullandığı araç (örn. `certutil.exe`) | 08 |
| AuditFilter | AuditFilter | CA'nın hangi olayları denetim günlüğüne yazacağını belirleyen ayar | 08 |
| VMCA | VMware Certificate Authority | vCenter'ın yerleşik CA'sı; ESXi host sertifikasının varsayılan imzalayanı | 07 |
| Machine SSL | Machine SSL certificate | vCenter'ın 443/TCP sunucu sertifikası; VECS'te `MACHINE_SSL_CERT` | 07 |
| VECS | VMware Endpoint Certificate Store | vCenter'ın sertifika deposu; `vecs-cli` ile yönetilir | 07 |

## 5. Servisler ve Ağ

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| Binding | binding | Sertifika + anahtarı servise bağlama (IIS sitesi, RDP listener...) | 07, 14, 23 |
| Listener | listener | Servisin dinleme uç noktası (WinRM HTTPS, RDP-Tcp) | 14 |
| LDAPS | LDAP over TLS | 636/TCP'de TLS'li LDAP | 07 |
| WinRM HTTPS | WinRM over HTTPS | 5986/TCP'de TLS'li WS-Management | 14 |
| S/MIME | S/MIME | E-posta imzalama/şifreleme sertifika profili | 14 |
| EFS | encrypting file system | Windows dosya şifreleme; kurtarma ajanı kritik | 14 |
| Authenticode / timestamp | Authenticode / TSA | Kod imzalama profili; zaman damgası (TSA) sertifika bitse de imzanın geçerli kalmasını sağlar | 14 |
| ADFS token-signing | ADFS token-signing certificate | ADFS'in token'ları imzaladığı sertifika; hizmet (SSL) sertifikasından farklıdır | 23 |
| WAP | Web Application Proxy | ADFS'i dışarıya açan proxy; kendi sertifikası ayrıdır | 23 |
| 802.1X / EAP-TLS | 802.1X / EAP-TLS | Sertifika kimlik doğrulamalı port tabanlı ağ erişimi | 16 |
| Supplicant / authenticator | supplicant / authenticator | İstemci / switch-AP rolü | 16 |
| RADIUS / NPS | RADIUS / network policy server | Merkezî kimlik doğrulama sunucusu / Windows rolü | 16 |
| SCEP / EST | simple certificate enrollment protocol / enrollment over secure transport | Cihaz enrollment protokolleri (RFC 8894 / RFC 7030) | 16 |
| NDES | network device enrollment service | AD CS'in SCEP ucunu açan rolü | 16 |
| TLS sonlanması | TLS termination / SSL offload | TLS'in LB/proxy'de bitmesi; offload, re-encrypt, passthrough modları | 11 |
| TLS inspection | TLS inspection | Kurumsal middlebox'ın trafiği çözüp yeniden şifrelemesi; istemcilerde internal CA kökü şart | 11 |
| SSH sertifikası | SSH certificate | SSH CA'sının imzaladığı, kısa ömürlü giriş sertifikası (X.509 değildir) | 17 |
| mkcert | mkcert | Geliştirici makinesinde yerel CA kurup sertifika basan araç | 25 |

## 6. Otomasyon ve İleri Konular

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| ACME | automatic certificate management environment | Otomatik basım/yenileme protokolü (RFC 8555) | 17, 18 |
| Challenge | challenge | Domain kontrol kanıtı: http-01, dns-01, tls-alpn-01 | 17, 21 |
| Webroot | webroot | Challenge dosyasını site kök dizinine yazma modu | 18 |
| certbot / win-acme | certbot / win-acme | Linux / Windows ACME istemcileri | 18 |
| Deploy hook | deploy hook | Yenilenen sertifikayı servise taşıyan betik | 18 |
| step-ca | step-ca | Kendi ACME ve SSH CA'nı kurmaya yarayan açık kaynak sunucu | 17, 18 |
| Provisioner | provisioner | step-ca'da kimlik doğrulama/basım kanalı (JWK, ACME, OIDC, SSH) | 18 |
| Vault PKI | Vault PKI secrets engine | HashiCorp Vault'un kısa ömürlü sertifika üreten motoru | 20 |
| KRL | key revocation list | SSH sertifika iptal listesi | 17 |
| Principals | principals | SSH sertifikasının geçerli olduğu kullanıcı/ad listesi | 17 |
| WHfB | Windows Hello for Business | Windows biyometri/PIN kimlik doğrulama; key trust vs certificate trust | 20 |
| TPM | trusted platform module | Cihazda donanımsal anahtar koruma | 20 |
| ML-KEM / ML-DSA / SLH-DSA | post-quantum algorithms | NIST FIPS 203 / 204 / 205: anahtar kapsülleme / imza / hash tabanlı imza. Yedek KEM olarak HQC seçildi (2025); FN-DSA (FIPS 206) taslak aşamasında, güncel durum doğrulanmalı | 20 |
| Kripto-çeviklik | crypto agility | Algoritmayı altyapıyı kırmadan değiştirebilme yeteneği | 20 |

## 7. Teşhis ve Set Dili

| Türkçe | İngilizce | Kısa anlam | Modül |
| :--- | :--- | :--- | :--- |
| Teşhis | diagnostics | Kanıt toplayıp hatayı sınıflandırma | 09 |
| Beş arıza sınıfı | five failure classes | Süre, SAN/isim, zincir/güven, iptal/CRL, anahtar eşleşmesi/binding | 09 |
| Geri alma | rollback | Riskli değişikliği geri döndüren adım | 07, 13, 19 |
| Envanter | inventory | Sertifika listesi: bitiş, sahip, konum | 24 |
| Süre uyarısı | expiry alert | Bitiş yaklaşınca tetiklenen bildirim | 08, 24 |
| Blast radius | blast radius | İhlalin etkilediği sertifika ve sistem kapsamı | 19 |
| Kök rotasyonu / overlap | root rotation / overlap | Yeni kökü dağıtırken eskisinin bir süre daha güvenilmesi | 19 |
| Runbook | runbook | Olay anında adım adım izlenen yazılı prosedür | 19 |
| Kanıt dondurma | evidence freeze | Krizde log/anahtar özetini değiştirmeden saklama | 12, 19 |
