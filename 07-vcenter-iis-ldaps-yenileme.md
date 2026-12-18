# Modül 07: vCenter, IIS ve LDAPS Sertifika Yenileme

## Hedef

Bu modülün sonunda:
- VMware vCenter Server (VCSA 7.x/8.x) üzerinde **Machine SSL** sertifikasının özel CA ile yenilenmesini ve `vecs-cli` ile doğrulanmasını,
- ESXi host sertifikasının (`/etc/vmware/ssl/rui.crt`) VMCA varsayılanını ve custom CA ile değiştirilmesini,
- Windows Server 2019/2022 IIS üzerinde HTTPS binding ve **SNI** sertifika değişiminin kontrollü yönetimini,
- Active Directory Domain Controller üzerinde **LDAPS (636/TCP)** sertifika seçim kurallarını (`NTDS\Personal` vs `LocalMachine\My`), `certutil -verifykeys` doğrulamasını ve manuel yenileme tetiklemesini

öğrenmiş olacaksın.

---

## Kavram

Üretim ortamında sertifika yenileme hatası genellikle sertifikanın kendisinden değil, **eksik ara CA zinciri**, **yanlış depo/binding** veya **yedeksiz işlem** yüzünden yaşanır.

| Servis | Kullanılan Sertifika Türü | En Kritik Risk |
| :--- | :--- | :--- |
| **vCenter (VCSA)** | Machine SSL (443/TCP) | Eksik CA zinciri veya snapshot almadan işlem; servislerin ayağa kalkmaması |
| **ESXi host** | `rui.crt`/`rui.key` (varsayılan: VMCA imzalı) | Host yönetim trafiğinin kurum güven zinciri dışında kalması; vCenter Machine SSL ile karıştırılması |
| **IIS** | `LocalMachine\My` içindeki `ServerAuth` PFX/CER | Mevcut bağlamayı kaldırmadan yapılan atamada hata (`error 183`), SNI/IP çakışması |
| **LDAPS (AD DC)** | `NTDS\Personal` veya `LocalMachine\My` (`ServerAuth`) | `My` deposunda birden fazla sertifika varken rastgele seçim veya CRL erişimsizliği |

---

## Çözümlü örnekler

Örnekler izole test ortamı varsayımıyla yazılmıştır; komutlar referans niteliğindedir. Gerçek yenileme işlemlerinde işlem öncesi ilgili VM'lerin temiz snapshot/yedeği alınır.

---

### Senaryo A: VMware vCenter (VCSA 7.x / 8.x) Machine SSL Yenileme

> **ÜRETİMDE DİKKAT / VxRail Uyarısı:** Dell VxRail kullanan vCenter'da sertifikayı değiştirmeden önce Dell'in VxRail sertifika prosedürüne bak; standart `certificate-manager` adımları VxRail Manager entegrasyonunu bozabilir.

#### Örnek A1: Mevcut Durumu ve Zinciri Kontrol Et
Herhangi bir değişiklik öncesi harici bir test makinesinden mevcut vCenter sertifikasını ve son kullanma tarihini oku:
```bash
openssl s_client -connect vcenter.lab.local:443 -servername vcenter.lab.local -showcerts </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -serial
```

VCSA'ya SSH ile bağlanıp VECS deposundaki mevcut `MACHINE_SSL_CERT` ve `TRUSTED_ROOTS` kayıtlarını listele (yol VCSA 7.x/8.x'te sabittir; VMware Certificate Management Q&A belgesiyle doğrulandı):
```bash
/usr/lib/vmware-vmafd/bin/vecs-cli entry list --store MACHINE_SSL_CERT --text
/usr/lib/vmware-vmafd/bin/vecs-cli entry list --store TRUSTED_ROOTS --text | grep -E "Alias|Subject"
```

