# C541 Vuln Intel Suite (CVE)

**Kendi envanterinizi etkileyen yeni CVE'ler, saatte bir, yalnızca gerektiğinde.**

C541 Vuln Intel Suite, yeni yayımlanan ve güncellenen CVE'leri saatte bir toplayan bir [n8n](https://n8n.io) iş akışıdır. CVE'leri **kendi ürün envanterinizle** eşleştirir, istismar sinyallerine göre önceliklendirir ve yalnızca **yeni ve sizi ilgilendiren** bir bulgu varsa tek bir HTML raporu e‑posta ile, kısa özetini de Telegram ile gönderir. Aynı dosyada, tek bir CVE'yi isteğe bağlı açıklayan **CS541** akışı da vardır (webhook + n8n sohbet paneli).

[Proje tanıtımı ve örnekler](c541-vuln-intel-suite.md)

![Mimari](docs/images/mimari.png)

> **English summary:** An n8n 2.x workflow that pulls new and updated CVEs from NVD every hour, correlates them with CISA KEV, EPSS, OSV, GitHub, VulnCheck and vendor/exploit RSS feeds, matches them against *your* asset inventory (NVD CPE), scores priority and, only when there is a new finding, sends one consolidated HTML report (LLM‑written per‑CVE analysis, optional SPL/Sigma and MITRE ATT&CK) by email and a short summary by Telegram. Prompts and report text are in Turkish. Personal values ship as placeholders; see [docs/HOWTO.md](docs/HOWTO.md).

---

## Örnek çıktı

| E‑posta raporu | Telegram özeti |
|---|---|
| ![Örnek rapor: özet](docs/images/ornek-rapor-ozet.png) | ![Örnek Telegram özeti](docs/images/telegram-ozet.png) |

CVE başına ayrıntılı analiz kartı (etkilenen varlık ve sürüm, istismar durumu, sömürü değerlendirmesi, IOC, mitigasyon, SPL ve Sigma): [docs/images/ornek-rapor-detay.png](docs/images/ornek-rapor-detay.png). Raporun tamamı tarayıcıda açılabilir: [docs/ornek/ornek-rapor.html](docs/ornek/ornek-rapor.html).

<sub>Görsellerdeki CVE numaraları, ürünler ve analiz metinleri örnek veridir.</sub>

---

## Öne çıkanlar

- **Envantere göre süzülmüş:** Yalnızca `Inventory Registry` içindeki ürünleri etkileyen CVE'ler raporlanır. Eşleşme NVD CPE `vendor:product` ile yapılır; CVE'nin henüz CPE'si yoksa anahtar kelime eşleşmesi "doğrulanmadı" etiketiyle devreye girer.
- **Gürültüsüz:** Her saat çalışır ama yalnızca yeni bir bulgu (ya da NVD/KEV kaynak hatası) olduğunda gönderim yapar. Aynı CVE 4 saat içinde tekrar bildirilmez; eski CVE'ler yalnızca anlamlı bir değişiklikte (KEV'e girme, yeni exploit, CVSS değişimi, ilk envanter eşleşmesi) yeniden gelir.
- **Hiçbir eşleşme kaybolmaz:** Bir koşuda en fazla 25 CVE ayrıntılı analiz edilir; envanterle ilk kez eşleşen diğer CVE'ler aynı raporda "Diğer Yeni Eşleşmeler" tablosunda listelenir.
- **Önceliklendirme:** CRITICAL / HIGH / MEDIUM / LOW. CISA KEV, VulnCheck KEV, public exploit, EPSS, CVSS, internete açıklık ve iş kritikliği birlikte değerlendirilir.
- **Hibrit rapor:** Biçim ve sayılar kodla üretilir; LLM yalnızca CVE başına analiz metnini ve yönetici özetini yazar. Analizler 72 saat önbellekte tutulur.
- **SOC'a hazır:** CVE başına sömürü değerlendirmesi, IOC/tespit önerisi, Splunk SPL, Sigma kuralı ve olası MITRE ATT&CK tekniği. Sorgular sizin index/sourcetype adlarınızla yazılır.
- **Genişletilebilir:** Yeni feed eklemek `Feed Registry` listesine bir satır, yeni ürün eklemek `Inventory Registry` listesine bir satırdır.

---

## Paket içeriği

