# CS541 Vuln Intel Suite

**Türkçe** · [English](cs541-vuln-intel-suite.en.md)

**Önce hangi açığı kapatalım?**

CS541, kullandığınız ürünlerle ilgili güvenlik açıklarını her saat kontrol eder. Yeni bir açık bulduğunda önce hangi ürüne bakmanız gerektiğini ve nedenini Türkçe bir e-postayla açıklar. Kısa özeti Telegram’dan da alabilirsiniz.

[Proje sayfası](https://huntandharden.github.io/cs541-vuln-intel-suite/) · [Kurulum kılavuzu](docs/HOWTO.md) · [n8n iş akışı](workflow/cs541-vuln-intel-suite.json) · [Örnek rapor](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/ornek-rapor.html)

## Bir bildirim geldiğinde neye bakmalısınız?

Örnek raporda son 36 saatte yayımlanan veya güncellenen 412 kayıttan yalnızca 5’i envanterdeki ürünlerle eşleşiyor. Listenin başında FortiGate var. Cihaz internete açık ve CISA bu açığın saldırılarda kullanıldığını doğrulamış.

CS541 hangi ürünün etkilendiğini gösterir ama cihazınızda hangi sürümün kurulu olduğunu bilemez. Önce kurulu sürümünüzü rapordaki sürüm aralığıyla karşılaştırın.

![Örnek raporun ilk sayfası](docs/images/ornek-rapor-ozet.png)

*Bu örnekteki CVE numaraları ve bulgular temsilidir.*

## Bir güvenlik açığı rapora nasıl girer?

1. **Kaynaklar.** CS541, NVD kayıtlarını, CISA KEV listesini ve güvenlik bültenlerini okur.
2. **Eşleştirme.** Ürünü CPE koduyla arar. Yalnızca metinden bulduğu eşleşmeleri ayrıca işaretler.
3. **Ek bilgiler.** EPSS, OSV, GitHub ve VulnCheck üzerinden açıkla ilgili ayrıntıları toplar.
4. **Öncelik.** Açığın saldırılarda kullanılıp kullanılmadığına ve ürünün internete açık olup olmadığına bakar.
5. **Analiz.** Yapay zekâ bulguları Türkçe açıklar ve incelemeye nereden başlayabileceğinizi önerir.
6. **Bildirim.** Yeni bir bulgu veya ana kaynaklarda hata varsa raporu gönderir.

![CS541 iş akışı](docs/images/mimari.png)

## Teknik ekip hangi bilgileri alır?

Her kartta ürün, sorumlu ekip, etkilenen sürümler ve önerilen önlemler yer alır. İsterseniz olası MITRE ATT&CK tekniklerini, Splunk SPL sorgularını ve Sigma kurallarını da ekleyebilirsiniz. Sorguları çalıştırmadan önce kendi ortamınızdaki alan adlarını kontrol edin.

![Örnek teknik analiz](docs/images/ornek-rapor-detay.png)

### Telegram’da ne görürsünüz?

Mesajın başında en acil bulgu ve gerekçesi yer alır. Ardından ürünleri ve önceliklerini görebilirsiniz. Ayrıntılar için e-postadaki raporu açın.

![Telegram bildirimi](docs/images/telegram-ozet.png)

## Öncelikler nasıl belirlenir?

| Öncelik | Nasıl belirlenir? |
|---|---|
| Kritik | CPE eşleşmesi gerekir. Açığın CISA veya VulnCheck KEV listesinde bulunması yeterlidir. Yayımlanmış istismar koduyla birlikte EPSS %70’e ulaştığında ya da internete açık bir üründe CVSS 9 veya üzerindeyse de bu öncelik verilir. |
| Yüksek | EPSS en az %50 ise, istismar kodu yayımlanmışsa, üretici bir duyuru yapmışsa ya da tarama eklentisi varsa bu seviye gündeme gelir. İş açısından kritik ve internete açık ürünler de bu gruba girer. |
| Orta | Ürün eşleşir ancak daha yüksek öncelik gerektiren bir bulgu yoktur. GitHub’da örnek kod bulunması tek başına önceliği artırmaz. |
| Düşük | Envanterle eşleşmeyen bazı kayıtlar bu sınıfa girer. Saatlik raporda yalnızca envanterle eşleşen ürünler yer alır. |

Yalnızca açıklamadaki kelimelerden hareketle bulunan bir eşleşme en fazla yüksek öncelik alır.

## Ne sıklıkla bildirim gelir?

CS541 her saat çalışır. Yeni bulgu veya ana kaynak hatası yoksa bildirim göndermez. Daha önce bildirilen bir CVE, ilk dört saat içinde yeni bir bulguyla birlikte raporda tekrar görünebilir. Bu kayıtları ↺ simgesinden tanıyabilirsiniz.

Her raporda en fazla 25 CVE için ayrıntılı analiz hazırlanır. Kalan yeni bulgular **Diğer Yeni Eşleşmeler** tablosuna girer. CVE kaydı değişmediği sürece önceki analiz 72 saat boyunca yeniden kullanılabilir.

30 günden eski bir açık, son yedi günde CISA KEV listesine eklendiyse, yeni bir istismar kodu çıktıysa, CVSS puanı değiştiyse veya ürünle ilk kez CPE üzerinden eşleştiyse yeniden gündeme gelebilir.

## Kurulum

Saatlik rapor için kendi sunucunuzda çalışan n8n 2.x, bir SMTP hesabı ve varsayılan ayarlarla bir Anthropic API anahtarı gerekir. Tek bir CVE’yi sorgulamak isterseniz Ollama bağlantısını da kurun. Telegram ve VulnCheck isteğe bağlıdır.

1. **İş akışını içe aktarın.** n8n’de Import from File seçeneğiyle [iş akışı dosyasını](workflow/cs541-vuln-intel-suite.json) açın.
2. **Bağlantıları kurun.** Rapor için Anthropic ve SMTP hesaplarını bağlayın. Kullanacağınız diğer hizmetleri kurulum kılavuzundan seçin.
3. **Alıcıları belirleyin.** Report Settings içinde test adresinizi ve Telegram sohbet kimliğini girin. Tekil sorgular için Email - CVE Brief adreslerini ayrıca ayarlayın.
4. **Ürünlerinizi ekleyin.** Inventory Registry içindeki dokuz örneği kendi ürünlerinizle değiştirin. İlk denemede tek bir ürün yeterli.
5. **İlk raporu deneyin.** Manual Trigger ile son 36 saati kontrol edin. Eşleşme varsa raporun doğru kişilere gittiğinden emin olun.
6. **Saatlik takibi başlatın.** Sonuçları kontrol ettikten sonra iş akışını etkinleştirin. CS541 bundan sonra her saat çalışır.

> İlk denemede örnek envanteri ve bir test adresini kullanın. Gerçek verilerle çalışmadan önce Anthropic’e gönderilen ürün adlarını, internete açıklık bilgisini, iş açısından önem düzeyini, veri sınıfını ve SIEM kaynak adlarını gözden geçirin. `owner` alanına kişi adı yerine ekip adı yazın.

Kuruluma ilişkin ayrıntıları ve olası hataların çözümlerini [kurulum kılavuzunda](docs/HOWTO.md) bulabilirsiniz.

<a name="yapilandirma"></a>

## Hangi ayarı nereden değiştirebilirsiniz?

Ürün listenizi Inventory Registry’de, güvenlik bültenlerini Feed Registry’de, bildirimleri ise Report Settings’te düzenleyin. Aşağıdaki tablo hangi ayarı nerede bulacağınızı gösteriyor.

| Ne girilir | Düğüm | Düğümdeki yer |
| --- | --- | --- |
| Ürün / varlık envanteri | `Inventory Registry` | `const INVENTORY = [ … ]` |
| Üretici güvenlik bültenleri | `Feed Registry` | `const FEEDS = [ … ], vendor PSIRT bloğu` |
| İstismar, tehdit istihbaratı ve tarama kaynakları | `Feed Registry` | `const FEEDS = [ … ]` |
| NVD, KEV, EPSS, OSV, GitHub, VulnCheck | `Kendi HTTP düğümleri` | `Düğüm parametreleri` |
| Bildirim adresleri, SPL/Sigma index adları | `Report Settings` | `const SETTINGS = { … }` |

JavaScript listelerini düzenlerken tırnaklara, virgüllere ve köşeli parantezlere dikkat edin. Değişikliği **Execute step** ile deneyin.

## İlk denemeden önce

Paketteki örnek değerleri aşağıdaki tabloya göre değiştirin.

| Düğüm | Alan | Yer tutucu | Ne girilir |
| --- | --- | --- | --- |
| Report Settings | emailFrom | `vuln-intel@example.com` | SMTP hesabınızın gönderebildiği adres |
| Report Settings | emailTo | `soc-team@example.com` | Alıcılar, virgülle ayrılmış |
| Report Settings | telegramChatId | `REPLACE_WITH_TELEGRAM_CHAT_ID` | Telegram sohbet kimliği (gruplarda -100 ile başlar) |
| Report Settings | socEnv | `Örnek Splunk index'leri` | SPL/Sigma için kendi index ve sourcetype adlarınız |
| Inventory Registry | INVENTORY | `9 örnek ürün` | Kendi envanteriniz |
| Email - CVE Brief | From / To | `cs541@example.com / soc-team@example.com` | Tekil CVE sorgusu için gönderen ve alıcı adresleri |
| Cache Appendix (Bulten) | Data table | `boş, düğüm kapalı` | data/appendix_cache.csv ile tabloyu oluşturun (Create Data table → Import CSV), düğümde seçip etkinleştirin |
| Teams - Critical Alert | Team / Channel ID | `REPLACE_WITH_…` | Başlangıçta kapalıdır. Kullanacaksanız kimlikleri girip etkinleştirin. |

<a name="envanter"></a>

## Kullandığınız ürünleri ekleyin

`Inventory Registry` içinde her ürün için bir satır oluşturun.

[NVD’de ürün adını arayın](https://nvd.nist.gov/products/cpe/search). Örneğin `cpe:2.3:o:fortinet:fortios:7.4.3:…` kaydından yalnızca `fortinet:fortios` bölümünü alın. Ürünün eski adları varsa onları da ekleyin.

CS541 hangi ürünün etkilendiğini gösterir ama cihazınızda hangi sürümün kurulu olduğunu bilemez. Önce kurulu sürümünüzü rapordaki sürüm aralığıyla karşılaştırın.

Gerçek envanterinizi yalnızca kendi n8n kurulumunuzda saklayın.

[Envanter ve kaynak kılavuzu](docs/ENVANTER_VE_KAYNAKLAR.md)

Inventory Registry · örnek satır

```
{ product: "Fortinet FortiGate",
  cpe: ["fortinet:fortios"],
  keywords: ["fortigate"],        // isteğe bağlı
  internetFacing: true,
  owner: "Network",
  criticality: "critical",        // low | medium | high | critical
  dataClassification: "Confidential" },
```

### Envanter alanları

| Alan | Zorunlu | Değerler | Ne işe yarar |
| --- | --- | --- | --- |
| `product` | Evet | metin | Raporda görünen ad |
| `cpe` | Evet | \["vendor:product", …\] | NVD ile eşleştirmede kullanılan ürün kodları |
| `keywords` | Hayır | \["kelime", …\] | CVE'nin henüz CPE'si yoksa açıklamada aranır; "doğrulanmadı" etiketi, en fazla HIGH |
| `internetFacing` | Evet | true / false | CPE eşleşmesi varsa internete açık ürünlerde CVSS ≥ 9, CRITICAL için yeterlidir. |
| `owner` | Evet | metin | Sorumlu ekip, raporda görünür |
| `criticality` | Evet | low / medium / high / critical | İş açısından kritik ve internete açık bir ürün en az HIGH düzeyinde değerlendirilir. |
| `dataClassification` | Evet | Restricted / Confidential / Internal / Public | Raporda bağlam olarak gösterilir |

### Örnek envanter tablosu

İş akışında dokuz ürün hazır gelir. Buradaki 19 örnekten yararlanarak listenizi genişletebilirsiniz.

| product | cpe | internetFacing | owner | criticality | dataClassification |
| --- | --- | --- | --- | --- | --- |
| Fortinet FortiGate | `fortinet:fortios` | true | Network | critical | Confidential |
| Palo Alto PAN-OS | `paloaltonetworks:pan-os` | true | Network | critical | Confidential |
| Ivanti Connect Secure | `ivanti:connect_secure` `pulsesecure:pulse_connect_secure` | true | Network | critical | Confidential |
| Citrix NetScaler ADC | `citrix:netscaler_application_delivery_controller` | true | Network | critical | Confidential |
| Microsoft Exchange Server | `microsoft:exchange_server` | true | SysOps | critical | Restricted |
| Nginx | `f5:nginx` `nginx:nginx` | true | Web | high | Internal |
| Apache Tomcat | `apache:tomcat` | false | Web | high | Internal |
| VMware vCenter | `vmware:vcenter_server` | false | SysOps | critical | Confidential |
| VMware ESXi | `vmware:esxi` | false | SysOps | critical | Confidential |
| Windows Server 2022 | `microsoft:windows_server_2022` | false | SysOps | high | Internal |
| Red Hat Enterprise Linux | `redhat:enterprise_linux` | false | SysOps | high | Internal |
| Ubuntu | `canonical:ubuntu_linux` | false | SysOps | high | Internal |
| PostgreSQL | `postgresql:postgresql` | false | DBA | high | Restricted |
| Jenkins | `jenkins:jenkins` | false | DevOps | high | Confidential |
| GitLab | `gitlab:gitlab` | false | DevOps | critical | Confidential |
| Confluence | `atlassian:confluence_data_center` `atlassian:confluence_server` | false | SysOps | medium | Internal |
| Splunk Enterprise | `splunk:splunk` | false | SecOps | critical | Confidential |
| IBM z/OS | `ibm:z\/os` | false | Mainframe | critical | Restricted |
| n8n | `n8n:n8n` | false | SecOps | high | Confidential |

Bu listeyi `Inventory Registry` düğümünde örnek olarak kullanabilirsiniz.

```
const INVENTORY = [
  { product: "Fortinet FortiGate", cpe: ["fortinet:fortios"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Palo Alto PAN-OS", cpe: ["paloaltonetworks:pan-os"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Ivanti Connect Secure", cpe: ["ivanti:connect_secure","pulsesecure:pulse_connect_secure"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Citrix NetScaler ADC", cpe: ["citrix:netscaler_application_delivery_controller"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Microsoft Exchange Server", cpe: ["microsoft:exchange_server"], internetFacing: true, owner: "SysOps", criticality: "critical", dataClassification: "Restricted" },
  { product: "Nginx", cpe: ["f5:nginx","nginx:nginx"], internetFacing: true, owner: "Web", criticality: "high", dataClassification: "Internal" },
  { product: "Apache Tomcat", cpe: ["apache:tomcat"], internetFacing: false, owner: "Web", criticality: "high", dataClassification: "Internal" },
  { product: "VMware vCenter", cpe: ["vmware:vcenter_server"], internetFacing: false, owner: "SysOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "VMware ESXi", cpe: ["vmware:esxi"], internetFacing: false, owner: "SysOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "Windows Server 2022", cpe: ["microsoft:windows_server_2022"], internetFacing: false, owner: "SysOps", criticality: "high", dataClassification: "Internal" },
  { product: "Red Hat Enterprise Linux", cpe: ["redhat:enterprise_linux"], internetFacing: false, owner: "SysOps", criticality: "high", dataClassification: "Internal" },
  { product: "Ubuntu", cpe: ["canonical:ubuntu_linux"], internetFacing: false, owner: "SysOps", criticality: "high", dataClassification: "Internal" },
  { product: "PostgreSQL", cpe: ["postgresql:postgresql"], internetFacing: false, owner: "DBA", criticality: "high", dataClassification: "Restricted" },
  { product: "Jenkins", cpe: ["jenkins:jenkins"], internetFacing: false, owner: "DevOps", criticality: "high", dataClassification: "Confidential" },
  { product: "GitLab", cpe: ["gitlab:gitlab"], internetFacing: false, owner: "DevOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "Confluence", cpe: ["atlassian:confluence_data_center","atlassian:confluence_server"], internetFacing: false, owner: "SysOps", criticality: "medium", dataClassification: "Internal" },
  { product: "Splunk Enterprise", cpe: ["splunk:splunk"], internetFacing: false, owner: "SecOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "IBM z/OS", cpe: ["ibm:z\/os"], internetFacing: false, owner: "Mainframe", criticality: "critical", dataClassification: "Restricted" },
  { product: "n8n", cpe: ["n8n:n8n"], keywords: ["n8n workflow"], internetFacing: false, owner: "SecOps", criticality: "high", dataClassification: "Confidential" }
];
```

<a name="ureticiler"></a>

## Üreticilerin güvenlik bültenleri

Örneğin fortinet:fortios kodundaki ilk bölüm üreticiyi belirtir. Fortinet bir güvenlik bülteninde ilgili CVE’ye yer verirse CS541 bunu önceliği belirlerken dikkate alır. Ürünün envanterinizde olup olmadığını ayrıca kontrol eder.

| Üretici | CPE öneki | Feed id | Adres | Durum |
| --- | --- | --- | --- | --- |
| Microsoft | `microsoft` | `microsoft-security-update-guide` | `https://api.msrc.microsoft.com/update-guide/rss` | açık |
| Cisco | `cisco` | `cisco-security-advisories` | `https://sec.cloudapps.cisco.com/security/center/psirtrss10/CiscoSecurityAdvisory.xml` | açık |
| Fortinet | `fortinet` | `fortinet-psirt-advisories` | `https://filestore.fortinet.com/fortiguard/rss/ir.xml` | açık |
| Palo Alto Networks | `paloaltonetworks` | `paloalto-security-advisories` | `https://security.paloaltonetworks.com/rss.xml` | açık |
| Canonical (Ubuntu) | `canonical` | `ubuntu-security-notices` | `https://ubuntu.com/security/notices/rss.xml` | açık |
| Jenkins | `jenkins` | `jenkins-security-advisories` | `https://www.jenkins.io/security/advisories/rss.xml` | açık |
| Oracle | `oracle` | `oracle-security-alerts` | `https://www.oracle.com/a/ocom/docs/corporate/rss-security-alerts.xml` | kapalı: adres 404 |
| Adobe | `adobe` | `adobe-security-bulletins` | `https://helpx.adobe.com/security/security-bulletin.xml` | kapalı: boş yanıt |

### Yeni bir üretici bülteni ekleyin

1. Ürünlerin CPE kodlarından üretici adlarını çıkarın.
2. Her üreticinin resmî PSIRT sayfasında RSS/Atom bağlantısını bulun.
3. Yanıtın XML biçiminde olduğunu ve en az bir CVE numarası içerdiğini doğrulayın.
4. `Feed Registry` içindeki üretici listesine `category: 'vendor-advisory'` ile bir satır ekleyin.
5. Kaydedip `Manual Trigger` ile deneyin. Kaynağa ulaşılamadıysa raporda **Kaynak Durumu** bölümüne bakın.

Bültende CVE numarası var mı?

```
curl -sL "https://vendor.example/security/rss.xml"   | grep -oE 'CVE-[0-9]{4}-[0-9]{4,7}' | sort -u | head
```

`Feed Registry` için örnek kayıt

```
{ id: 'vmware-advisories', name: 'VMware Advisories',
  kind: 'rss', category: 'vendor-advisory',
  url: 'https://vendor.example/security/rss.xml', enabled: true },
```

<a name="kaynaklar"></a>

## CVE takip kaynakları

### Sabit API kaynakları

Bu servislerin her birinin kendi HTTP düğümü var. `Feed Registry` içinde adlarını görebilirsiniz. Ayarlarını değiştirmek için ilgili HTTP düğümünü açın.

| Kaynak | Düğüm | Ne sağlar | Değiştirebileceğiniz |
| --- | --- | --- | --- |
| NVD CVE API 2.0 | `NVD Window → NVD API Pull` | CVE kayıtları, CVSS, CWE, CPE, sürüm aralıkları | apiKey header'ı (hız sınırı); pencere süresi NVD Window kodunda |
| CISA KEV | `CISA KEV Catalog` | Aktif istismar kanıtı | — |
| FIRST EPSS | `EPSS Lookup` | İstismar olasılığı | — |
| OSV.dev | `OSV Lookup` | Açık kaynak paket etkisi | — |
| GitHub Advisories | `GitHub Advisories Lookup` | Paket advisory'leri | Authorization: Bearer \<GitHub token> header'ı |
| GitHub PoC araması | `GitHub PoC Repo Search` | Doğrulanmamış PoC adayları | Aynı |
| VulnCheck | `VulnCheck Enrichment` | VulnCheck KEV ve XDB istismar kayıtları | Header Auth kullanır. Anahtar yoksa akış diğer kaynaklarla devam eder. |

### RSS kaynak türleri

Her RSS kaydında `id`, `name`, `kind`, `category`, `url` ve `enabled` alanları bulunur. `kind` için `rss` yazın. Aşağıdaki kategorilerden birini seçmezseniz CS541 bu kaynağı atlar.

| category | Dal | Rapora etkisi |
| --- | --- | --- |
| `public-exploit` | Exploit | Yayımlanmış istismar kodu önceliği HIGH düzeyine çıkarır. CPE eşleşmesi ve en az %70 EPSS ile CRITICAL olabilir. CVE NVD penceresinde olmasa da değerlendirilir. |
| `zero-day-advisory` | Exploit | ZDI duyurusu ayrı gösterilir. Tek başına istismar kanıtı sayılmaz. |
| `threat-intel` | Exploit | Gündemdeki bir CVE hakkındaki haber, istismar kanıtı sayılmaz. |
| `vendor-advisory` | Vendor | Vendor patch/advisory sinyali |
| `linux-security` | Vendor | Aynı, dağıtım bültenleri için |
| `devsecops-security` | Vendor | Aynı, CI/CD araçları için |
| `scanner-intelligence` | Scanner | Tarama eklentisi bilgisi |
| `scanner-plugin` | Scanner | Aynı |

### Diğer RSS kaynakları

| Feed | category | Durum |
| --- | --- | --- |
| Exploit-DB | `public-exploit` | açık |
| ZDI Published / Upcoming | `zero-day-advisory` | açık |
| Packet Storm Exploits | `public-exploit` | kapalı: RSS yerine engelleme sayfası |
| Cloudflare Zero Wire | `threat-intel` | açık |
| CIRCL Sightings | `threat-intel` | açık |
| cve.now | `threat-intel` | açık (CC BY-NC 4.0) |
| Tenable Advisories | `scanner-intelligence` | açık |
| Tenable New / Updated Plugins | `scanner-plugin` | açık |

Yeni bir kaynak eklemeden önce kullanım koşullarını gözden geçirin. CS541, başlıkta veya içerikte CVE numarası arar.

<a name="cs541"></a>

## Tek bir CVE’yi sorgulayın

Aklınızda belirli bir açık varsa saatlik raporu beklemenize gerek yok. CVE numarasını n8n sohbetine yazın. CS541, NVD ve CISA kayıtlarını, EPSS puanını ve GitHub’daki olası örnekleri bir araya getirip Türkçe açıklar. Sohbet üzerinden sorduğunuzda yanıtı aynı ekranda görürsünüz. Webhook kullanırsanız CS541 hem JSON yanıtı döndürür hem de ayarladığınız adrese e-posta gönderir.

Webhook kullanacaksanız önce `Header Auth` ile erişim anahtarını tanımlayın.

```bash
curl -H "X-API-Key: $WEBHOOK_SECRET" \
  "https://n8n.example.com/webhook/cs541?cve=CVE-2024-3400"
```

[MIT](LICENSE) © 2026 CS541 Vuln Intel Suite · Yazılar: <https://ceyhuncamli.medium.com>