#### Örnek A2: `certificate-manager` ile CSR Üret ve Özel CA'ya İmzalat
1. İşlem öncesi VCSA'nın **çevrimdışı (kapalı) snapshot** veya dosya tabanlı yedeğini al (Enhanced Linked Mode varsa tüm bağlı düğümlerin aynı anda kapalı snapshot'ını al; not: VCSA 8.x'te harici PSC yoktur, yalnızca embedded PSC mimarisi vardır).
2. VCSA shell üzerinde aracı başlat:
> **ÜRETİMDE DİKKAT:** `certificate-manager` tüm vCenter servislerini yeniden başlatır (5-15 dakika kesinti yaratır) ve işlem sırasında SSO yönetici parolasını (`administrator@vsphere.local`) ister.
```bash
/usr/lib/vmware-vmca/bin/certificate-manager
```
3. Menüden **Option 1: Replace Machine SSL certificate with Custom Certificate** seçeneğini seç (menü numaralandırması VCSA 7.x/8.x TechDocs belgelerinde Option 1 olarak doğrulanmıştır).
4. CSR üretimi için test dizini (`/tmp/cert/` veya `/lab/pki/07-vcenter/`) ver. Araç CSR (`.csr`) ve Private Key (`.key`) üretir.
5. Üretilen CSR'ı Modül 06'daki Enterprise SubCA (veya Modül 04 OpenSSL SubCA) ile imzalat:
   - `Basic Constraints`: `CA:FALSE`
   - `Key Usage`: `digitalSignature, keyEncipherment`
   - `Extended Key Usage`: `serverAuth`
   - `SAN`: `DNS:vcenter.lab.local` (kullanılıyorsa kısa ad ve IP SAN)
6. Gerekli PEM dosyalarını hazırla:
   - İmzalı sunucu sertifikası (`vcenter-machine.crt`)
   - Root + Intermediate CA zinciri tek PEM dosyasında (`ca-chain.crt`: **Intermediate → Root** sırası yaygın PEM zincir konvansiyonudur; sıra ayrıntısı resmî TechDocs isteminde açıkça yazılı olmadığından `DOĞRULANMALI`)
7. `certificate-manager` menüsünden SSO yönetici parolasını (`administrator@vsphere.local`), imzalı sertifikayı, key'i ve `ca-chain.crt` dosyasını vererek işlemi tamamla.

#### Örnek A3: Yenileme Sonrası Doğrulama
Hem ağ üzerinden TLS yanıtını hem de VCSA VECS deposunu doğrula:
```bash
openssl s_client -connect vcenter.lab.local:443 -servername vcenter.lab.local </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates -serial
```
VCSA shell üzerinde:
```bash
/usr/lib/vmware-vmafd/bin/vecs-cli entry list --store MACHINE_SSL_CERT --text | grep -E "Not After|Issuer"
```

---

### Senaryo B: Windows IIS (HTTPS Binding ve SNI) Yenileme

#### Örnek B1: Yeni Sertifikayı `LocalMachine\My` Deposuna Yükle
Yeni sertifikayı (`iis01-yeni.pfx`, parola etkileşimli sorulur) IIS sunucusuna aktar ve thumbprint değerini not et:
```powershell
Import-PfxCertificate -FilePath C:\lab\pki\07-yenileme\iis01-yeni.pfx -CertStoreLocation Cert:\LocalMachine\My
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey
```