```
c541-vuln-intel-suite/
├── README.md                        bu dosya
├── c541-vuln-intel-suite.md          proje tanıtımı ve örnekler
├── LICENSE                          MIT
├── workflow/
│   └── c541-vuln-intel-suite.json   n8n iş akışı (içe aktarılacak dosya)
├── data/
│   └── appendix_cache.csv           isteğe bağlı Data Table (Import CSV ile)
└── docs/
    ├── HOWTO.md                     adım adım kurulum ve işletim kılavuzu
    ├── ENVANTER_VE_KAYNAKLAR.md     envanter, üretici feed'leri ve CVE kaynakları
    ├── index.html                   GitHub Pages tanıtım sayfası
    ├── images/                      diyagram ve örnek çıktı görselleri
    └── ornek/ornek-rapor.html       örnek HTML rapor
```

---

## Hızlı başlangıç

**Gerekenler:** n8n 2.x (self‑hosted), bir Anthropic API anahtarı (başka bir sohbet modeliyle değiştirilebilir), SMTP hesabı. İsteğe bağlı: Telegram bot, VulnCheck token, CS541 için Ollama.

1. **İçe aktarın:** n8n → *Workflows → Import from File* → `workflow/c541-vuln-intel-suite.json`.
2. **Credential atayın:** Anthropic (2 düğüm), Ollama, SMTP (2 düğüm), Telegram, isteğe bağlı VulnCheck (Header Auth) ve Webhook (Header Auth).
3. **Yer tutucuları doldurun:** `Report Settings` içindeki `emailFrom`, `emailTo`, `telegramChatId`, `socEnv`; `Email - CVE Brief` içindeki gönderen ve alıcı.
4. **Envanterinizi girin:** `Inventory Registry` içindeki örnek 9 ürünü kendi ürünlerinizle değiştirin.
5. **Deneyin:** `Manual Trigger` ile çalıştırın. Manuel koşu son 36 saati tarar ve kalıcı duruma dokunmaz.
6. **Aktif edin:** Sonuç uygunsa workflow'u *Active* yapın; saatlik koşu başlar.

Her adımın ayrıntısı, credential'ların nereden alınacağı ve sorun giderme: **[docs/HOWTO.md](docs/HOWTO.md)**.
Envanter, üretici feed'leri ve CVE kaynakları: **[docs/ENVANTER_VE_KAYNAKLAR.md](docs/ENVANTER_VE_KAYNAKLAR.md)**.

Akışı n8n'de açtığınızda tuvalin üst sırasındaki **🚀 Başlarken**, **📦 Envanter** ve **📡 Feed'ler** notları aynı adımları özetler.

---

## Doldurmanız gereken yerler

| Düğüm | Alan | Gelen değer | Ne girilir |
|---|---|---|---|
| `Report Settings` | `emailFrom` | `vuln-intel@example.com` | SMTP hesabınızın gönderebildiği adres |
| `Report Settings` | `emailTo` | `soc-team@example.com` | Alıcı(lar), virgülle ayrılmış |
| `Report Settings` | `telegramChatId` | `REPLACE_WITH_TELEGRAM_CHAT_ID` | Kişi veya grup chat ID'si (grup: `-100…`) |
| `Report Settings` | `socEnv` | örnek Splunk index'leri | SPL/Sigma için kendi index ve sourcetype adlarınız |
| `Inventory Registry` | `INVENTORY` | 9 örnek ürün | Kendi envanteriniz |
| `Email - CVE Brief` | From / To | `cs541@example.com` / `soc-team@example.com` | CS541 e‑postasının adresleri |
| `Cache Appendix (Bulten)` | Data table | boş, düğüm kapalı | İsteğe bağlı: `data/appendix_cache.csv` ile tablo oluşturup seçin, düğümü etkinleştirin |
| `Teams - Critical Alert` | Team / Channel ID | `REPLACE_WITH_…`, düğüm kapalı | İsteğe bağlı: ID'leri girip etkinleştirin |

`example.com` adresleri örnektir. Gönderimden önce bunları kendi test adreslerinizle değiştirin.

---

## Nasıl çalışır

**Akış 1, saatlik rapor**

