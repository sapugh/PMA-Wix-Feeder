# Implementation checklist — the controls themselves

The answer is downstream of the controls. This is the list of things that need
to be true before we attest to them. It is written for a small team running a
single integration, not for an enterprise security program, and it favours the
cheapest defensible option at each step.

Work top to bottom. Step 0 is the one that saves the most effort.

---

## Step 0 — Shrink the scope (do this first)

Every system that touches Amazon data is a system we must defend, describe, and
maintain. Cutting the list is cheaper than securing it.

- [ ] **The feeder runs unattended in one place.** Not on a laptop, not on
      someone's desktop under a scheduled task. One host, one environment.
- [ ] **The SP-API refresh token and LWA client secret live only in a managed
      secrets store** (AWS Secrets Manager / SSM Parameter Store, GCP Secret
      Manager, Azure Key Vault). Not in `.env` files on laptops, not in the
      repo, not in a password manager note that gets copied into a shell.
- [ ] **No production credentials on workstations.** Operators reach production
      through a browser console with SSO + MFA, or through short-lived
      federated credentials — not long-lived access keys in `~/.aws`.
- [ ] **Amazon data is not downloaded to laptops.** No CSV exports of order or
      customer data to a desktop. If a human needs to see data, they see it in
      a view that runs in the environment.
- [ ] **Store the minimum.** If the feeder can transform and forward without
      persisting Amazon Information — or can persist only non-PII aggregates —
      the data-at-rest obligations shrink dramatically. Personally
      Identifiable Information (buyer names, addresses, phone, email) carries
      the heaviest DPP obligations; if we do not need it, do not request the
      role that grants it, and do not store it.
- [ ] **Do not request Restricted roles we do not need.** Restricted (PII)
      roles trigger the strictest review. Ask only for what the Wix feeder
      actually uses.

Every box ticked here is a paragraph we do not have to write and a control we
do not have to buy.

---

## Step 1 — Firewalls

- [ ] Production network is **default-deny inbound**. Enumerate every open port
      and justify it; close the rest.
- [ ] Database / datastore has **no public endpoint and no public IP**. It
      accepts connections only from the application tier.
- [ ] **No open SSH/RDP to the internet.** Prefer an agent-based session
      broker (AWS Systems Manager Session Manager, Tailscale/WireGuard,
      IAP). If SSH must exist, restrict the source to a fixed office/VPN CIDR
      and require keys, never passwords.
- [ ] **Egress is restricted** to the destinations the feeder actually needs
      (SP-API endpoints, Wix API, package registry, telemetry). Unrestricted
      egress is a common finding.