#### Örnek B2: Mevcut Binding'leri İncele, Eskiyi Kaldır ve Güncelle
IIS'te mevcut HTTPS binding'lerini ve HTTP.SYS seviyesindeki SSL kayıtlarını görüntüle (Server 2019/2022'de `WebAdministration` modülü IIS rolüyle birlikte gelir; Learn WebAdministration modül sayfasına bakılır).

> **PowerShell Sürüm Notu:** `$binding.AddSslCertificate(...)` metodu **PowerShell 7'de çalışmaz**; **Windows PowerShell 5.1** gerekir veya PowerShell 7 içinde `Import-Module WebAdministration -UseWindowsPowerShell` kullanılmalıdır.

```powershell
Import-Module WebAdministration
Get-WebBinding -Protocol https | Format-Table bindingInformation, sslFlags, certificateHash
netsh http show sslcert
```

*(Not: `sslFlags = 1` SNI aktif binding olduğunu gösterir.)*

> **ÜRETİMDE DİKKAT:** `$binding.AddSslCertificate(...)` komutu, portta zaten bir sertifika bağlıyken `"Cannot create a file when that file already exists"` (error 183) hatası verebilir. Ayrıca bağlama değişimi kısa bir kesinti (anlık bağlantı sıfırlanması) yaratabilir.

Önce mevcut HTTP.SYS SSL bağlamasını kaldır, ardından yeni sertifikayı bağla (netsh http belgeleriyle doğrulanmıştır):
```cmd
:: IP tabanli baglama icin:
netsh http delete sslcert ipport=0.0.0.0:443

:: SNI baglamasi kullaniyorsan bunun yerine:
netsh http delete sslcert hostnameport=iis01.lab.local:443
```

```powershell
$binding = Get-WebBinding -Name "Default Web Site" -Protocol "https" -Port 443
$binding.AddSslCertificate("<YENI_THUMBPRINT>", "My")
```

*(Alternatif: Komut satırı yerine **IIS Manager -> Sites -> Default Web Site -> Bindings -> Edit Binding** üzerinden yeni sertifika seçilip OK denerek aynı güncelleme GUI'den yapılabilir.)*

#### Örnek B3: Doğrula ve Eski Sertifikayı Temizle
Bağlantı test edildikten sonra eski sertifika hemen silinmez; birkaç saatlik doğrulama ardından gerekirse `Cert:\LocalMachine\My\<ESKI_THUMBPRINT>` yolundan kaldırılır:
```bash
openssl s_client -connect iis01.lab.local:443 -servername iis01.lab.local </dev/null 2>/dev/null | openssl x509 -noout -dates -serial
```

---

### Senaryo C: Active Directory LDAPS (636/TCP) Sertifika Yenileme

#### Örnek C1: DC Üzerindeki Mevcut LDAPS Sertifikasını ve Seçim Kuralını Anla
Domain Controller (`DC01.lab.local`) üzerinde `LocalMachine\My` deposunu ve özel anahtar bütünlüğünü kontrol et:
```powershell
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey
```
```cmd
certutil -verifykeys
```
*(Not: `certutil -verifykeys [KeyContainerName CACertFile]` sözdizimi Learn certutil belgesinde doğrulanmıştır; varsayılan machine key'dir, user key için `-user` eklenir.)*

> **LDAPS Sertifika Seçimi:** AD DS önce **`NTDS\Personal`** deposuna bakar; orada sertifika yoksa **`LocalMachine\My`** deposuna bakar. `LocalMachine\My` içinde birden fazla geçerli `Server Authentication` sertifikası varsa seçim **öngörülemez**; DC rastgele birini seçebilir.

**NTDS deposuna sertifika ekleme (doğrulandı):**
DC üzerinde kesin olarak belirli bir sertifikanın kullanılması isteniyorsa sertifika `NTDS\Personal` deposuna alınır:
1. `mmc.exe` aç -> **File -> Add/Remove Snap-in -> Certificates -> Service account -> Local computer -> Active Directory Domain Services (NT Directory Services)**.
2. **NTDS\Personal -> Certificates** altına sertifikayı (`.pfx` veya private key bağlı şekilde) **Import** et.
3. **Önemli:** AD CS Auto-enrollment `NTDS\Personal` deposunu doldurmaz; bu depo yalnızca manuel yönetim içindir.

#### Örnek C2: Otomatik Algılama ve Manuel Tetikleme (`renewServerCertificate`)
AD DS, `NTDS\Personal` deposunu öncelikli kontrol eder ve buraya bırakılan yeni geçerli sertifikayı yeniden başlatma olmadan algılar (`LocalMachine\My` da geçerli konumdur); manuel tetikleme `renewServerCertificate` rootDSE işlemiyle yapılır — aşağıdaki `renew-ldaps.ldf` bu işlemi uygular (Learn, *Configure certificates for LDAP over SSL*):

> **ÜRETİMDE DİKKAT:** Bu işlem Domain Controller üzerindeki aktif LDAPS TLS bağlamını günceller; üretim DC'de bakım penceresi ve replikasyon sağlığı gözetilerek uygulanmalıdır.

```ldif
dn:
changetype: modify
add: renewServerCertificate
renewServerCertificate: 1
-
```

Yönetici komut satırında `ldifde` ile uygula:
```cmd
ldifde -i -f C:\lab\pki\07-yenileme\renew-ldaps.ldf
```

#### Örnek C3: 636/TCP Üzerinden LDAPS Zincirini Doğrula
Test istemcisi veya Linux istasyonundan 636 portuna bağlanıp dönen sertifikayı kontrol et:
```bash
openssl s_client -connect dc01.lab.local:636 -servername dc01.lab.local -showcerts </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -serial
```

---

### Senaryo D: ESXi Host Sertifikası (VMCA Varsayılanı ve Custom CA)

vCenter'a bağlı bir ESXi host'unun yönetim servisleri (443/TCP dahil) sertifikası host üzerindeki `/etc/vmware/ssl/rui.crt` + `rui.key` çiftidir; varsayılan modda imzalayan **VMCA**'dır (vCenter'ın yerleşik CA'sı). Bu sertifika Senaryo A'daki vCenter Machine SSL sertifikasından **bağımsızdır**: biri yenilenince diğeri otomatik yenilenmez.

**1) Mevcut sertifikayı incele (ESXi SSH):**
```bash
openssl x509 -in /etc/vmware/ssl/rui.crt -noout -subject -issuer -enddate
```
**Beklenen (D1):** Varsayılan modda `issuer` VMCA adını taşır; custom CA modunda kurumsal CA'nın DN'i görünür.

**2) Custom CA değişim kalıbı (referans):** Host bakım moduna alınır ve vCenter bağlantısı kesilir → mevcut `rui.key` ile CSR üretilir (Modül 03) → CA'dan dönen leaf + intermediate zinciri `rui.crt`, anahtar `rui.key` adıyla yerine konur → yönetim ajanları `/etc/init.d/hostd restart` ve `/etc/init.d/vpxa restart` ile yeniden başlatılır (Broadcom TechDocs, *Configure ESXi Hosts with Signed Certificates*) → host vCenter'a yeniden bağlanır. Geri alma: değişim öncesi yedeklenen eski `rui.crt`/`rui.key` çifti yerine konur ve ajanlar yeniden başlatılır.

**3) Doğrula:**
```bash
openssl s_client -connect esx01.lab.local:443 -servername esx01.lab.local -showcerts </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```
**Beklenen (D3):** `issuer` alanında kurumsal CA; zincirde intermediate varsa `s_client` çıktısında leaf + intermediate görünür.

