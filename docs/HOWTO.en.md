# Set up CS541 and check your first report

[Türkçe](HOWTO.md) · **English**

Start with a test inbox. Once you’ve checked the results and the recipients, turn on hourly monitoring. [Back to the English README](../README.en.md)

> This guide and its examples are in English. The n8n workflow sends reports, Telegram messages and individual CVE responses in Turkish.

## 1. What you need

Start with self-hosted n8n 2.x, an SMTP account and an Anthropic API key for the default setup. Connect Ollama for individual CVE lookups. Telegram and VulnCheck are optional. The default single-CVE model is `gpt-oss:120b`. Select a model installed on your Ollama server.

Your n8n instance needs outbound access to the sources you enable, including NVD, CISA, FIRST, OSV, GitHub, VulnCheck and the RSS feeds in `Feed Registry`. Check connectivity to your model provider, SMTP server and any messaging services you use.

## 2. Start n8n

Skip this step if you already have a working instance. For a local Docker test, the following example uses the Istanbul time zone and binds the editor to localhost.

```bash
docker volume create n8n_data
docker run -d --name n8n -p 127.0.0.1:5678:5678 \
  -e GENERIC_TIMEZONE="Europe/Istanbul" -e TZ="Europe/Istanbul" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Open `http://localhost:5678` and create the owner account. If you configure a remote webhook, use your HTTPS endpoint and set `WEBHOOK_URL` to its external address.

## 3. Import the workflow

In n8n, go to **Workflows → Add workflow → Import from File**. Select [the JSON file](../workflow/cs541-vuln-intel-suite.json). Alternatively, run one of these options from the repository root.

```bash
n8n import:workflow --input=workflow/cs541-vuln-intel-suite.json

# For a Docker container named n8n
docker cp workflow/cs541-vuln-intel-suite.json n8n:/tmp/
docker exec -it n8n n8n import:workflow --input=/tmp/cs541-vuln-intel-suite.json
```

The workflow starts inactive. Leave `Cache Appendix (Bulten)` and `Teams - Critical Alert` disabled unless you configure them.

## 4. Connect your accounts

Create credentials under **Credentials → Add credential**, then assign them to the corresponding nodes. Keep secrets in n8n’s credential store.

| Node | Credential | What to set |
|---|---|---|
| `Anthropic Chat Model` and `Anthropic Chat Model1` | Anthropic API | Use the key for your selected account. |
| `Email - Vuln Report` and `Email - CVE Brief` | SMTP | Set the mail server, port, encryption and account details. |
| `Telegram - Critical Alert` | Telegram API | Use the token for your bot. Add it to the test chat before sending. |
| `Ollama Chat Model` | Ollama API | Use an address reachable from n8n. On a shared Docker network this might be `http://ollama:11434`. |
| `VulnCheck Enrichment` | Header Auth | Use the `Authorization` header with a bearer token. Without it this lookup can fail while other sources continue. |
| `Webhook` | Header Auth | Configure a header such as `X-API-Key` with a unique random secret. Clients must supply the same header. |

If you hit API limits, review credentials on `NVD API Pull` and the GitHub request nodes. Use the NVD `apiKey` header and GitHub bearer authentication as appropriate. Disable any unused optional notification nodes before testing.

## 5. Set the recipients

| Node | Field | Default or example | What to change |
| --- | --- | --- | --- |
| Report Settings | emailFrom | vuln-intel@example.com | A sender address allowed by your SMTP account |
| Report Settings | emailTo | soc-team@example.com | Recipients, separated by commas |
| Report Settings | telegramChatId | REPLACE_WITH_TELEGRAM_CHAT_ID | Your Telegram chat ID. Group IDs start with -100. |
| Report Settings | socEnv | Sample Splunk indexes | Your index and sourcetype names for SPL and Sigma |
| Inventory Registry | INVENTORY | 9 sample products | Your product list |
| Email - CVE Brief | From / To | cs541@example.com / soc-team@example.com | Sender and recipient for single CVE requests |
| Cache Appendix (Bulten) | Data table | Empty, disabled | Import data/appendix_cache.csv, select the table and enable the node. |
| Teams - Critical Alert | Team / Channel ID | REPLACE_WITH_… | Enter both IDs before enabling the node. |

Set `includeDetectionQueries` to `false` if you don’t need SPL or Sigma examples. Use `includeMitre` for ATT&CK mappings. Check generated queries for placeholders such as `<kaynak_adi>` and verify actual source names in `socEnv`.

