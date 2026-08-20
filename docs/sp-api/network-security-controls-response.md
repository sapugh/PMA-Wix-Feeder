# Drafted response — network security controls

Written for our actual target: **Azure, with Azure Database for PostgreSQL, and
no buyer PII**. That combination is the most favourable starting point
available — every one of the four controls maps to a named Azure service, and
the data scope keeps us out of the Restricted-role review tier.

Remaining `[[ ... ]]` markers are facts only we can supply. Nothing here is
submittable until the matching item in
[`implementation-checklist.md`](implementation-checklist.md) is genuinely true
of our environment.

---

## 1. Lead with the data scope

Because the feeder handles no Personally Identifiable Information, say so
first, plainly. It is the single most useful sentence in the whole profile: it
tells the reviewer which risk tier we are in before they read anything else.

> Our integration does not request, receive, process, or store Personally
> Identifiable Information. We use only catalog, pricing, inventory, and
> aggregate sales data to populate a Wix storefront. We have not requested any
> Restricted SP-API role.

Two consequences follow, and both are worth banking:

- **Request only unrestricted roles.** Restricted (PII) roles trigger the
  strictest review tier and drag in the 30-day PII deletion obligations. If the
  feeder does not need them — and it does not — do not tick them. A Restricted
  role we do not use converts an easy approval into a hard one.
- **The network security controls question is still asked of everyone.** No-PII
  does not exempt us from it. It is the question we failed, and it must be
  answered in full regardless of data scope.

---

## 2. Scope — the systems this answer must cover

| System | In scope | Note |
| --- | --- | --- |
| Compute running the feeder (Container App / App Service / VM) | Yes | Processes Amazon data in transit |
| Azure Database for PostgreSQL Flexible Server | Yes | Stores Amazon Information at rest |
| Azure Key Vault holding SP-API + Wix credentials | Yes | Compromise equals full data access |
| CI/CD pipeline that deploys the feeder | Yes if it can read prod secrets | Credential access |
| Operator workstations | Yes if they hold prod credentials | Endpoint controls are assessed |
| Wix site / CMS collection | Yes if Amazon data is staged there | Downstream processing |
| Personal or unmanaged devices | Must be **no** | If the honest answer is yes, remove the access |

**Two architecture decisions collapse most of this table**, and both are worth
making before we write anything:

1. **Managed identity instead of stored credentials.** If the feeder
   authenticates to Key Vault and Postgres with an Azure managed identity,
   there is no secret for a laptop to hold. The workstation section of the
   answer shrinks to "Intune-managed devices, no production credentials".
2. **No inbound listener.** The feeder is egress-only — it calls SP-API and the
   Wix API and nothing calls it. That means no public IP, no inbound rule, and
   an unusually clean firewall story. Say it explicitly; reviewers see very few
   applications with genuinely zero inbound internet exposure.

---

## 3. The reference architecture the draft describes

```
  Dedicated subscription  ──  rg-spapi-prod
    └── VNet 10.x.0.0/16          (no peering to the corporate network)
        ├── snet-app              NSG: default-deny inbound, no public IP
        │     └── feeder          managed identity; egress via firewall only
        ├── snet-data             delegated to DBforPostgreSQL/flexibleServers
        │     └── PostgreSQL Flexible Server, PRIVATE ACCESS
        │                         (no public endpoint; private DNS zone)
        ├── snet-privatelink      private endpoint → Key Vault
        └── AzureFirewallSubnet   Azure Firewall Premium, IDPS "alert and deny"
                                  FQDN allow-list egress only
```

Everything in the answer below refers to this shape. If we build something
else, change the answer to match the thing we actually built — never the other
way round.

---

## 4. The draft

> Keep it as prose under control headings — not a bulleted list of product
> names. A compound question wants a compound, explanatory answer. Target
> 300–450 words.

---

**Yes. <span>[[ORG LEGAL NAME]]</span> implements firewalls, intrusion detection
and prevention, anti-malware, and network segmentation across every system that
stores, processes, or transmits Amazon Information.**

**Scope and data handling.** Our integration is an unattended service that
populates a Wix storefront from catalog, pricing, inventory, and aggregate
sales data. It does not request, receive, process, or store Personally
Identifiable Information, and we have requested no Restricted SP-API role. The
application runs in a dedicated Microsoft Azure subscription used only for this
workload, in region `[[e.g. East US 2]]`, with data at rest in Azure Database
for PostgreSQL Flexible Server. In-scope systems are the application compute,
the PostgreSQL server, an Azure Key Vault, our deployment pipeline, and `[[N]]`
company-managed workstations operated by `[[N]]` named staff. No personal or
unmanaged device is permitted access to Amazon Information or to production
credentials.

**Firewalls.** All traffic to and from the environment is controlled by Azure
Network Security Groups applied at subnet level, configured default-deny
inbound. **The application has no public IP address, no inbound listener, and
no public internet exposure** — it is an outbound-only integration, so every
inbound NSG rule is a deny. The PostgreSQL Flexible Server is deployed with
private access (VNet integration) into a delegated subnet: it has **no public
endpoint**, resolves through a private DNS zone, and accepts connections only
from the application subnet on port 5432 over TLS. Key Vault is reached through
a private endpoint with public network access disabled. All outbound traffic
egresses through Azure Firewall `[[Premium]]`, which enforces an FQDN
allow-list limited to the SP-API and Login with Amazon endpoints, the Wix API,
and our package registry; all other egress is denied. The entire ruleset is
defined in `[[Bicep / Terraform]]`, changed only through peer-reviewed pull
requests, and reviewed in full quarterly by `[[role]]`. Our corporate perimeter
is protected by `[[named firewall]]`, also default-deny inbound.