---

## Vaka (boz-onar): IIS AddSslCertificate — error 183

**1) Bozuk durum — Örnek B2'deki silme adımı atlanır:** Yeni PFX `LocalMachine\My` deposuna yüklenir, ancak `netsh http delete sslcert` çalıştırılmadan doğrudan `AddSslCertificate` çağrılır.

**2) Belirti — Binding hatası:**
```powershell
$binding = Get-WebBinding -Name "Default Web Site" -Protocol "https" -Port 443
$binding.AddSslCertificate("<YENI_THUMBPRINT>", "My")
```
`"Cannot create a file when that file already exists"` (error 183) hatası alınır; site eski sertifikayı sunmaya devam eder.

> **Tahmin et:** Yeni sertifika depoda dururken binding neden hata veriyor? Cevabını önce kendin yaz, sonra teşhis adımıyla karşılaştır.

**Beklenen:** Hata, HTTP.SYS seviyesinde portta zaten bir SSL kaydı olduğunu gösterir; sorun sertifika dosyasında değil, mevcut bağlama kaydındadır.

**3) Teşhis — HTTP.SYS kaydı görüntülenir:**
```cmd
netsh http show sslcert
```
`0.0.0.0:443` (SNI kullanılıyorsa `iis01.lab.local:443`) kaydında eski thumbprint görünür.

**4) Onar — Eski kayıt silinir, yeni bağlanır:**
```cmd
netsh http delete sslcert ipport=0.0.0.0:443
```
*(SNI binding için: `netsh http delete sslcert hostnameport=iis01.lab.local:443`.)* Ardından `AddSslCertificate` yeniden çalıştırılır; `openssl s_client -connect iis01.lab.local:443 -servername iis01.lab.local` çıktısında yeni sertifikanın `serial` ve `dates` bilgileri görülür. Geri alma: aynı delete + add kalıbı eski thumbprint ile uygulanır.

---

## Beklenen çıktı (toplu özet)

