# SP-API Developer Profile — Appeal Package

Amazon declined our Selling Partner API (SP-API) developer application. The
decline cited exactly one deficiency:

> **Question — Does your organization implement the following network security
> controls: firewalls, IDS/IPS, anti-virus/anti-malware and network
> segmentation?**

Reference case: `SPC-USAmazon-2005511449123856` (closed — **do not reopen**).

Amazon's instruction is explicit: a rejected profile is not re-argued in the
existing case. We update the Developer Profile answers and submit a **new**
case at <https://sellercentral.amazon.com/developer/register>.

## What's in here

| File | Purpose |
| --- | --- |
| [`network-security-controls-response.md`](network-security-controls-response.md) | The drafted answer to the failing question, control by control, with the facts we must fill in. |
| [`implementation-checklist.md`](implementation-checklist.md) | The controls themselves — what to actually stand up before we attest to anything. |
| [`resubmission-runbook.md`](resubmission-runbook.md) | Step-by-step for opening the new case and what to review before hitting submit. |

## Our situation

The integration targets **Azure** with **Azure Database for PostgreSQL**, and
handles **no buyer PII** — catalog, pricing, inventory, and aggregate sales
data only. That is the most favourable starting point available:

- Every one of the four controls maps to a named Azure service, so the answer
  can be specific rather than hand-wavy.
- No PII means **no Restricted SP-API roles**, which keeps us out of the
  strictest review tier and out of the 30-day PII deletion obligations.
- The feeder is outbound-only — nothing on the internet calls it — so the
  firewall story is unusually clean: every inbound rule is a deny.

The one real decision is which IDS/IPS we run, because that is almost certainly
what failed. Costs and trade-offs are laid out in the response draft.

## Read this before you touch the form

The Developer Profile is a **compliance attestation**, not a marketing
document. Every sentence we submit is a claim Amazon can audit, and the
Solution Provider Agreement lets them revoke access and pursue us for false
statements. So the order of operations is:

1. Implement or verify the control (`implementation-checklist.md`).
2. Capture the evidence that proves it.
3. *Then* write the answer describing it.

Do not reverse those steps. Nothing in
`network-security-controls-response.md` should be submitted until the
corresponding item in the checklist is genuinely true of our environment.

## Why we most likely failed

Amazon's reviewers reject this question for a small set of recurring reasons.
In rough order of frequency:

1. **A short or generic answer.** "Yes, we use firewalls and antivirus" is a
   near-automatic decline. Reviewers look for named products, where they are
   deployed, how they are configured, and who owns them.
2. **One of the four controls not addressed.** The question is a compound
   question. Answering three of four reads as "no" for the fourth. **IDS/IPS
   and network segmentation** are the two most commonly skipped.
3. **Cloud-provider defaults claimed as our controls.** "We host on AWS, which
   is secure" does not answer it. AWS's shared responsibility model puts
   security groups, NACLs, subnet design, GuardDuty and endpoint protection on
   *us*. We have to name what we configured.
4. **Scope drawn too narrowly.** The Data Protection Policy applies to every
   system that stores, processes, or transmits Amazon data — including staff
   laptops if data ever lands on them, and any laptop with production
   credentials on it. An answer that only describes the server environment
   leaves the endpoint half unanswered.
5. **No cadence or ownership.** Amazon wants to see that controls are
   maintained, not merely installed: update frequency, scan frequency,
   firewall rule review cycle, who monitors alerts.

The response draft is structured specifically to close all five gaps.
