# CS541 kurulumu ve günlük kullanım

**Türkçe** · [English](HOWTO.en.md)

Önce bir test adresine örnek rapor gönderin. Ürün eşleşmelerini ve alıcıları kontrol ettikten sonra saatlik takibi açın. Projeyi ilk kez görüyorsanız [README](../README.md) ile başlayabilirsiniz.

## İçindekiler
1. [Gereksinimler](#1-gereksinimler)
2. [n8n kurulumu](#2-n8n-kurulumu)
3. [İş akışını içe aktarma](#3-iş-akışını-içe-aktarma)
4. [Hesap bağlantıları](#4-hesap-bağlantıları)
5. [Rapor ve bildirim ayarları](#5-rapor-ve-bildirim-ayarları)
6. [Envanter](#6-envanter)
7. [Bültenler ve CVE kaynakları](#7-bültenler-ve-cve-kaynakları)
8. [İsteğe bağlı bileşenler](#8-isteğe-bağlı-bileşenler)
9. [İlk rapor ve saatlik takip](#9-ilk-rapor-ve-saatlik-takip)
10. [Raporu okumak](#10-raporu-okumak)
11. [Kendi kopyanızı paylaşmadan önce](#11-kendi-kopyanızı-paylaşmadan-önce)
12. [Sorun giderme](#12-sorun-giderme)
13. [Model ve dil ayarları](#13-model-ve-dil-ayarları)

---

## 1. Gereksinimler

| Bileşen | Zorunlu | Not |
|---|---|---|
| n8n 2.x, self‑hosted | Evet | Data Table ve LangChain (AI) düğümleri kullanılır. |
| Anthropic API anahtarı | Evet* | CVE analizi ve yönetici özeti. *Başka bir sohbet modeliyle değiştirilebilir ([13](#13-model-ve-dil-ayarları)). |
| SMTP hesabı | Evet | Rapor e‑postası. |
| Telegram bot | Hayır | Kısa özet bildirimi. |
| Ollama | Yalnızca CS541 için | Varsayılan model `gpt-oss:120b`; başka bir modelle değiştirilebilir. |
| VulnCheck token | Hayır | Token yoksa ilgili düğüm hata verir, akış devam eder. |
| NVD API anahtarı | Hayır | Önerilir; NVD hız sınırını yükseltir. |

**Ağ erişimi.** n8n'in şu adreslere HTTPS ile çıkabilmesi gerekir: `services.nvd.nist.gov`, `www.cisa.gov`, `api.first.org`, `api.osv.dev`, `api.github.com`, `api.vulncheck.com`, `api.anthropic.com`, SMTP sunucunuz, `api.telegram.org` ve `Feed Registry` içindeki RSS adresleri.

---

## 2. n8n kurulumu

n8n zaten kuruluysa bir sonraki adıma geçin. Docker kullanıyorsanız aşağıdaki komutlarla başlayabilirsiniz.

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

n8n’de **Workflows → Add workflow → … → Import from File** yolunu izleyin. `workflow/cs541-vuln-intel-suite.json` dosyasını seçin.

Komut satırını tercih ediyorsanız kurulumunuza uygun seçeneği kullanın.
```bash
n8n import:workflow --input=workflow/cs541-vuln-intel-suite.json
# Docker'da:
docker cp workflow/cs541-vuln-intel-suite.json n8n:/tmp/
docker exec -it n8n n8n import:workflow --input=/tmp/cs541-vuln-intel-suite.json
```

İş akışı başlangıçta kapalıdır. `Cache Appendix (Bulten)` ve `Teams - Critical Alert` isteğe bağlıdır. Bu hizmetleri kullanmayacaksanız iki düğümü de kapalı bırakın.

n8n ekranının üst kısmında ilk kurulum, bildirimler, envanter ve kaynaklar için kısa notlar bulabilirsiniz.

---

## 4. Hesap bağlantıları

Pakette kayıtlı hesap bilgisi yok. **Credentials → Add credential** ile kullanacağınız bağlantıları oluşturun. Ardından aşağıdaki düğümlerde ilgili bağlantıyı seçin.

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
- Tek bir CVE sorguladığınızda kullanılacak adresleri `Email - CVE Brief` düğümünün *From Email* ve *To Email* alanlarına girin.
- `example.com` adresleri örnektir. Gönderimden önce bunları kendi test adreslerinizle değiştirin.

---

## 6. Envanter

`Inventory Registry` Code düğümündeki `INVENTORY` listesi raporun neyi kapsadığını belirler. Akış yalnızca buradaki ürünleri etkileyen CVE'leri raporlar.

```js
{ product: "Fortinet FortiGate", cpe: ["fortinet:fortios"], internetFacing: true,
  owner: "Network", criticality: "critical", dataClassification: "Confidential" },
```

- [NVD’de ürünü arayın](https://nvd.nist.gov/products/cpe/search). `cpe` alanına yalnızca üretici ve ürün kodunu yazın. FortiOS için bu değer `fortinet:fortios` olur.
- `keywords` (isteğe bağlı): CVE'nin henüz CPE'si yoksa açıklamada aranır; bu eşleşmeler "doğrulanmadı" etiketi alır.
- `internetFacing`, `criticality`: önceliği doğrudan etkiler.

19 örneği ve ürün kodlarını nasıl bulacağınızı [envanter kılavuzunda](ENVANTER_VE_KAYNAKLAR.md#2-envanter) görebilirsiniz.

---

## 7. Bültenler ve CVE kaynakları

- NVD, CISA KEV, EPSS, OSV, GitHub ve VulnCheck bağlantılarını ilgili HTTP düğümlerinde yönetin.
- Yeni bir RSS kaynağı eklemek için `Feed Registry` içinde `FEEDS` listesini açın. Aşağıdaki örneği kendi kaynağınıza uyarlayın.
  ```js
  { id: 'vendor-psirt', name: 'Vendor PSIRT', kind: 'rss', category: 'vendor-advisory',
    url: 'https://vendor.example/security/rss.xml', enabled: true },
  ```
- `category` şu 8 değerden biri olmalıdır, aksi hâlde CS541 bu kaynağı atlar: `public-exploit`, `zero-day-advisory`, `threat-intel`, `vendor-advisory`, `linux-security`, `devsecops-security`, `scanner-intelligence`, `scanner-plugin`.
- Üreticilerin güvenlik bültenleri, hangi açıklar için duyuru yayımlandığını gösterir.

[Envanter ve kaynak kılavuzunda](ENVANTER_VE_KAYNAKLAR.md) desteklenen kategorileri ve üretici bültenlerini bulabilirsiniz.

---

## 8. İsteğe bağlı bileşenler

### appendix_cache Data Table
Raporu başka bir bültende de kullanacaksanız bu tabloya kaydedebilirsiniz. Tabloyu oluşturana kadar ilgili düğümü kapalı bırakın.

1. n8n → projeniz → **Data tables** → sağ üstteki düğmenin açılır menüsü → **Create Data table**.
2. Ad: `appendix_cache` → **Import CSV** → `data/appendix_cache.csv`.
3. Sütun türü sorulursa: `reports_generated` ve `matched` number, diğerleri string.
4. `Cache Appendix (Bulten)` düğümünde tabloyu seçin → düğüme sağ tık → **Activate**.

### Microsoft Teams
`Teams - Critical Alert` kapalı gelir. Kullanacaksanız Microsoft Teams credential'ı atayın, *Team ID* ve *Channel ID* alanlarını doldurun ve düğümü etkinleştirin.

### Error Workflow
*Workflow Settings → Error Workflow* altında kendi hata bildirim akışınızı seçmeniz önerilir.

---

## 9. İlk rapor ve saatlik takip

1. İş akışını kaydedin. Test alıcılarını kontrol edin ve **Manual Trigger** üzerinden **Execute workflow** seçeneğini kullanın.
   - CS541 son 36 saatteki kayıtları inceler.
   - Deneme, bildirim geçmişini veya analiz önbelleğini değiştirmez. Eşleşme bulursa ayarladığınız adreslere gerçek bildirim gönderebilir.
2. Sonuçları aşağıdaki sorularla kontrol edin.
   - `Correlate + Stack Filter` çıktısında envanterle eşleşen kayıtlar var mı?
   - Eşleşme varsa rapor test adresine ulaştı mı? Telegram açıksa mesaj geldi mi?
   - `Execution Logger` çıktısındaki `status`: `completed`, `no_report` (yeni bulgu yok) veya `completed_with_source_errors`.
3. Sonuçlar beklediğiniz gibiyse iş akışını etkinleştirin. CS541 her saat çalışmaya başlar.

**Saatlik takip nasıl çalışır?**
- CS541, NVD kayıtlarını son eksiksiz güncellemenin iki saat öncesinden başlayarak inceler. En fazla 36 saat geriye gider.
- Yalnızca yeni bir bulgu veya NVD/KEV kaynak hatası varsa gönderim yapılır.
- Daha önce bildirilen bir açık, dört saat boyunca yeni bulguların yanında ↺ işaretiyle görünebilir. 30 günden eski bir açık, son yedi günde CISA KEV listesine eklendiyse, yeni bir istismar kodu çıktıysa, CVSS puanı değiştiyse veya ürünle ilk kez CPE üzerinden eşleştiyse yeniden gündeme gelebilir.
- Bir raporda en fazla 25 ayrıntılı analiz yer alır. Diğer yeni bulgular **Diğer Yeni Eşleşmeler** tablosunda görünür.
- Analizler `cveId + lastModified` ile 72 saat önbellekte tutulur.
- n8n, bildirim geçmişini ve analiz önbelleğini zamanlanmış çalıştırmalarda `workflow static data` alanında tutar.

---

## 10. Raporu okumak

![Örnek rapor](images/ornek-rapor-ozet.png)

| Bölüm | İçerik |
|---|---|
| Temel metrikler | Kaç kaydın tarandığını ve kaçının ürünlerinizle eşleştiğini gösterir. |
| En yüksek öncelik | İlk olarak hangi bulguları incelemeniz gerektiğini gösterir. |
| Yönetici özeti ve bulgular | LLM'in yazdığı kısa özet ve öncelik sıralı tablo |
| Teknik analiz | Etkilenen sürümler, istismar durumu, önlemler, MITRE ATT&CK eşleştirmesi ve örnek SPL ve Sigma kuralları |
| Diğer yeni eşleşmeler | 25 sınırını aşan yeni eşleşmeler, LLM analizi olmadan |
| Kaynak durumu | NVD/KEV hatası veya alınamayan feed varsa uyarı |

![CVE analiz kartı](images/ornek-rapor-detay.png)

- **Ürün eşleşmesi** için CPE koduna bakın. “Doğrulanmadı” ifadesi, eşleşmenin yalnızca açıklamadaki kelimelere dayandığını gösterir.
- **Sürüm kontrolünü** siz yapın. Kurulu sürümü NVD’nin verdiği aralıkla karşılaştırın.
- **↺ işareti:** CVE son 4 saat içinde zaten bildirilmiş.
- SPL ve Sigma otomatik üretilir; çalıştırmadan önce alan adlarını doğrulayın.

Telegram’da önce kısa özeti, ardından öne çıkan bulguları görürsünüz.

![Telegram özeti](images/telegram-ozet.png)

<sub>Görsellerdeki CVE numaraları ve analiz metinleri örnek veridir.</sub>

---

## 11. Kendi kopyanızı paylaşmadan önce

İlk denemede örnek envanteri ve bir test adresini kullanın. Gerçek verilerle çalışmadan önce Anthropic’e gönderilen ürün adlarını, internete açıklık bilgisini, iş açısından önem düzeyini, veri sınıfını ve SIEM kaynak adlarını gözden geçirin. `owner` alanına kişi adı yerine ekip adı yazın.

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
| E-posta gelmedi | `Execution Logger` içinde `status` ve `reason` alanlarına bakın. `no_report` görüyorsanız yeni bulgu olmayabilir. Ürün kodlarını NVD ile karşılaştırın. |
| Elle denediğimde de eşleşme yok | Envanter boş olabilir. `Correlate + Stack Filter` çıktısında kaç ürün ve kaç kayıt olduğunu kontrol edin. |
| `Email - Vuln Report` hatası | SMTP bilgileri veya `emailFrom` adresi SMTP hesabıyla uyuşmuyor. |
| Telegram `chat not found` | `telegramChatId` yanlış veya bot gruba eklenmemiş. |
| NVD 403 veya 503 hatası | Hız sınırına ulaşmış olabilirsiniz. API anahtarını kontrol edin. Kesinti uzarsa 36 saatten eski kayıtlar taramanın dışında kalabilir. |
| RSS uyarısı | İlgili RSS adresi yanıt vermiyor. `Feed Registry` içinde `enabled: false` yapın veya yeni adres girin. |
| VulnCheck hatası | Token yok veya hatalı; akış devam eder. |
| Webhook 401/403 | `Webhook` düğümüne Header Auth credential'ı atanmamış veya istekteki header farklı. |
| Analiz metni "Otomatik analiz üretilemedi" | LLM hata verdi veya geçersiz JSON döndü. Model adı, kota ve credential'ı kontrol edin. |
| E‑posta kırpılmış görünüyor | Çok sayıda eşleşmede rapor uzar; bazı istemciler uzun iletileri kırpar. "Mesajın tamamını görüntüle" bağlantısını kullanın. |

---

## 13. Model ve dil ayarları

- **Analiz ve yönetici özeti:** `Analysis LLM` ve `Exec Summary LLM` zincirlerine bağlı `Anthropic Chat Model` ve `Anthropic Chat Model1`. Bunları kaldırıp OpenAI, Azure OpenAI, Ollama vb. bir *Chat Model* düğümü bağlayabilirsiniz. Analiz LLM'i katı JSON döndürmelidir; şemayı bozan modellerde akış fallback metniyle devam eder.
- Tekil sorgular için `CS541 Agent` düğümüne bağlı `Ollama Chat Model` içinde sunucunuzda yüklü modeli seçin.
- **Dil:** İstemler ve rapor Türkçedir. Başka bir dil için `Analysis LLM` istemini (alan tanımları `Prepare Analysis Queue` içinde), `Exec Summary LLM`, `CS541 Agent` istemlerini ve `Compose Consolidated Report` içindeki başlıkları çevirin.
