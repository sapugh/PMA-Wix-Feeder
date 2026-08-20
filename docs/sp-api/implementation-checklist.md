# Implementation checklist — the controls themselves

Scoped to our actual plan: **Azure, Azure Database for PostgreSQL, no buyer
PII.** The answer is downstream of these controls; nothing in the draft is
submittable until the matching box here is genuinely ticked.

Work top to bottom. Step 0 pays for itself before anything is purchased.

---

## Step 0 — Shrink the scope

- [ ] **The feeder runs unattended in Azure.** Not on a laptop, not on a
      desktop under Task Scheduler.
- [ ] **Managed identity, not stored secrets.** The feeder authenticates to Key
      Vault and to PostgreSQL with an Azure managed identity. Use Entra ID
      authentication on the Flexible Server so there is no database password to
      leak. This is the single highest-value control on the list: it removes
      the credential a laptop could hold.
- [ ] **SP-API refresh token and LWA client secret live only in Azure Key
      Vault**, with RBAC authorization, purge protection, and public network
      access disabled behind a private endpoint. Not in `.env` files, not in
      the repo, not in pipeline variables in plain text.
- [ ] **No long-lived production credentials on workstations.** Operators use
      Entra ID SSO with MFA through the portal or `az login`, never a stored
      service principal secret.
- [ ] **No Amazon data downloaded to laptops.** If a human needs to see it,
      they see it in something that runs inside the environment.
- [ ] **No PII, and no Restricted roles requested.** Confirm the feeder's data
      needs in writing, then request only unrestricted roles. This keeps us out
      of the strictest review tier and out of the 30-day PII deletion
      obligations entirely.

## Step 1 — Firewalls

- [ ] **NSGs on every subnet, default-deny inbound.** The feeder is
      outbound-only, so every inbound rule should be a deny. Verify there is no
      inherited `AllowAnyCustomAnyInbound` left over from a template.
- [ ] **No public IP on the application compute.**
- [ ] **PostgreSQL Flexible Server deployed with private access (VNet
      integration)**, into a subnet delegated to
      `Microsoft.DBforPostgreSQL/flexibleServers`, with a private DNS zone. Not
      public access with firewall rules — private access removes the public
      endpoint altogether, which is a materially stronger sentence in the
      answer.
- [ ] **`require_secure_transport` is on** and `ssl_min_protocol_version` is
      TLSv1.2 on the Flexible Server.
- [ ] **Key Vault behind a private endpoint**, public network access disabled.
- [ ] **Egress restricted by FQDN allow-list** through Azure Firewall — SP-API
      endpoints, Login with Amazon, the Wix API, the package registry, nothing
      else. A user-defined route forces all subnet egress through the firewall.
      Unrestricted egress is a common finding.
- [ ] **No open SSH/RDP.** If a VM is involved, reach it through Azure Bastion
      or Entra ID authentication, never a public management port. Enable
      just-in-time VM access in Defender for Cloud if applicable.
- [ ] **Everything in Bicep or Terraform**, in version control, changed only by
      peer-reviewed PR. This doubles as the evidence Amazon may ask for.
- [ ] **Quarterly rule review** scheduled, owned by a named person, recorded
      durably.
- [ ] Office perimeter firewall default-deny inbound, firmware current.

## Step 2 — IDS / IPS  ·  *likeliest cause of the decline*