## 6. Build a small inventory

Start with one product in `Inventory Registry`. Look up its vendor and product identifiers in NVD and set `internetFacing` and `criticality` to match your environment. See the [inventory guide](INVENTORY.en.md) for all seven fields and 19 examples.

## 7. Choose your sources

Update API settings in their individual HTTP nodes. Add RSS entries to `FEEDS` in `Feed Registry`. The workflow skips unknown categories. Check the [supported categories](INVENTORY.en.md#rss-categories) before testing.

## 8. Optional connections

- **Report cache.** Create an n8n Data Table named `appendix_cache`. Import [the CSV](../data/appendix_cache.csv), set `reports_generated` and `matched` to numeric values and use strings elsewhere. Select this table in `Cache Appendix (Bulten)` before enabling the node.
- **Teams.** Set the team ID, channel ID and credentials before enabling `Teams - Critical Alert`.
- **Errors.** Select your existing error workflow in **Workflow Settings → Error Workflow** if you use one.

## 9. Run a test and enable the schedule

1. Check your recipients. **Manual Trigger → Execute workflow** reviews the last 36 hours and can send real notifications. It leaves the scheduled notification history and analysis cache unchanged.
2. Inspect `Correlate + Stack Filter` for matches. Check the email inbox and Telegram chat if enabled.
3. Check `Execution Logger` for `completed`, `no_report` or `completed_with_source_errors`. Read `reason` and the source errors alongside the status.
4. Activate the workflow to start hourly checks.

Each scheduled NVD request looks back two hours before the last complete successful fetch, up to a maximum of 36 hours. The workflow keeps state in n8n workflow static data. Within four hours, a previously reported CVE may appear alongside new matches with a ↺ symbol. Analyses are cached for 72 hours using the CVE ID and last modification date.

If there are no new findings or core source errors, you won’t get an email. A CVE more than 30 days old can resurface after a recent KEV listing, new exploit evidence, a CVSS change or its first CPE match.

## 10. Read the Turkish report

[Open the translated example](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/report.en.html) and compare it with the [original report](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/ornek-rapor.html).

| Label in the report | Meaning |
|---|---|
| Temel Metrikler | Counts for the scan, inventory matches and new findings |
| En yüksek öncelik | Highest priority in this report |
| Yönetici Özeti ve Bulgular | Executive summary and prioritized findings |
| Detaylı Teknik Analiz | Product, ownership, version ranges, evidence and suggested actions |
| Diğer Yeni Eşleşmeler | New matches beyond the 25 detailed analyses |
| Kaynak Durumu | Errors and warnings from data sources |

CS541 matches products. It can’t see which version you have installed. Compare your version with the affected range in the report before you act. Review field names and detection logic before relying on generated SPL or Sigma examples.

## 11. Before sharing an export

Start with test recipients and sample products. Review what your model provider receives before adding your inventory. The default analysis can include product names, internet exposure, business criticality, data classifications and SIEM source names. Use a team name in `owner`.

Check all code nodes, email addresses, chat identifiers, inventory values, credential references, instance and project identifiers, cached URLs and pinned data. Share only a sanitized copy. Preserve your working instance.

## 12. Troubleshooting

| Symptom | What to check |
|---|---|
| Missing Data Table | Select a table or disable `Cache Appendix (Bulten)`. |
| No email | Read the logger’s status and reason. Compare CPE codes with NVD and check the SMTP sender address. |
| No matches during manual testing | Verify the inventory and check the counts in `Correlate + Stack Filter`. |
| Telegram reports a missing chat | Verify the chat ID and check whether the bot has joined. |
| NVD returns 403 or 503 | Review rate limits, API credentials and availability. An outage longer than 36 hours may leave a coverage gap. |
| RSS or VulnCheck warning | Check the feed URL or bearer token. An unavailable source can leave evidence incomplete. |
| Webhook rejects a request | Match the header name and value to the Header Auth credential. |
| “Otomatik analiz üretilemedi” | Check the model, quota, credentials and JSON response format. |
| Part of a long email is missing | Open the full message in your mail client. |

## 13. Model and language settings

The default analysis and executive summary use Anthropic chat model nodes. A replacement model must return the expected JSON schema for the analysis. Select a locally available Ollama model for `CS541 Agent`. Choosing English on the website changes the documentation language only.
