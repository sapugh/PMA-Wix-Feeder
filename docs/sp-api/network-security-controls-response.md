# Drafted response — network security controls

This is the answer to the question Amazon failed us on. It is a **draft with
blanks**. Every `[[ ... ]]` marker is a fact only we can supply, and every
paragraph is only submittable once the matching item in
[`implementation-checklist.md`](implementation-checklist.md) is actually true.

---

## 1. First, fix the scope

Amazon's Data Protection Policy (DPP) applies to every system that **stores,
processes, or transmits** Amazon Information — and to every system holding
credentials that can reach it. Before writing a word, fill in this table. It
determines what the answer has to cover, and it is the single most common
reason an otherwise good answer gets declined.

| System | In scope? | Why |
| --- | --- | --- |
| Production host(s) running the Wix feeder | Yes | Processes Amazon data in transit; holds SP-API refresh token |
| Database / object storage holding Amazon data | Yes | Stores Amazon Information at rest |
| Secrets store holding the SP-API credentials | Yes | Compromise = full data access |
| CI/CD runner that deploys the feeder | Yes if it can read prod secrets | Credential access |
| Developer / operator workstations | Yes if they hold prod credentials, run the feeder locally, or ever download Amazon data | Endpoint controls are assessed |
| The Wix site / Wix CMS collection | Yes if any Amazon data is published or staged there | Downstream processing |
| Personal or unmanaged devices | **Must be "no"** | If the honest answer is yes, that is a finding — remove the access instead of describing it |

**Scope reduction is the cheapest win available to us.** Every system we can
truthfully remove from this table is a system we no longer have to defend.
Concretely: if no Amazon data and no production credential ever lands on a
laptop — the feeder runs unattended in the cloud, credentials live only in a
managed secrets store, and operators reach production through a browser-based
console rather than local CLI keys — then the endpoint section of our answer
shrinks to a short, easily-defended paragraph. Do that work first if you can;
it is far less effort than deploying EDR and IDS across a fleet of laptops.

---

## 2. What Amazon is actually asking for

The question names four controls. Each has specific DPP expectations behind it:

| Control | What the DPP expects |
| --- | --- |
| **Firewalls** | Network firewalls and access control lists that deny unauthorized IP access by default. Documented, least-privilege rulesets, reviewed on a defined cycle. |
| **IDS/IPS** | Signature/pattern-based detection that identifies and blocks malicious network behavior, inspecting traffic to and from the environment holding Amazon data, with alerts actually monitored by a named owner. |
| **Anti-virus / anti-malware** | Installed on **all** systems with access to Amazon data. Definitions updated at least monthly (in practice: automatically, daily). Regular **full** system scans — not on-access scanning alone. Users must not be able to disable it. |
| **Network segmentation** | The environment processing Amazon data is separated from the general corporate network and from the public internet. No direct inbound internet reachability to data stores. Segments enforced by firewall/ACL, not by convention. |

The four are graded together. Address all four explicitly, in that order, using
Amazon's own vocabulary — reviewers are matching our text against a rubric.

---

## 3. The draft

> **Formatting note:** keep this as prose with clear control headings. Do not
> submit it as a bulleted list of product names; reviewers read the compound
> question as needing a compound, explanatory answer. Target 250–450 words —
> long enough to be specific, short enough to be read.

---

**Yes. [[ORG LEGAL NAME]] implements firewalls, intrusion detection and
prevention, anti-malware, and network segmentation across every system that
stores, processes, or transmits Amazon Information.**

**Scope.** Our SP-API integration runs as an unattended service in
[[AWS / GCP / Azure / named provider]], in a dedicated
[[VPC / project / subscription]] used only for this application. Amazon
Information is processed in [[region]] and stored in
[[named datastore, e.g. Amazon RDS for PostgreSQL / S3 bucket]]. The systems in
scope are [[list: application host(s), database, secrets store, CI runner]],
plus [[N]] company-managed workstations operated by [[N]] named staff who
administer the integration. No personal or unmanaged device is permitted access
to Amazon Information or to production credentials.

**Firewalls.** All ingress and egress to the production environment is
controlled by [[e.g. AWS Security Groups and Network ACLs / named firewall
appliance]], configured default-deny. Inbound access to application hosts is
restricted to [[e.g. HTTPS/443 from the load balancer only]]; the database
accepts connections only from the application security group on
[[port]] and has no public endpoint or public IP. Administrative access is
[[e.g. via AWS Systems Manager Session Manager — no open SSH port; or: SSH
restricted to the office egress IP [[x.x.x.x/32]] and the [[VPN]] range]].
Egress is restricted to [[the Amazon SP-API endpoints, the Wix API endpoints,
and [[named]] package registries]]. Rulesets are documented in
[[Terraform / CloudFormation / named config repo]], changed only through
peer-reviewed pull requests, and reviewed in full [[quarterly]] by
[[role/name]]. Our corporate network perimeter is protected by
[[named firewall, e.g. Fortinet FortiGate 40F / Ubiquiti UDM-Pro]], also
default-deny inbound.

