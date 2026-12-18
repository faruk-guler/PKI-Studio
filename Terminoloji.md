# Terminoloji Sözlüğü (TR-EN)

> **Kullanım notu:** Bu sözlük hızlı başvuru içindir: terimin set içindeki anlamı tek satırda. Derinlik ilgili modüldedir. Anlatım dili Türkçe, teknik terimler İngilizce bırakılmıştır (set kuralı); bu tablo ikisi arasındaki köprüdür.

## 1. Temeller

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| Anahtar çifti | key pair | Matematiksel bağlı public + private anahtar ikilisi |
| Özel anahtar | private key | Gizli yarı; imzalama ve çözme; sahibinden çıkmaz |
| Açık anahtar | public key | Paylaşılan yarı; imza doğrulama ve şifreleme |
| Simetrik şifreleme | symmetric encryption | Tek anahtarla şifrele/çöz (AES); hızlı, asıl trafik için |
| Asimetrik şifreleme | asymmetric encryption | Anahtar çiftiyle; el sıkışması kimlik doğrulama ve imza için |
| Özet / hash | digest / hash | Verinin sabit uzunluklu parmak izi; tek yönlü (SHA-256) |
| Dijital imza | digital signature | Özetin private key ile işlenmesi; kimlik + bütünlük kanıtı |
| Sertifika | certificate | Public key'i kimliğe bağlayan, CA imzalı X.509 belgesi |
| Kendinden imzalı | self-signed | Issuer = Subject; dış güven yok; test ve kök kullanımı |
| Güven zinciri | chain of trust | Leaf → intermediate → root imza yolu |
| Kök CA | root CA | Güven çapası; kendinden imzalı; depolara dağıtılır |
| Ara CA | intermediate CA | Kökün imzaladığı issuing CA; kökü offline tutar |
| Yaprak sertifika | leaf / end-entity certificate | Sunucu/istemci sertifikası; CA:FALSE |
| SAN | subjectAltName | Sertifikayı geçerli kılan ad/IP listesi; CN tek başına yetmez |
| Key Usage | key usage | Anahtarın temel amaçları: digitalSignature, keyEncipherment, keyCertSign... |
| EKU | extendedKeyUsage | Ayrıntılı amaçlar: serverAuth, clientAuth, codeSigning... |
| CSR | certificate signing request | Public key + ad bilgisiyle CA'ya giden talep paketi |
| Geçerlilik | validity | notBefore / notAfter penceresi |
| Seri numarası | serial number | CA'nın verdiği benzersiz tanımlayıcı; iptal kaydının anahtarı |
| Parmak izi | thumbprint / fingerprint | Sertifika DER'inin özeti; hızlı kimlik karşılaştırma |

## 2. Formatlar ve Depolar

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| PEM | PEM | Base64 metin zırh; BEGIN/END başlıklı |
| DER | DER | İkili kodlama |
| PFX / P12 | PKCS#12 | Parolalı konteyner: private key + sertifika + zincir |
| P7B | PKCS#7 | Sertifika + zincir paketi; private key içermez |
| JKS / JCEKS | Java KeyStore | Java'ya özgü anahtar/sertifika deposu; PKCS#12 dönüşümü `keytool -importkeystore` (Modül 02 Örnek 7) |
| Tam zincir | fullchain | Leaf + intermediate birleşik PEM; sunucu bunu sunar |
| Güven deposu | trust store | OS/uygulamanın güvendiği kökler listesi |
| Güven çapası | trust anchor | Depoya konan kök sertifika |
| Depo tazeleme | update-ca-certificates / update-ca-trust | Debian/RHEL sistem güven bundle'ını yenileme komutları |

## 3. TLS ve İptal

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| El sıkışması | handshake | TLS pazarlığı: sürüm, cipher, sertifika, anahtar uzlaşması |
| SNI | server name indication | İstemcinin hedef adını el sıkışmada göndermesi; tek IP'de çok sertifika |
| mTLS | mutual TLS | İki tarafın da sertifika sunup doğrulanması |
| Cipher suite | cipher suite | El sıkışması + trafik algoritma kümesi |
| İptal | revocation | Süresi dolmadan sertifikayı geçersiz kılma |
| CRL | certificate revocation list | CA imzalı iptal edilmiş seri listesi |
| OCSP | online certificate status protocol | Seri bazlı anlık durum sorgusu |
| Stapling | OCSP stapling | Sunucunun taze OCSP yanıtını el sıkışmada sunması |
| AIA | authority information access | Üst CA sertifikası + OCSP URL uzantısı |
| CDP | CRL distribution point | CRL indirme URL uzantısı |
| CT / SCT | certificate transparency / signed certificate timestamp | Herkese açık basım kaydı ve imzalı makbuzu |
| CAA | certification authority authorization | DNS'te "bu domaine kim basabilir" ilanı |
| DV / OV / EV | domain / organization / extended validation | CA'nın kimlik doğrulama düzeyleri |
| Yanlış basım | misissuance | Domain sahibinin haberi olmadan basılmış sertifika |
| İç ad yasağı | internal name ban | BR kuralı: .local gibi iç adlar ve özel IP'ler için public sertifika basılmaz |

