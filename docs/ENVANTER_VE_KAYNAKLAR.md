# CS541 için ürün ve kaynak ekleme

**Türkçe** · [English](INVENTORY.en.md)

Bir ürün eklemek için önce NVD’deki adını bulun. Ardından o ürünü hangi ekibin yönettiğini ve internete açık olup olmadığını belirtin. Bu kılavuzda FortiGate örneğiyle başlayıp üretici bültenlerine geçeceğiz. [Kurulum kılavuzuna dönün](HOWTO.md).

---

## 1. Hangi ayar nerede?

Ürün listenizi Inventory Registry’de, güvenlik bültenlerini Feed Registry’de, bildirimleri ise Report Settings’te düzenleyin. Aşağıdaki tablo hangi ayarı nerede bulacağınızı gösteriyor.

| Ne girilir | Düğüm | Düğümdeki yer | Bölüm |
|---|---|---|---|
| Ürün / varlık envanteri | `Inventory Registry` | `const INVENTORY = [ … ]` | [2](#2-envanter) |
| Üretici güvenlik bültenleri | `Feed Registry` | `const FEEDS = [ … ]`, "vendor PSIRT" bloğu | [3](#3-üretici-bültenleri) |
| İstismar, tehdit istihbaratı ve tarama kaynakları | `Feed Registry` | `const FEEDS = [ … ]` | [4.2](#42-rss-kaynakları) |
| NVD, KEV, EPSS, OSV, GitHub, VulnCheck | Kendi HTTP düğümleri | düğüm parametreleri | [4.1](#41-sabit-api-kaynakları) |
| Bildirim adresleri, SPL/Sigma index adları | `Report Settings` | `const SETTINGS = { … }` | README |

> JavaScript listelerinde tırnakları, virgülleri ve parantezleri koruyun. Değişiklikleri **Execute step** ile deneyin.

---

## 2. Envanter

Kullandığınız ürünleri `Inventory Registry` içine ekleyin. Ürün listesi boşsa CS541 eşleşme bulamaz.

### 2.1 Alanlar

| Alan | Zorunlu | Tür | Ne işe yarar |
|---|---|---|---|
| `product` | Evet | metin | Raporda görünen ad. Serbest yazılır. |
| `cpe` | Evet | metin dizisi | NVD CPE `vendor:product` kodları. **Eşleşmenin kanıtı budur.** En az bir token olmalı. |
| `keywords` | Hayır | metin dizisi | CVE'nin henüz CPE'si yoksa açıklamada aranacak kelimeler (küçük harf). Bu eşleşmeler "doğrulanmadı" etiketi alır ve en fazla HIGH olur. Verilmezse `cpe` token'ındaki vendor ve ürün adları birlikte aranır. |
| `internetFacing` | Evet | `true` / `false` | İnternete açık ürünler önceliği yükseltir (CVSS ≥ 9 ise CRITICAL). |
| `owner` | Evet | metin | Sorumlu ekip; raporda CVE'nin yanında yazar. |
| `criticality` | Evet | `low` / `medium` / `high` / `critical` | İş kritikliği. Sıralamayı etkiler; `critical` + internete açık = en az HIGH. |
| `dataClassification` | Evet | `Restricted` / `Confidential` / `Internal` / `Public` | Raporda bağlam olarak gösterilir. |

### 2.2 Ürünün CPE kodunu nasıl bulurum?

1. <https://nvd.nist.gov/products/cpe/search> sayfasında ürün adını arayın (ör. `fortigate`).
2. Sonuçtaki CPE adı şu biçimdedir:
   ```
   cpe:2.3:o:fortinet:fortios:7.4.3:*:*:*:*:*:*:*
           │ │        │
           │ vendor   product
           part (a = uygulama, o = işletim sistemi/firmware, h = donanım)
   ```
   Bu kayıttan üretici adını ve ürün kodunu alın. Envantere `fortinet:fortios` yazmanız yeterli.
3. Emin değilseniz ürünün son kritik CVE'lerinden birini NVD'de açın ve "Known Affected Software Configurations" bölümündeki CPE'ye bakın. Bu, eşleşmenin gerçekte kullanacağı değerdir.
4. Toplu arama için NVD CPE API'si de kullanılabilir:
   `https://services.nvd.nist.gov/rest/json/cpes/2.0?keywordSearch=fortigate`

**Kurallar**
- Ürün yıllar içinde farklı adlarla kaydedildiyse **hepsini** ekleyin: Ivanti Connect Secure için `ivanti:connect_secure` ve eski `pulsesecure:pulse_connect_secure`.
- Donanım ve yazılımı ayrı kayıtlıysa ikisini de ekleyebilirsiniz; CVE'ler çoğunlukla yazılım (`o` / `a`) CPE'sine yazılır.
- Adında `/` geçen ürünleri NVD'deki gibi kaçışlı yazın: `"ibm:z\/os"`.
- Ürünü mümkün olduğunca açık tanımlayın. Örneğin `microsoft:windows_server_2022` ile aramanızı Windows Server 2022’ye daraltabilirsiniz.
- CS541 hangi ürünün etkilendiğini gösterir ama cihazınızda hangi sürümün kurulu olduğunu bilemez. Önce kurulu sürümünüzü rapordaki sürüm aralığıyla karşılaştırın.

### 2.3 Örnek envanter tablosu

Aşağıdaki tablo farklı ürün türlerinden örnekler içerir. Değerler örnektir; kendi ortamınıza göre değiştirin.

| product | cpe | keywords | internetFacing | owner | criticality | dataClassification |
|---|---|---|---|---|---|---|
| Fortinet FortiGate | `fortinet:fortios` | | true | Network | critical | Confidential |
| Palo Alto PAN-OS | `paloaltonetworks:pan-os` | | true | Network | critical | Confidential |
| Ivanti Connect Secure | `ivanti:connect_secure`, `pulsesecure:pulse_connect_secure` | | true | Network | critical | Confidential |
| Citrix NetScaler ADC | `citrix:netscaler_application_delivery_controller` | | true | Network | critical | Confidential |
| Microsoft Exchange Server | `microsoft:exchange_server` | | true | SysOps | critical | Restricted |
| Nginx | `f5:nginx`, `nginx:nginx` | | true | Web | high | Internal |
| Apache Tomcat | `apache:tomcat` | | false | Web | high | Internal |
| VMware vCenter | `vmware:vcenter_server` | | false | SysOps | critical | Confidential |
| VMware ESXi | `vmware:esxi` | | false | SysOps | critical | Confidential |
| Windows Server 2022 | `microsoft:windows_server_2022` | | false | SysOps | high | Internal |
| Red Hat Enterprise Linux | `redhat:enterprise_linux` | | false | SysOps | high | Internal |
| Ubuntu | `canonical:ubuntu_linux` | | false | SysOps | high | Internal |
| PostgreSQL | `postgresql:postgresql` | | false | DBA | high | Restricted |
| Jenkins | `jenkins:jenkins` | | false | DevOps | high | Confidential |
| GitLab | `gitlab:gitlab` | | false | DevOps | critical | Confidential |
| Confluence | `atlassian:confluence_data_center`, `atlassian:confluence_server` | | false | SysOps | medium | Internal |
| Splunk Enterprise | `splunk:splunk` | | false | SecOps | critical | Confidential |
| IBM z/OS | `ibm:z\/os` | | false | Mainframe | critical | Restricted |
| n8n | `n8n:n8n` | `n8n workflow` | false | SecOps | high | Confidential |

Aynı tablo, `Inventory Registry` düğümüne yapıştırılacak hâliyle:

```js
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

**Büyük envanter.** CMDB veya Excel'den aktarırken her satırı yukarıdaki nesne biçiminde üretmeniz yeterlidir. Envanteriniz yüzlerce satırsa önce en kritik ve internete açık ürünlerle başlayın, ilk raporları gördükten sonra genişletin.

**Paylaşım uyarısı.** Gerçek envanteriniz kurumunuzun kullandığı ve internete açtığı ürünleri gösterir. Herkese açık bir depoya koymayın.

---

## 3. Üretici bültenleri

Örneğin fortinet:fortios kodundaki ilk bölüm üreticiyi belirtir. Fortinet bir güvenlik bülteninde ilgili CVE’ye yer verirse CS541 bunu önceliği belirlerken dikkate alır. Ürünün envanterinizde olup olmadığını ayrıca kontrol eder.

Bir üretici duyurusu, önceliğin HIGH düzeyine çıkmasına neden olabilir. Duyurunun hangi sürümleri kapsadığını üreticinin sayfasından kontrol edin.

### 3.1 Hangi üreticiler var?

| Üretici | CPE vendor öneki | Feed `id` | Adres | Durum |
|---|---|---|---|---|
| Microsoft | `microsoft` | `microsoft-security-update-guide` | `https://api.msrc.microsoft.com/update-guide/rss` | açık |
| Cisco | `cisco` | `cisco-security-advisories` | `https://sec.cloudapps.cisco.com/security/center/psirtrss10/CiscoSecurityAdvisory.xml` | açık |
| Fortinet | `fortinet` | `fortinet-psirt-advisories` | `https://filestore.fortinet.com/fortiguard/rss/ir.xml` | açık |
| Palo Alto Networks | `paloaltonetworks` | `paloalto-security-advisories` | `https://security.paloaltonetworks.com/rss.xml` | açık |
| Canonical (Ubuntu) | `canonical` | `ubuntu-security-notices` | `https://ubuntu.com/security/notices/rss.xml` | açık |
| Jenkins | `jenkins` | `jenkins-security-advisories` | `https://www.jenkins.io/security/advisories/rss.xml` | açık |
| Oracle | `oracle` | `oracle-security-alerts` | `https://www.oracle.com/a/ocom/docs/corporate/rss-security-alerts.xml` | kapalı (adres yanıt vermiyor) |
| Adobe | `adobe` | `adobe-security-bulletins` | `https://helpx.adobe.com/security/security-bulletin.xml` | kapalı (boş yanıt) |

### 3.2 Yeni bir bülten ekleyin

1. CPE kodlarındaki üretici adlarını çıkarın. Örneğin `fortinet`, `vmware` ve `citrix`.
2. Her üretici için resmî PSIRT sayfasında RSS/Atom bağlantısı arayın ("Security Advisories RSS", "PSIRT feed").
3. Adresi test edin. Yanıt XML olmalı ve kayıtlarda `CVE-YYYY-NNNN` geçmeli:
   ```bash
   curl -sL "https://vendor.example/security/rss.xml" | grep -oE 'CVE-[0-9]{4}-[0-9]{4,7}' | sort -u | head
   ```
   CVE numarası çıkmıyorsa feed bu akışa sinyal vermez; eklemeyin.
4. `Feed Registry` içindeki "vendor PSIRT" bloğuna satır ekleyin:
   ```js
   { id: 'vmware-advisories', name: 'VMware (Broadcom) Advisories', kind: 'rss', category: 'vendor-advisory', url: 'https://…', enabled: true },
   ```
5. İş akışını kaydedip **Manual Trigger** ile çalıştırın. Bağlantı sorunlarını raporun **Kaynak Durumu** bölümünde görebilirsiniz.

Üretici RSS sunmuyorsa bu düğüm bülteni okuyamaz. Ürünle ilgili CVE kayıtlarını NVD üzerinden takip etmeye devam edebilirsiniz.

---

## 4. CVE takip kaynakları

### 4.1 Sabit API kaynakları

Her API için ayrı bir HTTP düğümü kullanılır. `Feed Registry` içindeki API listesi bilgi amaçlıdır. Erişim ayarlarını ilgili HTTP düğümünde değiştirin.

| Kaynak | Düğüm | Ne sağlar | Değiştirebileceğiniz |
|---|---|---|---|
| NVD CVE API 2.0 | `NVD Window` → `NVD API Pull` | CVE kayıtları, CVSS, CWE, CPE, sürüm aralıkları | NVD API anahtarı: `NVD API Pull` → Headers → `apiKey`. Pencere süresi `NVD Window` kodunda. |
| CISA KEV | `CISA KEV Catalog` | Aktif istismar kanıtı (CRITICAL nedeni) | — |
| FIRST EPSS | `EPSS Lookup` | İstismar olasılığı | — |
| OSV.dev | `OSV Lookup` | Açık kaynak paket etkisi | — |
| GitHub Advisories | `GitHub Advisories Lookup` | Paket/ekosistem advisory'leri | Hız sınırı için `Authorization: Bearer <GitHub token>` header'ı eklenebilir |
| GitHub PoC araması | `GitHub PoC Repo Search` | Doğrulanmamış PoC adayları | Aynı |
| VulnCheck | `VulnCheck Enrichment` | VulnCheck KEV ve XDB istismar kayıtları | Header Auth credential'ı; token yoksa düğüm hata verir, akış devam eder |

### 4.2 RSS kaynakları

Her satırın alanları:

| Alan | Açıklama |
|---|---|
| `id` | Benzersiz kısa ad (küçük harf, tire). |
| `name` | Uyarılarda ve raporda görünen ad. |
| `kind` | Yalnızca `'rss'` olanlar otomatik çekilir. |
| `category` | Feed'in hangi dala gideceğini ve nasıl sayılacağını belirler (aşağıdaki tablo). |
| `url` | RSS/Atom adresi. |
| `enabled` | `false` yapınca feed çekilmez; satırı silmenize gerek yok. |

**Kategori seçimi** önemlidir. Listede olmayan bir değer girerseniz CS541 bu kaynağı uyarı vermeden atlar.

| `category` | Dal | Rapora etkisi |
|---|---|---|
| `public-exploit` | Exploit | "Public exploit" sinyali. EPSS ≥ 0.70 ile CRITICAL, tek başına HIGH. CVE NVD penceresinde olmasa bile değerlendirmeye alınır. |
| `zero-day-advisory` | Exploit | ZDI tarzı koordineli advisory. Exploit sayılmaz, ayrı not düşülür. |
| `threat-intel` | Exploit | Gündemdeki CVE notu (intelBrief). Exploit sayılmaz. |
| `vendor-advisory` | Vendor | "Vendor patch/advisory" sinyali. |
| `linux-security` | Vendor | Aynı (dağıtım bültenleri için). |
| `devsecops-security` | Vendor | Aynı (CI/CD araçları için). |
| `scanner-intelligence` | Scanner | "Scanner plugin mevcut" sinyali. |
| `scanner-plugin` | Scanner | Aynı. |

**Diğer RSS kaynakları**

| Feed | Kategori | Durum |
|---|---|---|
| Exploit-DB | public-exploit | açık |
| ZDI Published / Upcoming | zero-day-advisory | açık |
| Packet Storm Exploits | public-exploit | kapalı (RSS yerine engelleme sayfası döndürüyor) |
| Cloudflare Zero Wire | threat-intel | açık |
| CIRCL Sightings | threat-intel | açık |
| cve.now | threat-intel | açık (içerik CC BY‑NC 4.0) |
| Tenable Advisories | scanner-intelligence | açık |
| Tenable New / Updated Plugins | scanner-plugin | açık |

**Bir kaynak eklemeden önce**
- En az bir kaydın başlığında veya metninde `CVE-YYYY-NNNN` biçiminde bir numara arayın.
- Kaynağın ticari kullanım ve yeniden dağıtım koşullarını kontrol edin.
- İhtiyacınız olmayan kaynakların her saat indirilmesini önlemek için `enabled: false` kullanın.

---

## 5. Değişiklikten sonra kontrol

1. Test alıcılarını kontrol edin. İş akışını kaydedin ve **Manual Trigger** ile çalıştırın.
2. `Correlate + Stack Filter` çıktısında envanterle eşleşen kayıtlara bakın.
3. Rapor geldiyse **Kaynak Durumu** bölümünde uyarı olup olmadığına bakın.
4. Rapor gelmediyse `Execution Logger` içinde `status` ve `reason` alanlarını okuyun. Yeni bulgu yoksa `no_report` görebilirsiniz.
