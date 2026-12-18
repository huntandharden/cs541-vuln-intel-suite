# CS541 Vuln Intel Suite

**Önce hangi açığı kapatalım?**

CS541, [n8n](https://n8n.io) üzerinde çalışan bir güvenlik açığı takip aracıdır. Kullandığınız ürünlerle ilgili güvenlik açıklarını her saat kontrol eder. Yeni bir açık bulduğunda önce hangi ürüne bakmanız gerektiğini ve nedenini Türkçe bir e-postayla açıklar. Kısa özeti Telegram’dan da alabilirsiniz.

[Projeyi inceleyin](https://huntandharden.github.io/cs541-vuln-intel-suite/) · [Örnek raporu açın](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/ornek-rapor.html) · [Kurulum kılavuzu](docs/HOWTO.md) · [n8n iş akışı](workflow/cs541-vuln-intel-suite.json)

## 412 kayıt arasından neden FortiGate öne çıktı?

Örnek raporda son 36 saatte yayımlanan veya güncellenen 412 kayıttan yalnızca 5’i envanterdeki ürünlerle eşleşiyor. Listenin başında FortiGate var. Cihaz internete açık ve CISA bu açığın saldırılarda kullanıldığını doğrulamış.

**Peki, sizin cihazınız da risk altında mı?** CS541 hangi ürünün etkilendiğini gösterir ama cihazınızda hangi sürümün kurulu olduğunu bilemez. Önce kurulu sürümünüzü rapordaki sürüm aralığıyla karşılaştırın.

[![Örnek raporda 412 CVE kaydından beşi envanterle eşleşiyor.](docs/images/ornek-rapor-ozet.png)](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/ornek-rapor.html)

*Bu raporun verileri örnektir. CVE numaraları ve öneriler gerçek bir güvenlik duyurusuna ait değildir.*

## Raporu nasıl kullanabilirsiniz?

- **Önce listeye bakın.** Hangi ürünün internete açık olduğunu, sorumlu ekibi ve öncelik sırasını kontrol edin.
- **Sonra ayrıntıları inceleyin.** [Teknik analizde](docs/images/ornek-rapor-detay.png) etkilenen sürümleri, istismar durumunu ve alabileceğiniz önlemleri bulabilirsiniz. İsteğe bağlı SPL sorgularını ve Sigma kurallarını kendi günlük alanlarınıza göre doğrulayın.
- **Masanızdan uzaktaysanız** [Telegram özeti](docs/images/telegram-ozet.png) ile hangi bulguların öne çıktığını görebilirsiniz.

## İlk raporunuzu alın

Saatlik rapor için kendi sunucunuzda çalışan n8n 2.x, bir SMTP hesabı ve varsayılan ayarlarla bir Anthropic API anahtarı gerekir. Tek bir CVE’yi sorgulamak isterseniz Ollama bağlantısını da kurun. Telegram ve VulnCheck isteğe bağlıdır.

1. **İş akışını içe aktarın.** n8n’de Import from File seçeneğiyle [iş akışı dosyasını](workflow/cs541-vuln-intel-suite.json) açın.
2. **Bağlantıları kurun.** Rapor için Anthropic ve SMTP hesaplarını bağlayın. Kullanacağınız diğer hizmetleri kurulum kılavuzundan seçin.
3. **Alıcıları belirleyin.** Report Settings içinde test adresinizi ve Telegram sohbet kimliğini girin. Tekil sorgular için Email - CVE Brief adreslerini ayrıca ayarlayın.
4. **Ürünlerinizi ekleyin.** Inventory Registry içindeki dokuz örneği kendi ürünlerinizle değiştirin. İlk denemede tek bir ürün yeterli.
5. **İlk raporu deneyin.** Manual Trigger ile son 36 saati kontrol edin. Eşleşme varsa raporun doğru kişilere gittiğinden emin olun.
6. **Saatlik takibi başlatın.** Sonuçları kontrol ettikten sonra iş akışını etkinleştirin. CS541 bundan sonra her saat çalışır.

> İlk denemede örnek envanteri ve bir test adresini kullanın. Gerçek verilerle çalışmadan önce Anthropic’e gönderilen ürün adlarını, internete açıklık bilgisini, iş açısından önem düzeyini, veri sınıfını ve SIEM kaynak adlarını gözden geçirin. `owner` alanına kişi adı yerine ekip adı yazın.

[Envanter ve kaynak kılavuzu](docs/ENVANTER_VE_KAYNAKLAR.md) · [Örnek ayarlar ve öncelik kuralları](cs541-vuln-intel-suite.md)

## Hangi durumda bildirim gelir?

CS541, NVD kayıtlarını ürün listenizle karşılaştırır. CVE kaydında ürün kodu (CPE) yoksa açıklamadaki kelimelere bakar ve bu tür eşleşmeleri **doğrulanmadı** diye işaretler. Bu bulgular en fazla yüksek öncelik alır.

Yeni bir eşleşme yoksa saatlik e-posta gelmez. NVD veya KEV gibi ana kaynaklara erişilemediğinde eksik veriden haberdar olmanız için uyarı gelebilir. Her raporda en fazla 25 bulgu ayrıntılı incelenir. Kalan yeni bulguları **Diğer Yeni Eşleşmeler** tablosunda bulabilirsiniz.

![Saatlik takip ve tekil CVE sorgusunun adımları](docs/images/mimari.png)

## Tek bir CVE’yi nasıl sorgularım?

Aklınızda belirli bir açık varsa saatlik raporu beklemenize gerek yok. CVE numarasını n8n sohbetine yazın. CS541, NVD ve CISA kayıtlarını, EPSS puanını ve GitHub’daki olası örnekleri bir araya getirip Türkçe açıklar. Sohbet üzerinden sorduğunuzda yanıtı aynı ekranda görürsünüz. Webhook kullanırsanız CS541 hem JSON yanıtı döndürür hem de ayarladığınız adrese e-posta gönderir.

Webhook için `Header Auth` ayarını yapın. Aşağıdaki örnekte sunucu adresini, anahtarınızı ve CVE numarasını kendi değerlerinizle değiştirin.

```bash
curl -H "X-API-Key: $WEBHOOK_SECRET" \
  "https://n8n.example.com/webhook/cs541?cve=CVE-2024-3400"
```

## Paylaşmadan önce

n8n’den dışa aktardığınız dosyada e-posta adresleri, sohbet kimlikleri ve ürün listeniz kalabilir. [Paylaşım öncesi kontrolleri](docs/HOWTO.md#11-kendi-kopyanızı-paylaşmadan-önce) uygulayın. GitHub’da bulunan örnek kodları doğrulanmış istismar kanıtı olarak değerlendirmeyin. Bunları yalnızca izole bir ortamda inceleyin.

## English summary

CS541 checks new and updated CVEs against your product inventory every hour. It highlights which findings deserve attention first and explains why in a Turkish email report. You can also receive a Telegram summary or ask about a single CVE in n8n. Check the installed version before deciding whether a finding applies.

## Lisans

[MIT](LICENSE) © 2026 CS541 Vuln Intel Suite · Yazılar: <https://ceyhuncamli.medium.com>
