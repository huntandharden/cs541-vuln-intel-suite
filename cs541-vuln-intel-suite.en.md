# CS541 Vuln Intel Suite

[Türkçe](cs541-vuln-intel-suite.md) · **English**

**Which vulnerability should we fix first?**

CS541 checks new and updated CVEs against your product inventory every hour. When it finds a match, it explains what to check first and why. Get the full report by email and a quick summary on Telegram.

[English website](https://huntandharden.github.io/cs541-vuln-intel-suite/index.en.html) · [Setup guide](docs/HOWTO.en.md) · [n8n workflow](workflow/cs541-vuln-intel-suite.json) · [Sample report](https://huntandharden.github.io/cs541-vuln-intel-suite/ornek/report.en.html)

> This guide and its examples are in English. The n8n workflow sends reports, Telegram messages and individual CVE responses in Turkish.

## What should you check first?

Of the 412 CVEs in the sample report, only five match products in the inventory. FortiGate comes first because it faces the internet and the vulnerability appears in CISA’s Known Exploited Vulnerabilities catalog.

CS541 matches products. It can’t see which version you have installed. Compare your version with the affected range in the report before you act.

![Translated sample report with five inventory matches](docs/images/report-summary.en.png)

*The records and recommendations in this example are fictional.*

## From a CVE to a decision

| Step | What happens |
| --- | --- |
| Sources | CS541 reads NVD records, CISA KEV and security bulletins. |
| Matching | It checks product codes (CPE) and flags matches based only on keywords. |
| Context | EPSS, OSV, GitHub and VulnCheck add evidence about each CVE. |
| Priority | CS541 weighs exploitation evidence, business impact and exposure. |
| Analysis | A language model explains each finding and suggests what to check. |
| Delivery | New matches or core data source errors trigger a report. |

![The hourly reporting and single CVE paths](docs/images/architecture.en.svg)

## What the team receives

The technical analysis identifies the product, responsible team, affected versions and potential next steps. Optional additions include MITRE ATT&CK mappings, Splunk SPL queries and Sigma rules. Verify the generated logic and the field names in your own environment.

![English example of a technical finding](docs/images/report-detail.en.png)

### A shorter update on Telegram

The message highlights the most urgent issue, then lists products and priorities. Check your email for the full analysis.

![Translated Telegram preview](docs/images/telegram.en.png)

## How priority works

| Level | Criteria |
| --- | --- |
| CRITICAL | Requires a CPE match and one of three conditions. The CVE appears in CISA KEV or VulnCheck KEV, public exploit code exists and EPSS is at least 70%, or an internet-facing product has a CVSS score of 9 or higher. |
| HIGH | An EPSS score of at least 50%, public exploit code, a vendor advisory or a scanner plugin can raise the priority to high. A business-critical product exposed to the internet also qualifies. Keyword matches can reach this level at most. |
| MEDIUM | The product matches, but there’s no stronger evidence. A potential proof of concept on GitHub alone won’t raise the priority. |
| LOW | Some records outside your inventory fall into this group. Only inventory matches appear in the hourly report. |

## When to expect a notification

If there are no new findings or core source errors, you won’t get an email. A CVE more than 30 days old can resurface after a recent KEV listing, new exploit evidence, a CVSS change or its first CPE match.

| Limit or interval | Meaning |
| --- | --- |
| 1 hour | Time between scheduled checks |
| 4 hours | How long earlier findings can reappear with a ↺ marker |
| 72 hours | How long CS541 can reuse an unchanged analysis |
| 25 | Detailed analyses per report. Other new matches appear in a separate table. |

## Get started

Start with self-hosted n8n 2.x, an SMTP account and an Anthropic API key for the default setup. Connect Ollama for individual CVE lookups. Telegram and VulnCheck are optional.

1. **Import the workflow.** In n8n, select Import from File and open [the workflow JSON](workflow/cs541-vuln-intel-suite.json).
2. **Connect your accounts.** Set up Anthropic and SMTP first. The setup guide covers the optional services.
3. **Choose test recipients.** Set the email addresses and Telegram chat ID in Report Settings. Set separate addresses in Email - CVE Brief for webhook requests.
4. **Add your products.** Replace the nine examples in Inventory Registry with your products. One is enough for a first test.
5. **Run a test.** Use Manual Trigger to check the past 36 hours. If there’s a match, make sure the report reaches the right inbox.
6. **Turn on hourly checks.** Review the results and activate the workflow when you’re ready.

> Start with test recipients and sample products. Review what your model provider receives before adding your inventory. The default analysis can include product names, internet exposure, business criticality, data classifications and SIEM source names. Use a team name in `owner`.

See the [setup guide](docs/HOWTO.en.md) for credentials and troubleshooting.

## Where to change settings

| Setting | Node | Where to edit |
| --- | --- | --- |
| Products | Inventory Registry | const INVENTORY = [ … ] |
| Vendor security advisories | Feed Registry | const FEEDS = [ … ], vendor PSIRT section |
| Exploit, threat intelligence and scanner feeds | Feed Registry | const FEEDS = [ … ] |
| NVD, KEV, EPSS, OSV, GitHub, VulnCheck | Individual HTTP nodes | Node parameters |
| Recipients and SIEM field names | Report Settings | const SETTINGS = { … } |

| Node | Field | Example | What to enter |
| --- | --- | --- | --- |
| Report Settings | emailFrom | vuln-intel@example.com | A sender address allowed by your SMTP account |
| Report Settings | emailTo | soc-team@example.com | Recipients, separated by commas |
| Report Settings | telegramChatId | REPLACE_WITH_TELEGRAM_CHAT_ID | Your Telegram chat ID. Group IDs start with -100. |
| Report Settings | socEnv | Sample Splunk indexes | Your index and sourcetype names for SPL and Sigma |
| Inventory Registry | INVENTORY | 9 sample products | Your product list |
| Email - CVE Brief | From / To | cs541@example.com / soc-team@example.com | Sender and recipient for single CVE requests |
| Cache Appendix (Bulten) | Data table | Empty, disabled | Import data/appendix_cache.csv, select the table and enable the node. |
| Teams - Critical Alert | Team / Channel ID | REPLACE_WITH_… | Enter both IDs before enabling the node. |

## Product inventory

Enter one product per row in `Inventory Registry`. Use the [NVD CPE dictionary](https://nvd.nist.gov/products/cpe/search) to find its product identifiers. For example, `cpe:2.3:o:fortinet:fortios:7.4.3:…` becomes `fortinet:fortios`. Include older product names when available.

| Field | Required | Example or values | Purpose |
| --- | --- | --- | --- |
| product | Yes | String | Display name in the report |
| cpe | Yes | ["vendor:product", …] | Product identifiers from NVD |
| keywords | No | ["term", …] | Used when a CVE has no CPE data. Marked unverified and capped at HIGH. |
| internetFacing | Yes | true / false | An exposed product with a CPE match and CVSS ≥ 9 qualifies for CRITICAL. |
| owner | Yes | String | Team responsible for the product |
| criticality | Yes | low / medium / high / critical | Critical products exposed to the internet rank at least HIGH. |
| dataClassification | Yes | Restricted / Confidential / Internal / Public | Shows the sensitivity of the data the product handles. |

The workflow includes nine sample entries. These 19 examples show more ways to describe your environment.

| Product | CPE identifiers | Internet-facing | Owner | Criticality | Data classification |
| --- | --- | --- | --- | --- | --- |
| Fortinet FortiGate | fortinet:fortios | Yes | Network | critical | Confidential |
| Palo Alto PAN-OS | paloaltonetworks:pan-os | Yes | Network | critical | Confidential |
| Ivanti Connect Secure | ivanti:connect_secure, pulsesecure:pulse_connect_secure | Yes | Network | critical | Confidential |
| Citrix NetScaler ADC | citrix:netscaler_application_delivery_controller | Yes | Network | critical | Confidential |
| Microsoft Exchange Server | microsoft:exchange_server | Yes | SysOps | critical | Restricted |
| Nginx | f5:nginx, nginx:nginx | Yes | Web | high | Internal |
| Apache Tomcat | apache:tomcat | No | Web | high | Internal |
| VMware vCenter | vmware:vcenter_server | No | SysOps | critical | Confidential |
| VMware ESXi | vmware:esxi | No | SysOps | critical | Confidential |
| Windows Server 2022 | microsoft:windows_server_2022 | No | SysOps | high | Internal |
| Red Hat Enterprise Linux | redhat:enterprise_linux | No | SysOps | high | Internal |
| Ubuntu | canonical:ubuntu_linux | No | SysOps | high | Internal |
| PostgreSQL | postgresql:postgresql | No | DBA | high | Restricted |
| Jenkins | jenkins:jenkins | No | DevOps | high | Confidential |
| GitLab | gitlab:gitlab | No | DevOps | critical | Confidential |
| Confluence | atlassian:confluence_data_center, atlassian:confluence_server | No | SysOps | medium | Internal |
| Splunk Enterprise | splunk:splunk | No | SecOps | critical | Confidential |
| IBM z/OS | ibm:z\/os | No | Mainframe | critical | Restricted |
| n8n | n8n:n8n | No | SecOps | high | Confidential |

```js
const INVENTORY = [
  { product: "Fortinet FortiGate", cpe: ["fortinet:fortios"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Palo Alto PAN-OS", cpe: ["paloaltonetworks:pan-os"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Ivanti Connect Secure", cpe: ["ivanti:connect_secure", "pulsesecure:pulse_connect_secure"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Citrix NetScaler ADC", cpe: ["citrix:netscaler_application_delivery_controller"], internetFacing: true, owner: "Network", criticality: "critical", dataClassification: "Confidential" },
  { product: "Microsoft Exchange Server", cpe: ["microsoft:exchange_server"], internetFacing: true, owner: "SysOps", criticality: "critical", dataClassification: "Restricted" },
  { product: "Nginx", cpe: ["f5:nginx", "nginx:nginx"], internetFacing: true, owner: "Web", criticality: "high", dataClassification: "Internal" },
  { product: "Apache Tomcat", cpe: ["apache:tomcat"], internetFacing: false, owner: "Web", criticality: "high", dataClassification: "Internal" },
  { product: "VMware vCenter", cpe: ["vmware:vcenter_server"], internetFacing: false, owner: "SysOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "VMware ESXi", cpe: ["vmware:esxi"], internetFacing: false, owner: "SysOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "Windows Server 2022", cpe: ["microsoft:windows_server_2022"], internetFacing: false, owner: "SysOps", criticality: "high", dataClassification: "Internal" },
  { product: "Red Hat Enterprise Linux", cpe: ["redhat:enterprise_linux"], internetFacing: false, owner: "SysOps", criticality: "high", dataClassification: "Internal" },
  { product: "Ubuntu", cpe: ["canonical:ubuntu_linux"], internetFacing: false, owner: "SysOps", criticality: "high", dataClassification: "Internal" },
  { product: "PostgreSQL", cpe: ["postgresql:postgresql"], internetFacing: false, owner: "DBA", criticality: "high", dataClassification: "Restricted" },
  { product: "Jenkins", cpe: ["jenkins:jenkins"], internetFacing: false, owner: "DevOps", criticality: "high", dataClassification: "Confidential" },
  { product: "GitLab", cpe: ["gitlab:gitlab"], internetFacing: false, owner: "DevOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "Confluence", cpe: ["atlassian:confluence_data_center", "atlassian:confluence_server"], internetFacing: false, owner: "SysOps", criticality: "medium", dataClassification: "Internal" },
  { product: "Splunk Enterprise", cpe: ["splunk:splunk"], internetFacing: false, owner: "SecOps", criticality: "critical", dataClassification: "Confidential" },
  { product: "IBM z/OS", cpe: ["ibm:z\\/os"], internetFacing: false, owner: "Mainframe", criticality: "critical", dataClassification: "Restricted" },
  { product: "n8n", cpe: ["n8n:n8n"], keywords: ["n8n workflow"], internetFacing: false, owner: "SecOps", criticality: "high", dataClassification: "Confidential" }
];
```

## Vendor advisories

| Vendor | Prefix | Feed ID | URL | Default |
| --- | --- | --- | --- | --- |
| Microsoft | microsoft | microsoft-security-update-guide | [Feed](https://api.msrc.microsoft.com/update-guide/rss) | Enabled |
| Cisco | cisco | cisco-security-advisories | [Feed](https://sec.cloudapps.cisco.com/security/center/psirtrss10/CiscoSecurityAdvisory.xml) | Enabled |
| Fortinet | fortinet | fortinet-psirt-advisories | [Feed](https://filestore.fortinet.com/fortiguard/rss/ir.xml) | Enabled |
| Palo Alto Networks | paloaltonetworks | paloalto-security-advisories | [Feed](https://security.paloaltonetworks.com/rss.xml) | Enabled |
| Canonical (Ubuntu) | canonical | ubuntu-security-notices | [Feed](https://ubuntu.com/security/notices/rss.xml) | Enabled |
| Jenkins | jenkins | jenkins-security-advisories | [Feed](https://www.jenkins.io/security/advisories/rss.xml) | Enabled |
| Oracle | oracle | oracle-security-alerts | [Feed](https://www.oracle.com/a/ocom/docs/corporate/rss-security-alerts.xml) | Disabled (404) |
| Adobe | adobe | adobe-security-bulletins | [Feed](https://helpx.adobe.com/security/security-bulletin.xml) | Disabled (empty response) |

1. List the vendor names at the start of your CPE identifiers, such as fortinet, vmware and citrix.
2. Find an RSS or Atom feed on each vendor’s security advisory page.
3. Check that the feed returns XML and the entries include CVE IDs.
4. Add the feed to the vendor PSIRT section in Feed Registry with the category vendor-advisory.
5. Run Manual Trigger and check the source status section of the report for errors.

```js
{ id: 'vmware-advisories', name: 'VMware Advisories',
  kind: 'rss', category: 'vendor-advisory',
  url: 'https://vendor.example/security/rss.xml', enabled: true },
```

## CVE sources

| Source | Node | Data | Settings |
| --- | --- | --- | --- |
| NVD CVE API 2.0 | NVD Window → NVD API Pull | CVEs, CVSS, CWE, CPE and version ranges | apiKey header and lookback period in NVD Window |
| CISA KEV | CISA KEV Catalog | Evidence of exploitation | — |
| FIRST EPSS | EPSS Lookup | Estimated likelihood of exploitation | — |
| OSV.dev | OSV Lookup | Affected open source packages | — |
| GitHub Advisories | GitHub Advisories Lookup | Package advisories | Authorization header with a GitHub token |
| GitHub repository search | GitHub PoC Repo Search | Unverified proof-of-concept candidates | Same as above |
| VulnCheck | VulnCheck Enrichment | KEV and XDB records | Header Auth. The workflow can continue without this source. |

### RSS categories

| Category | Branch | How it is used |
| --- | --- | --- |
| public-exploit | Exploit | Public exploit code can raise priority to HIGH or, with a CPE match and EPSS ≥ 70%, CRITICAL. The feed can surface CVEs outside the NVD window. |
| zero-day-advisory | Exploit | ZDI disclosure. Tracked separately from evidence of exploitation. |
| threat-intel | Exploit | Coverage of a CVE. A news item alone does not confirm exploitation. |
| vendor-advisory | Vendor | Vendor patch or advisory |
| linux-security | Vendor | Linux distribution advisory |
| devsecops-security | Vendor | CI/CD advisory |
| scanner-intelligence | Scanner | Scanner plugin availability |
| scanner-plugin | Scanner | Scanner plugin availability |

### Other sources

| Feed | Category | Default |
| --- | --- | --- |
| Exploit-DB | public-exploit | Enabled |
| ZDI Published / Upcoming | zero-day-advisory | Enabled |
| Packet Storm Exploits | public-exploit | Disabled (access blocked) |
| Cloudflare Zero Wire | threat-intel | Enabled |
| CIRCL Sightings | threat-intel | Enabled |
| cve.now | threat-intel | Enabled (CC BY-NC 4.0) |
| Tenable Advisories | scanner-intelligence | Enabled |
| Tenable New / Updated Plugins | scanner-plugin | Enabled |

For feed setup, usage terms and validation steps, see the [inventory and data source guide](docs/INVENTORY.en.md).

## Look up one CVE

Paste a CVE ID into n8n chat to get an explanation without waiting for the next report. CS541 checks NVD, CISA KEV, EPSS and potential GitHub proofs of concept. Chat replies stay in the conversation. Webhook requests return JSON and also send a separate email.

Configure Header Auth in `Webhook` and replace the example server and CVE ID. Use your own secret in `WEBHOOK_SECRET`.

```bash
curl -H "X-API-Key: $WEBHOOK_SECRET" \
  "https://n8n.example.com/webhook/cs541?cve=CVE-2024-3400"
```

[MIT](LICENSE) © 2026 CS541 Vuln Intel Suite · Articles <https://ceyhuncamli.medium.com>
