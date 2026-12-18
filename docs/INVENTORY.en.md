# CS541 inventory and data sources

[Türkçe](ENVANTER_VE_KAYNAKLAR.md) · **English**

Start with a product your team knows well. Find its identifier in NVD, tell CS541 who owns it and add the vendor’s advisory feed if one is available. [Setup guide](HOWTO.en.md) · [English README](../README.en.md)

## Where to make changes

| Setting | Node | Where to edit |
| --- | --- | --- |
| Products | Inventory Registry | const INVENTORY = [ … ] |
| Vendor security advisories | Feed Registry | const FEEDS = [ … ], vendor PSIRT section |
| Exploit, threat intelligence and scanner feeds | Feed Registry | const FEEDS = [ … ] |
| NVD, KEV, EPSS, OSV, GitHub, VulnCheck | Individual HTTP nodes | Node parameters |
| Recipients and SIEM field names | Report Settings | const SETTINGS = { … } |

Use **Execute step** after editing a JavaScript list. Check commas, quotes and brackets if the node fails.

## Match a product to NVD

| Field | Required | Example or values | Purpose |
| --- | --- | --- | --- |
| product | Yes | String | Display name in the report |
| cpe | Yes | ["vendor:product", …] | Product identifiers from NVD |
| keywords | No | ["term", …] | Used when a CVE has no CPE data. Marked unverified and capped at HIGH. |
| internetFacing | Yes | true / false | An exposed product with a CPE match and CVSS ≥ 9 qualifies for CRITICAL. |
| owner | Yes | String | Team responsible for the product |
| criticality | Yes | low / medium / high / critical | Critical products exposed to the internet rank at least HIGH. |
| dataClassification | Yes | Restricted / Confidential / Internal / Public | Shows the sensitivity of the data the product handles. |

1. Search the [NVD CPE dictionary](https://nvd.nist.gov/products/cpe/search) for a product such as FortiGate.
2. For `cpe:2.3:o:fortinet:fortios:7.4.3:*:*:*:*:*:*:*`, copy only `fortinet:fortios` into the `cpe` array.
3. Compare the code with an advisory for the product. Include older names where appropriate. Ivanti Connect Secure, for example, has entries under `ivanti:connect_secure` and `pulsesecure:pulse_connect_secure`.
4. Pick the most specific applicable product identifier. For Windows Server 2022, a generic Windows entry may match too broadly.
5. If no CPE information is available for a CVE, the workflow can fall back to keywords. Those matches are unverified and can rank no higher than HIGH.

CS541 matches products. It can’t see which version you have installed. Compare your version with the affected range in the report before you act.

## Sample inventory

The shipped workflow contains nine examples. The larger table below shows 19 possible entries. Review ownership, criticality and internet exposure before copying them into your private instance.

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

<details>
<summary>Show the JavaScript list for Inventory Registry</summary>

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

</details>

## Vendor bulletins

The vendor is the first part of a CPE product identifier. A security bulletin can raise a matching CVE’s priority to HIGH. The bulletin alone cannot establish that your organization uses the product.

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

These statuses describe the bundled configuration. Feed availability may change.

### Add a vendor feed

1. List the vendor names at the start of your CPE identifiers, such as fortinet, vmware and citrix.
2. Find an RSS or Atom feed on each vendor’s security advisory page.
3. Check that the feed returns XML and the entries include CVE IDs.
4. Add the feed to the vendor PSIRT section in Feed Registry with the category vendor-advisory.
5. Run Manual Trigger and check the source status section of the report for errors.

Replace the example URL with the vendor’s feed address. You can check for CVE IDs before adding the entry.

```bash
curl -sL "https://vendor.example/security/rss.xml" | grep -oE 'CVE-[0-9]{4}-[0-9]{4,7}' | sort -u | head
```

```js
{ id: 'vmware-advisories', name: 'VMware Advisories',
  kind: 'rss', category: 'vendor-advisory',
  url: 'https://vendor.example/security/rss.xml', enabled: true },
```

If a vendor publishes only HTML or a JSON API, the RSS reader cannot parse it. NVD can still supply records about that vendor’s products.

## Built-in APIs

Each service has a dedicated HTTP node. Entries in `Feed Registry` are for reference.

| Source | Node | Data | Settings |
| --- | --- | --- | --- |
| NVD CVE API 2.0 | NVD Window → NVD API Pull | CVEs, CVSS, CWE, CPE and version ranges | apiKey header and lookback period in NVD Window |
| CISA KEV | CISA KEV Catalog | Evidence of exploitation | — |
| FIRST EPSS | EPSS Lookup | Estimated likelihood of exploitation | — |
| OSV.dev | OSV Lookup | Affected open source packages | — |
| GitHub Advisories | GitHub Advisories Lookup | Package advisories | Authorization header with a GitHub token |
| GitHub repository search | GitHub PoC Repo Search | Unverified proof-of-concept candidates | Same as above |
| VulnCheck | VulnCheck Enrichment | KEV and XDB records | Header Auth. The workflow can continue without this source. |

## RSS categories

Every entry needs `id`, `name`, `kind`, `category`, `url` and `enabled`. Set `kind` to `rss`. An unsupported category causes the workflow to skip that feed without a warning.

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

### Other feeds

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

Review feed licensing before commercial use or redistribution. Set `enabled` to `false` for feeds you don’t need.

## Check the results

Confirm your test recipients before using `Manual Trigger`. Inspect `Correlate + Stack Filter` for product matches. If a report arrives, check **Kaynak Durumu** for source warnings. Otherwise check the `status` and `reason` fields in `Execution Logger`.