| Aşama | Düğümler | Ne yapar |
|---|---|---|
| Toplama | `NVD Window`, `NVD API Pull`, `CISA KEV Catalog`, `Feed Registry`, RSS okuyucuları | NVD'den son başarılı çekimden bu yana değişen CVE'ler (en fazla 36 sa), KEV kataloğu ve RSS sinyalleri |
| Eşleşme | `Correlate + Stack Filter` | Envanter CPE eşleşmesi; exploit, vendor ve scanner sinyallerinin CVE'ye bağlanması |
| Zenginleştirme | `EPSS Lookup`, `OSV Lookup`, `GitHub Advisories Lookup`, `GitHub PoC Repo Search`, `VulnCheck Enrichment` | İstismar olasılığı, paket etkisi, PoC adayları, VulnCheck KEV/XDB |
| Öncelik | `Priority Scoring` | CRITICAL / HIGH / MEDIUM / LOW ve gerekçeleri |
| Gönderim kuralı | `Prepare Analysis Queue`, `Has Findings?` | 4 saatlik bildirim penceresi, eski CVE filtresi, 25 ayrıntılı analiz sınırı |
| Analiz | `Loop Analysis`, `Use Cached Analysis?`, `Analysis LLM`, `Collect Analysis` | CVE başına katı JSON analiz, 72 sa önbellek |
| Rapor | `Exec Summary LLM`, `Compose Consolidated Report`, `Compose Short Briefing` | HTML e‑posta, Telegram özeti |
| Çıkış | `Email - Vuln Report`, `Telegram - Critical Alert`, `Cache Appendix (Bulten)`, `Execution Logger` | Gönderim ve koşu kaydı |

**Öncelik matrisi** (envanter eşleşmesi şartıyla)

| Seviye | Koşul |
|---|---|
| CRITICAL | CISA KEV veya VulnCheck KEV · public exploit ve EPSS ≥ 0.70 · CVSS ≥ 9 ve internete açık. Yalnızca NVD CPE ile doğrulanmış eşleşmede; anahtar kelime eşleşmesi en fazla HIGH olur. |
| HIGH | EPSS ≥ 0.50 · public exploit · vendor yaması · scanner eklentisi · kritik varlık ve internete açık |
| MEDIUM | Ürün envanterde, sinyal zayıf (doğrulanmamış GitHub PoC adayı burada not edilir) |
| LOW | Düşük sinyal |

**Akış 2, CS541**

```bash
curl -H "X-API-Key: $WEBHOOK_SECRET" \
  "https://n8n.example.com/webhook/cs541?cve=CVE-YYYY-NNNNN"
```

Tek bir CVE için NVD, CISA KEV, EPSS ve GitHub PoC adaylarını birleştirir, `CS541 Agent` ile açıklar. Webhook çağrısında JSON yanıt ve e‑posta döner; n8n sohbet panelinde yalnızca yanıt verir.

---

## Güvenlik notları

Bu paketteki e-posta adresleri ve envanter örnektir. İlk denemede test alıcıları kullanın. Gerçek verilerle çalıştırmadan önce Anthropic'e iletilen ürün, internete açıklık, kritiklik, veri sınıfı ve SIEM kaynak adlarını gözden geçirin. E-posta ve Telegram hedeflerini doğrulayın. CS541 sorgularında `owner` için kişi adı yerine ekip adı kullanın.

- Webhook, Header Auth credential'ı atanmadan istek kabul etmez.
- GitHub PoC sonuçları "doğrulanmamış aday" olarak gösterilir; bu depoları izole bir ortam dışında çalıştırmayın.
- n8n dışa aktarımları credential sırlarını içermez, ancak Code düğümlerine yazdığınız değerleri (e‑posta, chat ID, envanter) içerir. Kendi kopyanızı paylaşmadan önce [HOWTO › Paylaşmadan önce](docs/HOWTO.md#11-kendi-kopyanızı-paylaşmadan-önce) bölümüne bakın.
- Gerçek envanterinizi herkese açık bir depoya koymayın.

## Sınırlamalar

- Envanterde kurulu sürüm alanı yoktur; eşleşme ürün düzeyindedir. Rapor NVD'nin etkilenen sürüm aralığını gösterir.
- Rapor ve istemler Türkçedir.
- RSS sunmayan kaynaklar (Rapid7, Qualys, cvelistV5) kapsam dışıdır.
- Rapor HTML'i çok sayıda eşleşmede büyüyebilir; bazı e‑posta istemcileri uzun iletileri kırpar.

---

## Lisans

[MIT](LICENSE) © 2026 C541 Vuln Intel Suite · Yazılar: <https://ceyhuncamli.medium.com>

Tanıtım sayfası `docs/index.html` içindedir; GitHub'da *Settings → Pages → Branch: main, Folder: /docs* seçilerek yayımlanır.
