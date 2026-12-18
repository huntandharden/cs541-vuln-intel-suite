# C541 Vuln Intel Suite: kurulum ve işletim kılavuzu

Bu kılavuz, iş akışını sıfırdan kurup ilk raporu almanızı ve sonra günlük işletimini anlatır. Genel bakış için [README](../README.md), envanter ve kaynak ayrıntıları için [ENVANTER_VE_KAYNAKLAR.md](ENVANTER_VE_KAYNAKLAR.md).

## İçindekiler
1. [Gereksinimler](#1-gereksinimler)
2. [n8n kurulumu](#2-n8n-kurulumu)
3. [İş akışını içe aktarma](#3-iş-akışını-içe-aktarma)
4. [Credential'lar](#4-credentiallar)
5. [Rapor ve bildirim ayarları](#5-rapor-ve-bildirim-ayarları)
6. [Envanter](#6-envanter)
7. [Feed'ler ve CVE kaynakları](#7-feedler-ve-cve-kaynakları)
8. [İsteğe bağlı bileşenler](#8-isteğe-bağlı-bileşenler)
9. [Deneme ve aktif etme](#9-deneme-ve-aktif-etme)
10. [Raporu okumak](#10-raporu-okumak)
11. [Kendi kopyanızı paylaşmadan önce](#11-kendi-kopyanızı-paylaşmadan-önce)
12. [Sorun giderme](#12-sorun-giderme)
13. [LLM ve dil](#13-llm-ve-dil)

---

## 1. Gereksinimler

| Bileşen | Zorunlu | Not |
|---|---|---|
| n8n 2.x, self‑hosted | Evet | Data Table ve LangChain (AI) düğümleri kullanılır. |
| Anthropic API anahtarı | Evet* | CVE analizi ve yönetici özeti. *Başka bir sohbet modeliyle değiştirilebilir ([13](#13-llm-ve-dil)). |
| SMTP hesabı | Evet | Rapor e‑postası. |
| Telegram bot | Hayır | Kısa özet bildirimi. |
| Ollama | Yalnızca CS541 için | Varsayılan model `gpt-oss:120b`; başka bir modelle değiştirilebilir. |
| VulnCheck token | Hayır | Token yoksa ilgili düğüm hata verir, akış devam eder. |
| NVD API anahtarı | Hayır | Önerilir; NVD hız sınırını yükseltir. |

**Ağ erişimi.** n8n'in şu adreslere HTTPS ile çıkabilmesi gerekir: `services.nvd.nist.gov`, `www.cisa.gov`, `api.first.org`, `api.osv.dev`, `api.github.com`, `api.vulncheck.com`, `api.anthropic.com`, SMTP sunucunuz, `api.telegram.org` ve `Feed Registry` içindeki RSS adresleri.

---

## 2. n8n kurulumu

n8n zaten kuruluysa bu adımı atlayın. Docker ile en kısa yol:

```bash
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE="Europe/Istanbul" -e TZ="Europe/Istanbul" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Ardından `http://localhost:5678` adresinden sahip hesabını oluşturun. CS541 webhook'unu dışarıdan çağıracaksanız n8n'i HTTPS arkasında yayımlayın ve `WEBHOOK_URL` ortam değişkenini dış adresinizle ayarlayın.

---

## 3. İş akışını içe aktarma

**Arayüzden:** *Workflows → Add workflow → … menüsü → Import from File* → `workflow/c541-vuln-intel-suite.json`.

**CLI ile:**
```bash
n8n import:workflow --input=workflow/c541-vuln-intel-suite.json
# Docker'da:
docker cp workflow/c541-vuln-intel-suite.json n8n:/tmp/
docker exec -it n8n n8n import:workflow --input=/tmp/c541-vuln-intel-suite.json
```

İçe aktarılan akış **kapalı** (inactive) gelir. İki düğüm de bilinçli olarak devre dışıdır: `Cache Appendix (Bulten)` ve `Teams - Critical Alert` ([8](#8-isteğe-bağlı-bileşenler)).

Tuvalin üst sırasındaki **🚀 Başlarken**, **⚙️ Rapor ve bildirim ayarları**, **📦 Envanter** ve **📡 Feed'ler** notları bu kılavuzun kısa hâlidir.

---

## 4. Credential'lar

Dosyada hiçbir credential bağlı değildir. n8n'de *Credentials → Add credential* ile oluşturup her düğümü açarak atayın.

| Düğüm(ler) | Credential türü | Nereden alınır / ne girilir |
|---|---|---|
| `Anthropic Chat Model`, `Anthropic Chat Model1` | Anthropic API | Anthropic Console → API Keys. Anahtarı yapıştırın. |
| `Email - Vuln Report`, `Email - CVE Brief` | SMTP | Kurumsal SMTP bilgileriniz. Gmail için: hesapta 2 adımlı doğrulamayı açın, *Uygulama şifresi* üretin; Host `smtp.gmail.com`, Port `465`, SSL/TLS açık, kullanıcı Gmail adresiniz, parola uygulama şifresi. |
| `Telegram - Critical Alert` | Telegram API | Telegram'da `@BotFather` → `/newbot` → verilen token. |
| `Ollama Chat Model` | Ollama API | Base URL: aynı Docker ağındaysa `http://ollama:11434`, aynı makinedeyse `http://host.docker.internal:11434` veya `http://localhost:11434`. |
| `VulnCheck Enrichment` | Header Auth | Name: `Authorization`, Value: `Bearer <VULNCHECK_TOKEN>`. Token VulnCheck hesabınızdan alınır. |
| `Webhook` | Header Auth | Name: ör. `X-API-Key`, Value: uzun rastgele bir değer, ör. `openssl rand -hex 32` çıktısı. CS541'i çağıran istemciler bu header'ı gönderir. |

**Telegram chat ID'si:** Bota bir mesaj yazın (grup için botu gruba ekleyip bir mesaj atın). Ardından tarayıcıda `https://api.telegram.org/bot<TOKEN>/getUpdates` adresini açın; `"chat":{"id": …}` değeri chat ID'dir. Grup ID'leri `-100` ile başlar.

**NVD API anahtarı (önerilir):** <https://nvd.nist.gov/developers/request-an-api-key> adresinden ücretsiz alın. `NVD API Pull` düğümünde *Send Headers* açın, Name `apiKey`, Value anahtarınız.

**GitHub token (isteğe bağlı):** Yoğun kullanımda GitHub API hız sınırına takılırsanız `GitHub Advisories Lookup` ve `GitHub PoC Repo Search` düğümlerine `Authorization: Bearer <token>` header'ı ekleyin. Yetki gerektirmeyen (public) bir token yeterlidir.

---

## 5. Rapor ve bildirim ayarları

`Report Settings` Code düğümünü açın:

```js
const SETTINGS = {
  includeDetectionQueries: true,   // CVE başına SPL + Sigma ve "Tespit / İnceleme" bölümü
  includeMitre: true,              // olası MITRE ATT&CK tekniği
  socEnv: {                        // SPL/Sigma'da kullanılacak gerçek index/sourcetype adlarınız
    web: 'index=web sourcetype=access_combined',
    firewall: 'index=network sourcetype=pan:traffic',
    // waf, proxy, windows, sysmon, edr, linux, vpn, asset …
  },
  emailFrom: 'vuln-intel@example.com',      // SMTP hesabınızın gönderebildiği adres
  emailTo: 'soc-team@example.com',          // birden fazla: 'a@example.com, b@example.com'
  telegramChatId: 'REPLACE_WITH_TELEGRAM_CHAT_ID'
};
```

- `socEnv` listesinde olmayan bir kaynak gerekirse model sorguda `<kaynak_adi>` yer tutucusu yazar. Splunk kullanmıyorsanız değerleri kendi SIEM'inizin sorgu önekleriyle değiştirin ya da `includeDetectionQueries: false` yapın (LLM'den bu alanlar hiç istenmez).
- CS541 e‑postasının adresleri ayrıdır: `Email - CVE Brief` düğümünde *From Email* ve *To Email*.
- `example.com` adresleri örnektir. Gönderimden önce bunları kendi test adreslerinizle değiştirin.

---

## 6. Envanter

`Inventory Registry` Code düğümündeki `INVENTORY` listesi raporun neyi kapsadığını belirler. Akış yalnızca buradaki ürünleri etkileyen CVE'leri raporlar.

```js
{ product: "Fortinet FortiGate", cpe: ["fortinet:fortios"], internetFacing: true,
  owner: "Network", criticality: "critical", dataClassification: "Confidential" },
```

- `cpe`: NVD CPE `vendor:product` token'ları. <https://nvd.nist.gov/products/cpe/search> üzerinden bulunur: `cpe:2.3:o:fortinet:fortios:7.4.3:…` için `fortinet:fortios`.
- `keywords` (isteğe bağlı): CVE'nin henüz CPE'si yoksa açıklamada aranır; bu eşleşmeler "doğrulanmadı" etiketi alır.
- `internetFacing`, `criticality`: önceliği doğrudan etkiler.

Alanların tamamı, 19 satırlık örnek envanter ve CPE bulma ipuçları: [ENVANTER_VE_KAYNAKLAR.md › Envanter](ENVANTER_VE_KAYNAKLAR.md#2-envanter).

---

## 7. Feed'ler ve CVE kaynakları

- **API kaynakları** (NVD, CISA KEV, EPSS, OSV, GitHub, VulnCheck) kendi düğümlerindedir; ek ayar gerekmez.
- **RSS feed'leri** `Feed Registry` içindeki `FEEDS` listesindedir. Yeni feed bir satırdır:
  ```js
  { id: 'vendor-psirt', name: 'Vendor PSIRT', kind: 'rss', category: 'vendor-advisory',
    url: 'https://vendor.example/security/rss.xml', enabled: true },
  ```
- `category` şu 8 değerden biri olmalıdır, aksi hâlde feed sessizce yok sayılır: `public-exploit`, `zero-day-advisory`, `threat-intel`, `vendor-advisory`, `linux-security`, `devsecops-security`, `scanner-intelligence`, `scanner-plugin`.
- Kullandığınız üreticilerin PSIRT feed'lerini eklemek "vendor patch" sinyali kazandırır.

Kategori tablosu, tanımlı feed'ler ve üretici feed'i ekleme adımları: [ENVANTER_VE_KAYNAKLAR.md › Üretici feed'leri](ENVANTER_VE_KAYNAKLAR.md#3-üretici-vendor-envanteri-ve-psirt-feedleri).

---

## 8. İsteğe bağlı bileşenler

### appendix_cache Data Table
Rapor HTML'ini bir Data Table'a yazar; raporu başka bir bülten akışına eklemek için kullanılır. Düğüm kapalı gelir, çünkü tablo seçilmemiş bir Data Table düğümü açıkken n8n akışı hiç başlatmaz.

1. n8n → projeniz → **Data tables** → sağ üstteki düğmenin açılır menüsü → **Create Data table**.
2. Ad: `appendix_cache` → **Import CSV** → `data/appendix_cache.csv`.
3. Sütun türü sorulursa: `reports_generated` ve `matched` number, diğerleri string.
4. `Cache Appendix (Bulten)` düğümünde tabloyu seçin → düğüme sağ tık → **Activate**.

### Microsoft Teams
`Teams - Critical Alert` kapalı gelir. Kullanacaksanız Microsoft Teams credential'ı atayın, *Team ID* ve *Channel ID* alanlarını doldurun ve düğümü etkinleştirin.

### Error Workflow
*Workflow Settings → Error Workflow* altında kendi hata bildirim akışınızı seçmeniz önerilir.

---

## 9. Deneme ve aktif etme

1. Workflow'u kaydedin ve **Manual Trigger** üzerinden *Execute workflow* deyin.
   - Manuel koşu son 36 saati tarar.
   - Bildirim penceresini ve analiz önbelleğini **değiştirmez**; aynı denemeyi istediğiniz kadar tekrarlayabilirsiniz.
2. Kontrol edin:
   - `Correlate + Stack Filter` çıktısında envanterle eşleşen kayıtlar var mı?
   - E‑posta ve Telegram geldi mi?
   - `Execution Logger` çıktısındaki `status`: `completed`, `no_report` (yeni bulgu yok) veya `completed_with_source_errors`.
3. Sonuç uygunsa sağ üstten workflow'u **Active** yapın. Saatlik koşu başlar.

**Zamanlanmış koşu davranışı**
- NVD penceresi son başarılı ve eksiksiz çekimden 2 saat öncesinden başlar (en fazla 36 saat).
- Yalnızca yeni bir bulgu veya NVD/KEV kaynak hatası varsa gönderim yapılır.
- Aynı CVE 4 saat içinde tekrar bildirilmez. Yayını 30 günden eski bir CVE yalnızca anlamlı bir değişiklikte raporlanır: son 7 günde KEV'e girmesi, yeni exploit sinyali, CVSS değişimi veya ilk envanter eşleşmesi.
- Koşu başına en fazla 25 CVE ayrıntılı analiz edilir; envanterle ilk kez eşleşen diğer CVE'ler "Diğer Yeni Eşleşmeler" tablosunda listelenir.
- Analizler `cveId + lastModified` ile 72 saat önbellekte tutulur.
- Kalıcı durum n8n *workflow static data* içinde tutulur ve yalnızca zamanlanmış koşularda güncellenir.

---

## 10. Raporu okumak

![Örnek rapor](images/ornek-rapor-ozet.png)

| Bölüm | İçerik |
|---|---|
| Temel metrikler | Taranan CVE, KEV, envanter eşleşmesi, ayrıntılı rapor, bu koşuda yeni, internete açık etkilenen |
| Kritiklik durumu | Rapordaki en yüksek öncelik |
| Yönetici özeti ve bulgular | LLM'in yazdığı kısa özet ve öncelik sıralı tablo |
| Ayrıntılı teknik analiz | CVE başına: etkilenen varlık ve sürüm aralığı, CPE doğrulaması, CVSS/EPSS, istismar durumu, sömürü değerlendirmesi, IOC/tespit, mitigasyon, MITRE, SPL ve Sigma |
| Diğer yeni eşleşmeler | 25 sınırını aşan yeni eşleşmeler, LLM analizi olmadan |
| Kaynak durumu | NVD/KEV hatası veya alınamayan feed varsa uyarı |

![CVE analiz kartı](images/ornek-rapor-detay.png)

- **CPE Doğrulama:** "NVD CPE eşleşmesi var" kanıta dayalıdır; "doğrulanmadı" anahtar kelime eşleşmesidir.
- **Etkilenen Sistem/Sürüm:** NVD'nin sürüm aralığıdır; kendi kurulu sürümünüzü siz doğrularsınız.
- **↺ işareti:** CVE son 4 saat içinde zaten bildirilmiş.
- SPL ve Sigma otomatik üretilir; çalıştırmadan önce alan adlarını doğrulayın.

Telegram özeti aynı bulguları tek mesajda listeler:

![Telegram özeti](images/telegram-ozet.png)

<sub>Görsellerdeki CVE numaraları ve analiz metinleri örnek veridir.</sub>

---

## 11. Kendi kopyanızı paylaşmadan önce

Bu paketteki e-posta adresleri ve envanter örnektir. İlk denemede test alıcıları kullanın. Gerçek verilerle çalıştırmadan önce Anthropic'e iletilen ürün, internete açıklık, kritiklik, veri sınıfı ve SIEM kaynak adlarını gözden geçirin. E-posta ve Telegram hedeflerini doğrulayın. CS541 sorgularında `owner` için kişi adı yerine ekip adı kullanın.

n8n dışa aktarımları credential sırlarını içermez; ancak credential ID'lerini, instance ID'sini, Data Table/proje ID'lerini ve Code düğümlerine yazdığınız her şeyi (e‑posta, chat ID, envanter) içerir.

1. `Report Settings`, `Inventory Registry` ve `Email - CVE Brief` içindeki gerçek değerleri yer tutucularla değiştirin.
2. JSON'dan `"credentials"` bloklarını, en üstteki `"id"`, `"versionId"`, `"meta"` alanlarını ve `pinData` içeriğini silin.
3. Kontrol edin:
   ```bash
   grep -nE '@[a-z0-9-]+\.[a-z]{2,}|"credentials"|instanceId|cachedResultUrl|Bearer [A-Za-z0-9]' workflow/*.json
   ```
   `@example.com` örnek adreslerinin dışındaki eşleşmeleri tek tek kontrol edin.

Envanterinizi açık bir depoda yayımlamak, kurumunuzun hangi ürünleri kullandığını ve hangilerinin internete açık olduğunu gösterir.

---

## 12. Sorun giderme

| Belirti | Olası neden ve çözüm |
|---|---|
| `Workflow execution cannot start … 'Cache Appendix (Bulten)' … "Data table" is required` | Düğüm etkin ama tablo seçilmemiş. Tabloyu seçin ya da düğümü devre dışı bırakın ([8](#8-isteğe-bağlı-bileşenler)). |
| Hiç e‑posta gelmiyor | Yeni bulgu olmayabilir; `Execution Logger` → `status: no_report` ve sebep. Envanterdeki CPE token'larını NVD ile karşılaştırın. |
| Manuel koşuda da eşleşme yok | Envanter boş veya CPE'ler hatalı. `Correlate + Stack Filter` çıktısındaki istatistiklere bakın. |
| `Email - Vuln Report` hatası | SMTP bilgileri veya `emailFrom` adresi SMTP hesabıyla uyuşmuyor. |
| Telegram `chat not found` | `telegramChatId` yanlış veya bot gruba eklenmemiş. |
| Raporda ⚠️ "Kaynak Durumu", NVD 403/503 | NVD hız sınırı veya geçici kesinti. NVD API anahtarı ekleyin; pencere bir sonraki başarılı koşuda telafi edilir. |
| Feed uyarısı | İlgili RSS adresi yanıt vermiyor. `Feed Registry` içinde `enabled: false` yapın veya yeni adres girin. |
| VulnCheck hatası | Token yok veya hatalı; akış devam eder. |
| Webhook 401/403 | `Webhook` düğümüne Header Auth credential'ı atanmamış veya istekteki header farklı. |
| Analiz metni "Otomatik analiz üretilemedi" | LLM hata verdi veya geçersiz JSON döndü. Model adı, kota ve credential'ı kontrol edin. |
| E‑posta kırpılmış görünüyor | Çok sayıda eşleşmede rapor uzar; bazı istemciler uzun iletileri kırpar. "Mesajın tamamını görüntüle" bağlantısını kullanın. |

---

## 13. LLM ve dil

- **Analiz ve yönetici özeti:** `Analysis LLM` ve `Exec Summary LLM` zincirlerine bağlı `Anthropic Chat Model` ve `Anthropic Chat Model1`. Bunları kaldırıp OpenAI, Azure OpenAI, Ollama vb. bir *Chat Model* düğümü bağlayabilirsiniz. Analiz LLM'i katı JSON döndürmelidir; şemayı bozan modellerde akış fallback metniyle devam eder.
- **CS541:** `CS541 Agent`'a bağlı `Ollama Chat Model`; model adını kendi sunucunuzdakiyle değiştirin.
- **Dil:** İstemler ve rapor Türkçedir. Başka bir dil için `Analysis LLM` istemini (alan tanımları `Prepare Analysis Queue` içinde), `Exec Summary LLM`, `CS541 Agent` istemlerini ve `Compose Consolidated Report` içindeki başlıkları çevirin.
