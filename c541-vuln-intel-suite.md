**C541 Vuln Intel Suite** [Nasıl çalışır](#nasil) [Örnek çıktı](#ornek) [Kurulum](#kurulum) [Yapılandırma](#yapilandirma) [Envanter](#envanter) [Üreticiler](#ureticiler) [CVE kaynakları](#kaynaklar) [CS541](#cs541)

# Sizi etkileyen yeni CVE'ler, saatte bir, yalnızca gerektiğinde

NVD, CISA KEV, EPSS, OSV, GitHub ve vendor feed'lerini kendi envanterinizle eşleştiren bir n8n iş akışı. Yeni ve sizi ilgilendiren bir bulgu varsa tek bir HTML rapor e‑posta ve Telegram ile gelir; yoksa sessiz kalır.

[Proje ana sayfası](README.md) [Kurulum kılavuzu](docs/HOWTO.md) [n8n iş akışı](workflow/c541-vuln-intel-suite.json)

[![Örnek e-posta raporu: temel metrikler, kritiklik durumu, yönetici özeti ve bulgu tablosu](docs/images/ornek-rapor-ozet.png)](docs/ornek/ornek-rapor.html)

Örnek e-posta raporu. CVE numaraları ve metinler örnek veridir. [Raporun tamamı](docs/ornek/ornek-rapor.html)

<a name="nasil"></a>

## Gürültüyü kaynağında keser

Biçim ve sayılar kodla üretilir. LLM yalnızca CVE başına analiz metnini yazar: sömürü senaryosu, azaltım adımları ve isteğe bağlı SPL/Sigma ile MITRE tekniği.

**Topla** NVD API 2.0, CISA KEV ve RSS feed kaydı

**Eşleştir** Envanterdeki NVD CPE token'ları; yoksa doğrulanmamış anahtar kelime

**Zenginleştir** EPSS, OSV, GitHub Advisories, PoC adayları, VulnCheck

**Önceliklendir** KEV, exploit, EPSS, CVSS, internete açıklık, iş kritikliği

**Analiz et** CVE başına LLM, 72 saat önbellek

**Bildir** Yalnızca yeni bulgu ya da ana kaynak hatası varsa

![Mimari diyagram: tetikleyici, ayarlar, toplama, envanter eşleşmesi, zenginleştirme, öncelik, gönderim kuralı, LLM analizi, rapor ve çıkışlar; altta CS541 akışı](docs/images/mimari.png)

<a name="ornek"></a>

## Örnek çıktı

Her CVE için etkilenen varlık ve sürüm aralığı, istismar durumu, sömürü değerlendirmesi, IOC, mitigasyon, Splunk SPL ve Sigma kuralı tek kartta. Telegram'a aynı bulguların kısa özeti gider.

[![CVE analiz kartı örneği](docs/images/ornek-rapor-detay.png)](docs/images/ornek-rapor-detay.png)

CVE analiz kartı

![Telegram özet mesajı örneği](docs/images/telegram-ozet.png)

Telegram özeti

Görsellerdeki CVE numaraları, ürünler ve analiz metinleri örnek veridir.

## Kaynaklar

- NVD API 2.0
- CISA KEV
- FIRST EPSS
- OSV
- GitHub Advisories
- GitHub PoC araması
- VulnCheck KEV
- Exploit-DB
- ZDI
- Cloudflare Zero Wire
- CIRCL
- cve.now
- Microsoft MSRC
- Cisco PSIRT
- Fortinet PSIRT
- Palo Alto PSIRT
- Ubuntu
- Jenkins
- Tenable

Yeni feed eklemek için `Feed Registry` düğümüne bir satır yeterli. Üretici PSIRT feed'leri ve geçerli kategoriler [kılavuzda](docs/ENVANTER_VE_KAYNAKLAR.md).

## Öncelik matrisi

KRİTİK KEV veya VulnCheck KEV · public exploit ve EPSS ≥ 0.70 · CVSS ≥ 9 ve internete açık (yalnızca CPE ile doğrulanmış eşleşme)

YÜKSEK EPSS ≥ 0.50 · public exploit · vendor yaması · scanner eklentisi · kritik varlık ve internete açık

ORTA Ürün envanterde ama sinyal zayıf; doğrulanmamış PoC adayı burada not edilir

DÜŞÜK Düşük sinyal

## Sessiz kalmak için tasarlandı

**1 sa** Zamanlanmış koşu aralığı

**4 sa** Aynı CVE'nin yeniden bildirilmediği pencere

**72 sa** LLM analiz önbelleği

**25** Koşu başına azami analiz; kalanlar sonraki koşuda

Eski bir CVE yalnızca anlamlı değişiklikte tekrar gelir: son 7 günde KEV'e girmesi, yeni exploit, CVSS değişimi ya da ilk CPE eşleşmesi.

<a name="kurulum"></a>

## Kurulum

> Bu paketteki e-posta adresleri ve envanter örnektir. İlk denemede test alıcıları kullanın. Gerçek verilerle çalıştırmadan önce Anthropic'e iletilen ürün, internete açıklık, kritiklik, veri sınıfı ve SIEM kaynak adlarını gözden geçirin. E-posta ve Telegram hedeflerini doğrulayın. CS541 sorgularında `owner` için kişi adı yerine ekip adı kullanın.

GitHub’da **Code → Download ZIP** ile paketi indirip arşivi açın.

Gereken: n8n 2.x (self‑hosted), Anthropic API anahtarı (başka bir sohbet modeliyle değiştirilebilir), SMTP. İsteğe bağlı: Telegram bot, VulnCheck token, CS541 için Ollama.

1. ### İçe aktarın

   n8n → Import from File → workflow/c541-vuln-intel-suite.json
2. ### Credential atayın

   Anthropic, Ollama, SMTP, Telegram, VulnCheck (Authorization: Bearer …) ve Webhook (Header Auth).
3. ### Yer tutucuları doldurun

   Report Settings içindeki e‑posta ve Telegram chat ID; Email - CVE Brief adresleri.
4. ### Envanteri girin

   Inventory Registry içindeki örnek 9 ürünü kendi ürünlerinizle değiştirin.
5. ### Elle deneyin

   Manual Trigger son 36 saati tarar ve kalıcı durumu değiştirmez.
6. ### Aktif edin

   Saatlik koşu başlar; durum ve önbellek yalnızca zamanlanmış koşularda tutulur.

Her adımın ayrıntısı, credential'ların nereden alınacağı ve sorun giderme: [HOWTO](docs/HOWTO.md).

<a name="yapilandirma"></a>

## Hangi bilgi hangi düğümde

Tüm yapılandırma n8n içinde, Code düğümlerinin en üstündeki sabit listelerdedir. Düğümü açın, listeyi düzenleyin, kaydedin; başka düğümü değiştirmeniz gerekmez.

| Ne girilir | Düğüm | Düğümdeki yer |
| --- | --- | --- |
| Ürün / varlık envanteri | `Inventory Registry` | `const INVENTORY = [ … ]` |
| Üretici (vendor) PSIRT feed'leri | `Feed Registry` | `const FEEDS = [ … ], vendor PSIRT bloğu` |
| Exploit, tehdit istihbaratı, scanner feed'leri | `Feed Registry` | `const FEEDS = [ … ]` |
| NVD, KEV, EPSS, OSV, GitHub, VulnCheck | `Kendi HTTP düğümleri` | `Düğüm parametreleri` |
| Bildirim adresleri, SPL/Sigma index adları | `Report Settings` | `const SETTINGS = { … }` |

Code düğümleri JavaScript'tir: virgülleri, tırnakları ve köşeli parantezleri koruyun. Kaydetmeden önce düğümü bir kez Execute step ile çalıştırırsanız sözdizimi hatası hemen görünür.

## Doldurmanız gereken yerler

Dosya kişiye özel değer, credential veya instance ID'si içermez; aşağıdaki alanlar yer tutucu olarak gelir.

| Düğüm | Alan | Yer tutucu | Ne girilir |
| --- | --- | --- | --- |
| Report Settings | emailFrom | `vuln-intel@example.com` | SMTP hesabınızın gönderebildiği adres |
| Report Settings | emailTo | `soc-team@example.com` | Alıcılar, virgülle ayrılmış |
| Report Settings | telegramChatId | `REPLACE_WITH_TELEGRAM_CHAT_ID` | Kişi veya grup chat ID (grup: -100…) |
| Report Settings | socEnv | `Örnek Splunk index'leri` | SPL/Sigma için kendi index ve sourcetype adlarınız |
| Inventory Registry | INVENTORY | `9 örnek ürün` | Kendi envanteriniz |
| Email - CVE Brief | From / To | `cs541@example.com / soc-team@example.com` | CS541 e‑postasının adresleri |
| Cache Appendix (Bulten) | Data table | `boş, düğüm kapalı` | data/appendix_cache.csv ile tabloyu oluşturun (Create Data table → Import CSV), düğümde seçip etkinleştirin |
| Teams - Critical Alert | Team / Channel ID | `REPLACE_WITH_…` | Varsayılan olarak kapalı; kullanacaksanız doldurup etkinleştirin |

<a name="envanter"></a>

## Envanter: raporu sizin yapan kısım

Yalnızca `Inventory Registry` düğümündeki ürünleri etkileyen CVE'ler raporlanır. Her ürün bir satırdır.

CPE token'ını [NVD CPE aramasında](https://nvd.nist.gov/products/cpe/search) bulun. `cpe:2.3:o:fortinet:fortios:7.4.3:…` için envantere yalnızca `fortinet:fortios` yazılır. Ürün farklı adlarla kayıtlıysa hepsini ekleyin.

Eşleşme ürün düzeyindedir; kurulu sürüm alanı yoktur. Raporda NVD'nin etkilenen sürüm aralığı gösterilir.

Gerçek envanterinizi herkese açık bir depoya koymayın.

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
| `cpe` | Evet | \["vendor:product", …\] | NVD CPE token'ları; eşleşmenin kanıtı |
| `keywords` | Hayır | \["kelime", …\] | CVE'nin henüz CPE'si yoksa açıklamada aranır; "doğrulanmadı" etiketi, en fazla HIGH |
| `internetFacing` | Evet | true / false | İnternete açık ürün önceliği yükseltir; CVSS ≥ 9 ise CRITICAL |
| `owner` | Evet | metin | Sorumlu ekip, raporda görünür |
| `criticality` | Evet | low / medium / high / critical | İş kritikliği; critical ve internete açık ise en az HIGH |
| `dataClassification` | Evet | Restricted / Confidential / Internal / Public | Raporda bağlam olarak gösterilir |

### Örnek envanter tablosu

Farklı ürün türlerinden 19 örnek satır; kendi ortamınıza göre değiştirin.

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

Aynı tablo, Inventory Registry düğümüne yapıştırılacak hâliyle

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

## Üretici (vendor) feed'leri

Envanterdeki ürünlerin üreticisi CPE token'ının ilk parçasıdır (`fortinet:fortios` → `fortinet`). Bir PSIRT bülteninde CVE numarası geçerse o CVE'ye "vendor patch/advisory yayınlandı" sinyali eklenir ve öncelik HIGH'a çıkabilir. Eşleşme yine envanterdeki CPE ile yapılır; vendor feed'i tek başına bir CVE'yi envanterinize bağlamaz.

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

### Yeni üretici feed'i eklemek

1. Envanterdeki CPE'lerin vendor öneklerini listeleyin (fortinet, vmware, citrix…).
2. Her üreticinin resmî PSIRT sayfasında RSS/Atom bağlantısını bulun.
3. Adresi test edin: yanıt XML olmalı ve kayıtlarda CVE numarası geçmeli. Geçmiyorsa eklemeyin.
4. Feed Registry içindeki vendor PSIRT bloğuna category: 'vendor-advisory' ile satır ekleyin.
5. Kaydedip Manual Trigger ile çalıştırın. Feed alınamazsa raporun Kaynak Durumu bölümünde adıyla uyarı çıkar.

Feed'te CVE numarası geçiyor mu?

```
curl -sL "https://vendor.example/security/rss.xml"   | grep -oE 'CVE-[0-9]{4}-[0-9]{4,7}' | sort -u | head
```

Feed Registry, vendor PSIRT bloğu

```
{ id: 'vmware-advisories', name: 'VMware Advisories',
  kind: 'rss', category: 'vendor-advisory',
  url: 'https://vendor.example/security/rss.xml', enabled: true },
```

<a name="kaynaklar"></a>

## CVE takip kaynakları

### Sabit API kaynakları

Kendi HTTP düğümleriyle çalışırlar. `Feed Registry` içinde de listelenirler ama yalnızca bilgi amaçlıdır; oradan açılıp kapatılmazlar.

| Kaynak | Düğüm | Ne sağlar | Değiştirebileceğiniz |
| --- | --- | --- | --- |
| NVD CVE API 2.0 | `NVD Window → NVD API Pull` | CVE evreni, CVSS, CWE, CPE, sürüm aralıkları | apiKey header'ı (hız sınırı); pencere süresi NVD Window kodunda |
| CISA KEV | `CISA KEV Catalog` | Aktif istismar kanıtı | — |
| FIRST EPSS | `EPSS Lookup` | İstismar olasılığı | — |
| OSV.dev | `OSV Lookup` | Açık kaynak paket etkisi | — |
| GitHub Advisories | `GitHub Advisories Lookup` | Paket advisory'leri | Authorization: Bearer \<GitHub token> header'ı |
| GitHub PoC araması | `GitHub PoC Repo Search` | Doğrulanmamış PoC adayları | Aynı |
| VulnCheck | `VulnCheck Enrichment` | VulnCheck KEV ve XDB exploit kayıtları | Header Auth credential; token yoksa akış devam eder |

### RSS feed kategorileri

Her feed satırında `id`, `name`, `kind: 'rss'`, `category`, `url` ve `enabled` bulunur. `category` yalnızca aşağıdakilerden biri olabilir; **başka bir değer yazılırsa feed hiçbir uyarı vermeden yok sayılır.**

| category | Dal | Rapora etkisi |
| --- | --- | --- |
| `public-exploit` | Exploit | Public exploit sinyali; EPSS ≥ 0.70 ile CRITICAL, tek başına HIGH. CVE NVD penceresinde olmasa da değerlendirilir. |
| `zero-day-advisory` | Exploit | Koordineli advisory (ZDI); exploit sayılmaz, ayrı not düşülür |
| `threat-intel` | Exploit | Gündemdeki CVE notu; exploit sayılmaz |
| `vendor-advisory` | Vendor | Vendor patch/advisory sinyali |
| `linux-security` | Vendor | Aynı, dağıtım bültenleri için |
| `devsecops-security` | Vendor | Aynı, CI/CD araçları için |
| `scanner-intelligence` | Scanner | Scanner plugin mevcut sinyali |
| `scanner-plugin` | Scanner | Aynı |

### Tanımlı diğer feed'ler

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

Feed kayıtlarında CVE numarası geçmelidir; akış CVE'leri başlık ve içerikten CVE-YYYY-NNNN kalıbıyla çıkarır. Feed'in lisansını kontrol edin.

<a name="cs541"></a>

## CS541

Tek bir CVE'yi NVD, KEV, EPSS ve GitHub PoC adaylarıyla birleştirip açıklar. Webhook çağrısında JSON yanıt ve e‑posta döner; n8n sohbet panelinde yalnızca sohbet yanıtı verir.

Webhook, Header Auth credential'ı atanmadan istek kabul etmez.

Webhook çağrısı

```
curl -H "X-API-Key: $WEBHOOK_SECRET" \
  "https://n8n.example.com/webhook/cs541?cve=CVE-2024-3400"
```

MIT lisansı © 2026 C541 Vuln Intel Suite [ceyhuncamli.medium.com](https://ceyhuncamli.medium.com) GitHub PoC sonuçları doğrulanmamış adaylardır; izole ortam dışında çalıştırmayın.