**Intrusion detection and prevention.** Azure Firewall Premium's IDPS is
enabled in **"Alert and deny"** mode, applying Microsoft's signature-based rule
set to all traffic traversing the firewall — including the outbound traffic
that is this workload's entire network profile — to identify and block
malicious network behaviour. Signatures are maintained and updated by Microsoft
continuously. In addition, Microsoft Defender for Cloud is enabled on the
subscription with **Defender for Servers Plan 2** and **Defender for
open-source relational databases**, providing behavioural threat detection on
both the compute and the PostgreSQL server. Alerts route to `[[Log Analytics
workspace / Sentinel]]` and to `[[an on-call channel]]`, and are triaged by
`[[role]]` within `[[N]]` business hours, with high-severity alerts escalated
immediately. Firewall, NSG flow, and Defender alert logs are retained for
`[[N]]` days.

**Anti-virus and anti-malware.** Microsoft Defender `[[for Endpoint / for
Business]]` is deployed on **all** in-scope systems — every company-managed
workstation and the application compute — and is managed centrally through
Microsoft Intune. **Tamper protection is enabled and end users hold no local
administrator rights, so the agent cannot be disabled, uninstalled, or given
path exclusions.** Signatures update automatically daily, exceeding the policy's
monthly minimum, and a **full** system scan runs weekly in addition to
continuous real-time protection. Coverage and definition currency are monitored
in the Intune and Defender portals; a device that falls out of compliance is
blocked from company resources by Entra ID Conditional Access. `[[Where the
feeder runs as a container: the application image is rebuilt from a hardened
base on every deploy, permits no interactive login, and is scanned by Microsoft
Defender for Containers before deployment.]]`

**Network segmentation.** The workload runs in its own Azure subscription and
its own virtual network, with no peering, VPN, or ExpressRoute connection to
our corporate network or to any other client workload. Within the VNet, the
application, database, and private-endpoint subnets are separate and each
carries its own NSG; the database subnet is delegated to the PostgreSQL service
and accepts traffic only from the application subnet. All outbound traffic is
forced through Azure Firewall by user-defined route, so no subnet holds a
direct path to the internet. Segments are enforced by NSG rules and route
tables, not by convention. Non-production environments hold no Amazon data and
share no network with production. Access to the production subscription is
limited to `[[N]]` named individuals through Entra ID `[[group / PIM]]` with MFA
enforced by Conditional Access, reviewed quarterly.

**Credentials and maintenance.** The feeder authenticates to Key Vault and to
PostgreSQL using an Azure managed identity; no long-lived SP-API or database
credential is stored on any workstation or in source control. `[[Role]]` owns
these controls. Firewall rules and access assignments are reviewed quarterly,
and platform components are patched `[[automatically / on cadence]]`. We retain
configuration exports, Defender compliance reports, and alert history for
`[[N]]` months and can provide them on request.

---

## 5. The one judgement call: Azure Firewall Premium

The draft names **Azure Firewall Premium IDPS in "Alert and deny" mode** for the
IDS/IPS control. It is the cleanest possible answer to the question Amazon
failed us on — a named, signature-based, blocking network IDS from the platform
vendor, in one sentence.

It is also the most expensive line item in the architecture: **roughly
US$1,300–1,500 a month** at Premium tier before data processing charges, which
is heavy for a single integration. Decide deliberately:

| Option | IDS/IPS story | Rough cost | Verdict |
| --- | --- | --- | --- |
| **Azure Firewall Premium, IDPS "alert and deny"** | Signature-based network IDPS, blocking, vendor-maintained. Answers the question outright. | ~$1.3–1.5k/mo | Cleanest. Justifiable if the feeder is commercially significant. |
| **Azure Firewall Standard + Defender for Cloud** | Threat-intelligence filtering in "alert and deny" (blocks known-malicious IPs/FQDNs) plus behavioural detection from Defender for Servers P2. Reputation-based, not full signature IDPS — weaker against this exact question. | ~$0.9k/mo + ~$15/server/mo | Middle. Cheaper but a softer answer; be precise about what it does. |
| **NAT Gateway + host-based IDS (Suricata / Wazuh) + Defender for Servers P2** | A real signature-based IDS we run ourselves, inline on the host, plus Microsoft behavioural detection and EDR. | ~$50–100/mo | Best value, most defensible per dollar. Requires we actually deploy, tune, and monitor it — and say who does. |

The third row is the honest small-team answer, and it satisfies the requirement
as written: signature/pattern-based detection that identifies and blocks
malicious network behaviour. What it costs instead of money is ownership — an
IDS nobody monitors will not survive a follow-up question. If we take that
path, name the tool, name the person, and name the alert channel.

**What we must not do** is claim Premium IDPS while running Standard.

---

## 6. Before submitting, check each of these

- [ ] All four controls addressed under their own heading, in Amazon's order.
- [ ] Every `[[ ... ]]` replaced. Search the text for `[[` before pasting.
- [ ] Every Azure service named is one actually deployed in our subscription —
      **especially the Azure Firewall tier**.
- [ ] Both halves covered: the Azure environment **and** the workstations.
- [ ] Anti-malware states update cadence, full-scan cadence, and that users
      cannot disable it.
- [ ] IDS/IPS is named, described as blocking, and has a monitored alert path
      with a named owner.
- [ ] Segmentation is described as enforced by NSGs and route tables, not by
      convention.
- [ ] The no-PII statement appears early and no Restricted role is requested.
- [ ] No claim would embarrass us if Amazon asked for evidence tomorrow.