- [ ] Rules live in **version-controlled infrastructure-as-code** (Terraform or
      the provider's equivalent) so the ruleset is reviewable and diffable.
      This doubles as the evidence Amazon may ask for.
- [ ] A **quarterly firewall rule review** is scheduled with a named owner, and
      the review is recorded somewhere durable.
- [ ] Office perimeter firewall is default-deny inbound with firmware kept
      current.

## Step 2 — IDS/IPS

This is the control most often missing in small shops, and the one most likely
to have failed us. Pick a real one:

- [ ] **AWS:** enable **GuardDuty** (all data sources, including S3, DNS and
      Malware Protection) *and* put **AWS Network Firewall** with the AWS
      managed Suricata rule groups in **blocking**, not alerting, mode in front
      of the VPC. GuardDuty alone is detection; the DPP language says
      "detection and prevention", so the blocking layer matters.
- [ ] **GCP:** Cloud IDS on the VPC, plus Cloud Armor in front of anything
      public.
- [ ] **Azure:** Azure Firewall Premium with IDPS enabled in **Deny** mode.
- [ ] **VPS / on-prem:** Suricata or Wazuh with an actively updated signature
      feed, or CrowdSec; inline/blocking where the topology allows. Plus the
      perimeter appliance's IPS profile in blocking mode.
- [ ] **Alerts go somewhere a human sees them** — a Slack/Teams channel or
      PagerDuty, not an unread inbox. Write down who triages and within what
      window. An IDS whose alerts nobody reads will not survive a follow-up
      question.
- [ ] Signature feeds update automatically; confirm the cadence and record it.
- [ ] Alert and flow-log retention is set to a defined period.

## Step 3 — Anti-virus / anti-malware

- [ ] An agent is installed on **every** in-scope workstation and server.
      Partial coverage reads as no coverage.
- [ ] It is **centrally managed** (Intune, Jamf, the EDR vendor's console) so
      we can produce a coverage report on demand. A per-machine consumer
      install with no console gives us nothing to show Amazon.
- [ ] **Users cannot disable or uninstall it.** Enable tamper protection and
      remove local administrator rights. The DPP calls this out specifically.
- [ ] **Definitions update automatically**, daily. Monthly is the DPP floor;
      daily is the norm and reads better.
- [ ] A **scheduled full scan** runs weekly. On-access scanning alone does not
      satisfy the requirement — the guidance names full system scans
      explicitly.
- [ ] Servers are covered too: either an agent, or an immutable-infrastructure
      argument (hosts rebuilt from a hardened image every deploy, no
      interactive login, no persistent local storage) plus platform malware
      scanning. If we make the immutable argument, say so explicitly rather
      than leaving servers unmentioned.
- [ ] A compliance/coverage report can be exported. Export one now and keep it.

## Step 4 — Network segmentation

- [ ] The SP-API workload runs in its **own** VPC / project / subscription,
      with no peering or transit attachment to the corporate network or to any
      other client's workload.
- [ ] **Tiered subnets:** only the load balancer and NAT gateway sit in public
      subnets; application hosts and datastores sit in private subnets with no
      route to an internet gateway.
- [ ] Tier-to-tier traffic is restricted by security group / firewall rule —
      the database tier accepts traffic only from the application tier.
- [ ] **Separate non-production environments.** Dev and staging must not hold
      real Amazon data and must not share a network with production.
- [ ] Office network: staff devices on a VLAN separate from guest Wi-Fi and
      from any server segment; inter-VLAN traffic denied by default.
- [ ] Production access limited to named individuals via SSO groups with MFA
      enforced; access list reviewed quarterly.

## Step 5 — The things Amazon will look at next

We were declined on one question, but the resubmission is a fresh review of the
whole profile. Do not let the next decline come from a neighbouring control:

- [ ] **Encryption in transit** — TLS 1.2+ everywhere, including internal hops.
- [ ] **Encryption at rest** — AES-256 on every datastore and backup holding
      Amazon Information; keys in a managed KMS.
- [ ] **Logging and monitoring** — application and infrastructure logs
      centralised, retained (90 days hot is a common expectation), with alerts
      on unauthorised access attempts.
- [ ] **Access control** — least privilege, MFA on every account with access,
      quarterly access reviews, documented offboarding.
- [ ] **Incident response plan** — written, with the DPP's **24-hour** breach
      notification to Amazon (`security@amazon.com`) built into it. This is a
      hard deadline in the policy and reviewers ask about it.
- [ ] **Data retention and deletion** — PII deleted within 30 days of order
      fulfilment unless a legal-obligation exception applies; a documented,
      demonstrable deletion mechanism.
- [ ] **Vulnerability management** — dependency and image scanning, a patching
      SLA by severity.
- [ ] **Change management** — peer-reviewed changes; no direct pushes to
      production.

---

## Evidence pack to assemble and keep

Amazon may not ask, but assembling this is how we find out whether our answer
is true. Keep it somewhere durable and access-controlled — **not in this
repo**:

1. Firewall / security group ruleset export, with a dated rule-review record.
2. IDS/IPS console screenshot showing it enabled, in blocking mode, with recent
   signature updates and a live alert feed.
3. Anti-malware console coverage report: device count, agent version,
   definition date, last full scan date, tamper protection on.
4. Network diagram showing segments, tiers, and the trust boundaries — one page
   is enough, and it makes the segmentation answer easy to write.
5. IAM/SSO access list for production with MFA status.
6. The written incident response plan and data retention policy.

> Keep credentials, tokens, internal hostnames, and IP addresses out of this
> repository. The evidence pack references them; the repo should not contain
> them.