**Intrusion detection and prevention.** [[Named IDS/IPS, e.g. AWS GuardDuty
with Malware Protection, plus AWS Network Firewall with the managed Suricata
signature rule groups in blocking mode]] continuously inspects VPC flow, DNS,
and traffic to and from the environment holding Amazon Information, using
signature and behavioral detection to identify and block malicious activity.
Findings are delivered to [[e.g. Security Hub and an on-call Slack channel via
EventBridge/SNS]] and triaged by [[role/name]] within [[N business hours]];
[[high/critical]] findings are escalated immediately. On the corporate network,
[[named IPS, e.g. the FortiGate's IPS profile with signatures auto-updated
daily]] is enabled in blocking mode on all traffic. [[Retention: alerts and
flow logs are retained for [[N]] days in [[CloudWatch Logs / S3]].]]

**Anti-virus and anti-malware.** [[Named product, e.g. Microsoft Defender for
Endpoint / CrowdStrike Falcon / SentinelOne]] is installed on **all** in-scope
systems — every company-managed workstation and every server that can access
Amazon Information. It is deployed and enforced centrally through
[[named MDM/console, e.g. Microsoft Intune]]; end users hold no local
administrator rights and **cannot disable, uninstall, or exclude paths from**
the agent, which is enforced by [[tamper protection policy / named setting]].
Signatures update automatically [[daily]] — exceeding the DPP's monthly
minimum — and a **full** system scan runs [[weekly, Sundays 02:00 [[TZ]]]] in
addition to continuous on-access scanning. Compliance is monitored in
[[console]]; a device out of compliance for [[N]] days is
[[blocked from company resources via conditional access]]. On the server side,
[[e.g. GuardDuty Malware Protection scans EBS volumes on suspicious findings]]
and hosts are [[rebuilt from a hardened base image on every deploy /
immutable]].

**Network segmentation.** The SP-API environment is segmented from all other
company systems. It runs in its own [[VPC / project]] with no peering,
transit-gateway attachment, or shared network path to our corporate network or
to any other client workload. Within it we use a tiered subnet design:
[[public subnets carry only the load balancer / NAT gateway; application hosts
and the database run in private subnets with no route to an internet gateway]].
Segments are enforced with [[security groups, NACLs, and route tables]] — not
by convention — and the database tier accepts traffic only from the application
tier. On the corporate network, [[e.g. staff devices sit on a separate VLAN
from guest Wi-Fi and from [[any other segment]], with inter-VLAN traffic denied
by default at the firewall]]. Access to production is limited to [[N]] named
individuals under [[role-based IAM / named SSO group]], with MFA required, and
is reviewed [[quarterly]].

**Maintenance and evidence.** [[Role/name]] owns these controls. Firewall rules
and IAM access are reviewed [[quarterly]]; patching follows
[[cadence / auto-patching mechanism]]. We retain configuration exports, agent
compliance reports, and alert history for [[N]] months and can provide them on
request.

---

## 4. If we are not on a major cloud provider

The four controls still apply — only the products change. Map honestly:

| Hosting shape | Firewall | IDS/IPS | Anti-malware | Segmentation |
| --- | --- | --- | --- | --- |
| **AWS / GCP / Azure** | Security Groups + NACLs / VPC firewall rules / NSGs | GuardDuty + Network Firewall; Cloud IDS; Azure Firewall Premium IDPS | Defender for Endpoint or EDR on workstations; GuardDuty Malware Protection | Dedicated VPC, public/private subnet tiers, no peering to corp |
| **VPS (Hetzner, DigitalOcean, Linode)** | Provider cloud firewall **plus** host firewall (`ufw`/`nftables`), default-deny | Host IDS (Wazuh, Suricata, CrowdSec) with signature feeds, in blocking mode | ClamAV with daily `freshclam` + scheduled full scans, or a commercial Linux agent | Private network / VLAN between app and DB; DB bound to the private interface only, never `0.0.0.0` |
| **Managed PaaS (Render, Fly.io, Railway, Vercel)** | Platform network policy + the datastore's IP allowlist | **This is the gap.** PaaS rarely gives us IDS/IPS. Either add a WAF/IDS layer in front, or move the workload where we can run one. Do not claim a control the platform does not give us. | Endpoint EDR on workstations; document that app containers are immutable and rebuilt per deploy | Separate project/environment per workload; private networking for the datastore |
| **On-prem / office server** | Named firewall appliance, default-deny inbound | The appliance's IPS profile, blocking mode, signatures auto-updated | Centrally-managed EDR on servers and workstations | Dedicated VLAN for the server, inter-VLAN deny by default, separate guest Wi-Fi |

If a row leaves us unable to name a real IDS/IPS, that is a genuine gap and the
answer will fail again. Fix the gap — see the checklist — rather than wording
around it.

---

## 5. Before submitting, check each of these

- [ ] All four named controls are addressed under their own heading, in Amazon's order.
- [ ] Every `[[ ... ]]` is replaced. Search the text for `[[` before pasting.
- [ ] Every product named is one we actually run today.
- [ ] Both halves of the estate are covered: server environment **and** endpoints.
- [ ] Update cadence and full-scan cadence are stated for anti-malware.
- [ ] Anti-malware is explicitly described as non-disableable by users.
- [ ] IDS/IPS is described as inspecting traffic **and** as having a monitored alert path with a named owner.
- [ ] Segmentation is described as enforced by a mechanism, not by convention.
- [ ] A named owner and a review cadence appear at least once.
- [ ] No claim in the text would embarrass us if Amazon asked for the evidence tomorrow.