## 4. CA Operasyonu ve AD CS

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| Basım | issuance | CA'nın CSR'yi imzalayıp sertifikaya çevirmesi |
| Yenileme | renewal | Süresi dolmadan yeni sertifika; yeni anahtarla önerilir |
| Şablon | template | AD CS sertifika profili: EKU, izinler, enrollment kuralları |
| Autoenrollment | autoenrollment | GPO ile otomatik sertifika alma/yenileme |
| GPO | group policy object | AD politika dağıtım nesnesi |
| CAPolicy.inf | CAPolicy.inf | CA kurulum parametrelerini tanımlayan dosya |
| CRL süresi | CRL lifetime / nextUpdate | CRL geçerlilik penceresi; bayat CRL = iptal kontrolü düşer |
| Ceremony | key ceremony | Kök anahtar üretiminin tanıklı, kayıtlı prosedürü |
| HSM | hardware security module | Private key'in dışarı çıkmadığı donanım |
| PKCS#11 | PKCS#11 | HSM/token erişim standardı API |
| ESC sınıfları | ESC classes | AD CS yanlış yapılandırma sınıfları (bağlam: Modül 08) |
| VMCA | VMware Certificate Authority | vCenter'ın yerleşik CA'sı; ESXi host sertifikasının varsayılan imzalayanı (Modül 07 Senaryo D) |
| Machine SSL | Machine SSL certificate | vCenter'ın 443/TCP sunucu sertifikası; VECS'te `MACHINE_SSL_CERT` (Modül 07 Senaryo A) |

## 5. Servisler ve Ağ

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| Binding | binding | Sertifika + anahtarı servise bağlama (IIS sitesi, RDP listener...) |
| Listener | listener | Servisin dinleme uç noktası (WinRM HTTPS, RDP-Tcp) |
| LDAPS | LDAP over TLS | 636/TCP'de TLS'li LDAP |
| WinRM HTTPS | WinRM over HTTPS | 5986/TCP'de TLS'li WS-Management |
| S/MIME | S/MIME | E-posta imzalama/şifreleme sertifika profili |
| EFS | encrypting file system | Windows dosya şifreleme; kurtarma ajanı kritik |
| Authenticode | Authenticode | Kod imzalama profili |
| 802.1X / EAP-TLS | 802.1X / EAP-TLS | Sertifika kimlik doğrulamalı port tabanlı ağ erişimi |
| Supplicant / authenticator | supplicant / authenticator | İstemci / switch-AP rolü |
| RADIUS / NPS | RADIUS / network policy server | Merkezî kimlik doğrulama sunucusu / Windows rolü |
| SCEP / EST | simple certificate enrollment protocol / enrollment over secure transport | Cihaz enrollment protokolleri (RFC 8894 / RFC 7030) |
| NDES | network device enrollment service | AD CS'in SCEP ucunu açan rolü |
| TLS sonlanması | TLS termination / SSL offload | TLS'in LB/proxy'de bitmesi; offload, re-encrypt, passthrough modları (Modül 11 Kavram §4) |
| TLS inspection | TLS inspection | Kurumsal middlebox'ın trafiği çözüp yeniden şifrelemesi; istemcilerde internal CA kökü şart |

## 6. Otomasyon ve İleri Konular

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| ACME | automatic certificate management environment | Otomatik basım/yenileme protokolü (RFC 8555) |
| Challenge | challenge | Domain kontrol kanıtı: http-01, dns-01, tls-alpn-01 |
| Webroot | webroot | Challenge dosyasını site kök dizinine yazma modu |
| Deploy hook | deploy hook | Yenilenen sertifikayı servise taşıyan betik |
| Provisioner | provisioner | step-ca'da kimlik doğrulama/basım kanalı (JWK, ACME, OIDC, SSH) |
| KRL | key revocation list | SSH sertifika iptal listesi |
| Principals | principals | SSH sertifikasının geçerli olduğu kullanıcı/ad listesi |
| WHfB | Windows Hello for Business | Windows biyometri/PIN kimlik doğrulama; key trust vs certificate trust |
| TPM | trusted platform module | Cihazda donanımsal anahtar koruma |
| ML-KEM / ML-DSA | post-quantum algorithms | NIST FIPS 203/204: anahtar kapsülleme / imza |
| Kripto-çeviklik | crypto agility | Algoritmayı altyapıyı kırmadan değiştirebilme yeteneği |

## 7. Teşhis ve Set Dili

| Türkçe | İngilizce | Kısa anlam |
| :--- | :--- | :--- |
| Teşhis | diagnostics | Kanıt toplayıp hatayı sınıflandırma (Modül 09 ağacı) |
| Boz-onar | break-fix | Vaka: bilinçli hata → belirti → teşhis → onar |
| Geri alma | rollback | Riskli değişikliği geri döndüren adım |
| Envanter | inventory | Sertifika listesi: bitiş, sahip, konum |
| Süre uyarısı | expiry alert | Bitiş yaklaşınca tetiklenen bildirim |
| Kanıt dondurma | evidence freeze | Krizde log/anahtar özetini değiştirmeden saklama |