Pick one path and build it. Cost comparison and trade-offs are in
[`network-security-controls-response.md`](network-security-controls-response.md#5-the-one-judgement-call-azure-firewall-premium).

- [ ] **Path A — Azure Firewall Premium**, IDPS enabled in **"Alert and deny"**
      mode (not "Alert only"). Cleanest answer; ~$1.3–1.5k/month.
- [ ] **Path B — Azure Firewall Standard**, threat-intelligence-based filtering
      set to "Alert and deny", plus Defender for Cloud. Cheaper, but
      reputation-based rather than full signature IDPS — describe it precisely,
      do not call it IDPS.
- [ ] **Path C — host-based IDS**: Suricata, Wazuh or CrowdSec on the
      application host with an actively updated signature feed, running inline,
      plus NAT Gateway for egress. Best value, fully defensible, but only if we
      genuinely operate it.
- [ ] **Microsoft Defender for Cloud enabled** on the subscription regardless of
      path: **Defender for Servers Plan 2** (~$15/server/month, and it bundles
      Defender for Endpoint on the host, which also satisfies Step 3 for the
      server) and **Defender for open-source relational databases** for the
      PostgreSQL Flexible Server.
- [ ] **Alerts land somewhere a human sees them** — a Teams channel or pager,
      not an unread inbox. Write down who triages and within what window. An
      IDS whose alerts nobody reads will not survive a follow-up question.
- [ ] **Diagnostic settings on**, shipping firewall logs, NSG flow logs and
      Defender alerts to a Log Analytics workspace with a defined retention
      period.

## Step 3 — Anti-virus / anti-malware

Our Microsoft footprint makes this the cheap one. If we hold **Microsoft 365
Business Premium**, Defender for Business and Intune are already included —
check before buying anything.

- [ ] **An agent on every in-scope workstation and on the application compute.**
      Partial coverage reads as no coverage.
- [ ] **Centrally managed through Intune**, so a coverage report can be exported
      on demand. Per-machine consumer installs give us nothing to show.
- [ ] **Tamper protection enabled and local administrator rights removed**, so
      users cannot disable, uninstall, or add exclusions. The policy names this
      specifically.
- [ ] **Definitions update automatically, daily.** Monthly is the floor; daily
      is the norm and reads better.
- [ ] **A scheduled full scan runs weekly.** Real-time protection alone does not
      satisfy the requirement.
- [ ] **The server side is covered** — by Defender for Servers on a VM, or by an
      explicit immutable-container argument plus Defender for Containers image
      scanning. Do not leave the compute unmentioned.
- [ ] **Entra ID Conditional Access blocks non-compliant devices** from company
      resources.
- [ ] **Export a coverage report now** and file it.

## Step 4 — Network segmentation

- [ ] **A dedicated subscription** (or at minimum a dedicated VNet and resource
      group) for this workload, with **no peering, VPN, or ExpressRoute** to the
      corporate network or to any other client workload.
- [ ] **Separate subnets** for application, database (delegated), and private
      endpoints, each with its own NSG.
- [ ] **Database subnet accepts traffic only from the application subnet.**
- [ ] **User-defined route forces all egress through the firewall** — no subnet
      holds a direct internet path.
- [ ] **Dev and staging hold no real Amazon data** and share no network with
      production.
- [ ] **Office network**: staff devices on a VLAN separate from guest Wi-Fi and
      any server segment, inter-VLAN denied by default.
- [ ] **Production access limited to named individuals** via Entra ID groups,
      MFA enforced by Conditional Access, ideally time-bound through PIM.
      Reviewed quarterly.

## Step 5 — What they will look at next

The resubmission is a fresh review of the **whole** profile. Do not let the next
decline come from a neighbouring control. No-PII lightens several of these but
removes none of them.

- [ ] **Encryption in transit** — TLS 1.2+ everywhere, internal hops included;
      `require_secure_transport` on Postgres.
- [ ] **Encryption at rest** — Azure encrypts by default; state it, and use
      customer-managed keys in Key Vault if we want a stronger answer. Confirm
      backups are encrypted too.
- [ ] **Centralised logging** — Log Analytics with defined retention and alerts
      on unauthorised access attempts.
- [ ] **Access control** — least privilege via Azure RBAC, MFA everywhere,
      quarterly access reviews, documented offboarding.
- [ ] **Incident response plan** — written, with the DPP's **24-hour** breach
      notification to Amazon built in. A hard deadline in the policy, and
      reviewers ask about it.
- [ ] **Data retention and deletion** — lighter for us with no PII, but still
      state a retention period for the Amazon data we do hold and a mechanism
      that enforces it.
- [ ] **Vulnerability management** — dependency and container image scanning,
      a patching SLA by severity.
- [ ] **Change management** — peer-reviewed changes, no direct pushes to
      production.

---

## Evidence pack

Amazon may never ask. Assembling it is how we find out whether the answer is
true. Keep it access-controlled — and **not in this repo**.

1. NSG and Azure Firewall rule export, with a dated rule-review record.
2. Azure Firewall IDPS configuration showing mode **"Alert and deny"** (or the
   equivalent for whichever path we chose), plus a Defender for Cloud screen
   showing the plans enabled.
3. Intune / Defender coverage report: device count, agent version, definition
   date, last full scan, tamper protection state.
4. A one-page network diagram showing subscription boundary, subnets, and the
   forced-tunnel egress path. It makes the segmentation answer write itself.
5. Entra ID access list for the production subscription with MFA status.
6. The written incident response plan and retention policy.
7. Screenshot of the PostgreSQL Flexible Server networking blade showing
   private access and no public endpoint.

> Keep credentials, tokens, connection strings, subscription IDs, internal
> hostnames, and IP addresses out of this repository. The evidence pack
> references them; the repo should not contain them.