1. **vCenter `openssl s_client` ve `vecs-cli` (`Örnek A3`)**: `issuer` alanında `VMCA` yerine özel CA'nın (`PKI-Lab-Issuing-CA-01`) imzası görünür; `vecs-cli` çıktısında yeni `Not After` ve `Issuer` doğrulanır.
2. **IIS `Get-WebBinding` (`Örnek B2`)**: Mevcut HTTP.SYS kaydı silindikten sonra `AddSslCertificate` hatasız tamamlanır ve `certificateHash` değeri `<YENI_THUMBPRINT>` olarak güncellenir.
3. **LDAPS `ldifde` ve `openssl s_client` (`Örnek C2-C3`)**: `ldifde` `1 entry modified successfully.` çıktısı verir; 636 portundan dönen `serial` ve `dates` bilgileri yeni sertifikayla eşleşir.
4. **ESXi `openssl x509` (Senaryo D)**: Varsayılan modda `issuer` VMCA; custom CA değişiminden sonra kurumsal CA ve güncel `dates`.
5. **Vaka (IIS error 183)**: Eski HTTP.SYS kaydı silinmeden `AddSslCertificate` → error 183 → `netsh http show sslcert` çakışmayı gösterir → delete + add → yeni sertifika sunulur.

---

## Sık hatalar

- **vCenter `ca-chain.crt` içine Intermediate CA koymamak:** Yalnızca Root CA verilirse tarayıcılar ve API istemcileri ara CA'yı bulamaz ve güven hatası verir.
- **vCenter Enhanced Linked Mode'da tek düğüm snapshot'ı almak:** ELM ortamında bağlı düğümlerin snapshot'ı aynı anda kapalı alınmazsa geri dönüşte **vmdir (VMware Directory)** replikasyon tutarsızlığı oluşur.
- **LDAPS sertifikasında private key'in NTDS tarafından okunamaması:** Sertifika başka makineden taşınıp key izinleri bozuksa veya `HasPrivateKey = False` ise 636/TCP TLS el sıkışması başarısız olur (`Event ID 1220 / 36870`).
- **IIS'te SNI olmayan binding üzerinde eski kaydı silmeden `AddSslCertificate` çağırmak:** Porttaki mevcut HTTP.SYS kaydı nedeniyle error 183 hatası alınır.
- **ESXi host sertifikasını vCenter Machine SSL ile karıştırmak:** Host'un `rui.crt` çifti ile vCenter'ın Machine SSL sertifikası bağımsızdır; yenileme planı ikisini ayrı takip eder (Senaryo A vs Senaryo D).

Servis yenileme bu modülle tamamlanır: vCenter Machine SSL, ESXi host, IIS HTTPS binding ve LDAPS sertifikaları kontrollü adımlarla yenilenir ve doğrulanır. Modül 08'de (İzleme, Güvenlik ve Savunma) bu yenileme döngüsünün proaktif tarafı ele alınır: süre/CRL izleme, certutil LOLBin tespiti ve AD CS sıkılaştırma — arıza oluşmadan önce yakalanır.

---

## Kaynaklar

- Broadcom TechDocs — *Replace Machine SSL Certificate with Custom Certificate (certificate-manager Option 1)*: `https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-authentication/vsphere-security-certificates/managing-certificates-with-the-vsphere-certificate-manager-utility/replacing-all-certificates-with-custom-certificate-certificate-manager/replace-machine-ssl-certificate-with-custom-certificate.html`
- Broadcom TechDocs — *Configure ESXi Hosts with Signed Certificates (`rui.crt`/`rui.key`, hostd/vpxa restart)*: `https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-5-2-and-earlier/4-5/administering/prepare-esxi-hosts-for-vmware-cloud-foundation-admin/configure-esxi-hosts-with-signed-certificates-admin.html`
- VMware Docs — *vSphere Certificate Management Questions & Answers (vecs-cli yolu)*: `https://www.vmware.com/docs/vsphere-certificate-management-questions-answers`
- Microsoft Learn — *Configure certificates for LDAP over SSL in AD DS (`NTDS\Personal` & `renewServerCertificate`)*: `https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/configure-ldap-signing-certificates`
- Microsoft Learn — *netsh http (`add/delete/show sslcert`)*: `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-http`
- Microsoft Learn — *certutil (`-verifykeys`)*: `https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil`
- Microsoft Learn — *WebAdministration Module*: `https://learn.microsoft.com/en-us/powershell/module/webadministration/`
