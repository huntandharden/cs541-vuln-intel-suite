# CS541 Vuln Intel Suite

[Türkçe](README.md) · **English**

<p><a href="https://huntandharden.github.io/cs541-vuln-intel-suite/index.en.html"><picture>
  <source media="(max-width: 640px)" srcset="docs/images/cs541-square-en.png">
  <img src="docs/images/cs541-wide-en.png" width="100%" alt="CS541 Vuln Intel Suite. Which vulnerability should we fix first? Sample report with 412 CVEs, 5 matches and 1 critical finding.">
</picture></a></p>

CS541 is an [n8n](https://n8n.io) workflow that checks new and updated CVEs against the products you use. When it finds a match, it tells you which product to check first and why. You can read the full report by email or get the highlights on Telegram.

[Explore CS541](https://huntandharden.github.io/cs541-vuln-intel-suite/index.en.html) · [Read the sample report](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/report.en.html) · [Setup guide](docs/HOWTO.en.md) · [Workflow JSON](workflow/cs541-vuln-intel-suite.json)

> This guide and its examples are in English. The n8n workflow sends reports, Telegram messages and individual CVE responses in Turkish.

## Why did FortiGate come first out of 412 records?

Of the 412 CVEs in the sample report, only five match products in the inventory. FortiGate comes first because it faces the internet and the vulnerability appears in CISA’s Known Exploited Vulnerabilities catalog.

**Is your device affected?** CS541 matches products. It can’t see which version you have installed. Compare your version with the affected range in the report before you act.

[![English preview of a sample report with five inventory matches](docs/images/report-summary.en.png)](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/report.en.html)

*This example uses fictional CVEs and recommendations. It illustrates the report format.*

## How to read the report

- **Start with the findings table.** Look for exposed products and check the priority. Open the individual finding to see which team owns it.
- **Check the [technical details](docs/images/report-detail.en.png).** Review affected versions, exploitation evidence and suggested actions. If you use the optional Splunk queries or Sigma rules, check their logic and field names against your own logs.
- **Away from your desk?** The [Telegram summary](docs/images/telegram.en.png) shows which findings need attention first.

## Get your first report

Start with self-hosted n8n 2.x, an SMTP account and an Anthropic API key for the default setup. Connect Ollama for individual CVE lookups. Telegram and VulnCheck are optional.

1. **Import the workflow.** In n8n, select Import from File and open [the workflow JSON](workflow/cs541-vuln-intel-suite.json).
2. **Connect your accounts.** Set up Anthropic and SMTP first. The setup guide covers the optional services.
3. **Choose test recipients.** Set the email addresses and Telegram chat ID in Report Settings. Set separate addresses in Email - CVE Brief for webhook requests.
4. **Add your products.** Replace the nine examples in Inventory Registry with your products. One is enough for a first test.
5. **Run a test.** Use Manual Trigger to check the past 36 hours. If there’s a match, make sure the report reaches the right inbox.
6. **Turn on hourly checks.** Review the results and activate the workflow when you’re ready.

> Start with test recipients and sample products. Review what your model provider receives before adding your inventory. The default analysis can include product names, internet exposure, business criticality, data classifications and SIEM source names. Use a team name in `owner`.

[Inventory and data sources](docs/INVENTORY.en.md) · [Configuration examples and priority rules](cs541-vuln-intel-suite.en.md)

## When will I get an alert?

CS541 compares NVD entries with your inventory. If a CVE has no product identifiers (CPEs), it checks the description for keywords. It marks those matches as unverified and caps their priority at HIGH.

The hourly check sends a report for new findings or a core data source error. Each report includes up to 25 detailed analyses. Look for additional new matches in the table titled **Diğer Yeni Eşleşmeler**.

![Hourly reporting and single CVE lookup paths](docs/images/architecture.en.svg)

## Can I look up just one CVE?

Paste a CVE ID into n8n chat to get an explanation without waiting for the next report. CS541 checks NVD, CISA KEV, EPSS and potential GitHub proofs of concept. Chat replies stay in the conversation. Webhook requests return JSON and also send a separate email.

Set up `Header Auth` on the webhook. Replace the sample host and CVE ID and set `WEBHOOK_SECRET` in your environment.

```bash
curl -H "X-API-Key: $WEBHOOK_SECRET" \
  "https://n8n.example.com/webhook/cs541?cve=CVE-2024-3400"
```

## License

[MIT](LICENSE) © 2026 CS541 Vuln Intel Suite · Articles <https://ceyhuncamli.medium.com>
