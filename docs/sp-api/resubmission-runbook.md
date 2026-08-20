# Resubmission runbook

## Ground rules from Amazon's decline notice

- **Do not reopen case `SPC-USAmazon-2005511449123856`.** Amazon states plainly
  that appeals are not handled in the existing case.
- Submit a **new case** with an **updated Developer Profile**.
- Update the profile itself at
  <https://sellercentral.amazon.com/developer/register> — the corrected answers
  have to live in the profile, not only in a case comment.

## Sequence

1. **Work `implementation-checklist.md` to completion.** Any control we cannot
   truthfully tick is a control to build, not to word around. Resubmitting the
   same environment with better prose is the fastest route to a second decline
   and burns reviewer goodwill.

2. **Assemble the evidence pack** (bottom of the checklist). If a screenshot
   cannot be produced, the control is not in place — that is the point of the
   exercise.

3. **Fill in `network-security-controls-response.md`.** Replace every `[[ ... ]]`
   with a fact. Then grep the text for `[[` before pasting anywhere.

4. **Have a second person read it cold**, checking one thing: *does every
   sentence describe something that is true today?* Not "planned", not
   "in progress". Today.

5. **Re-read the rest of the profile.** The resubmission is a fresh review of
   every answer, not just the failed one. Anything that was thin the first time
   is now a live risk — see Step 5 of the checklist. Answers about encryption,
   logging, access control, incident response, and data retention deserve the
   same treatment as this one.

6. **Right-size the roles requested.** Only ask for the SP-API roles the Wix
   feeder actually uses. Restricted roles that grant PII trigger the strictest
   review and the heaviest obligations; requesting one we do not need converts
   an easy approval into a hard one.

7. **Submit the new case.** Reference the prior case number for continuity and
   state plainly what changed — Amazon reviewers respond well to a short cover
   note of the form:

   > Our previous Developer Profile submission (case
   > `SPC-USAmazon-2005511449123856`) was declined on the network security
   > controls question. We have since [[implemented X, Y, Z]] and have updated
   > our Developer Profile to describe our firewall, IDS/IPS, anti-malware, and
   > network segmentation controls in full. Evidence is available on request.

8. **Keep a copy of exactly what was submitted**, dated, alongside this
   document. If there is a second decline, the diff between submissions is the
   most useful diagnostic we will have.

## Expectations

- Review typically takes a couple of weeks; there is no expedite path.
- A second decline on the same question means a control is genuinely absent —
  reread the "not on a major cloud provider" table in the response draft, since
  the usual culprit is a hosting model that cannot support a real IDS/IPS.
- If a control is impossible in our current hosting, moving the workload is a
  legitimate and often quicker fix than arguing the point.

## Reference material

- Network Protection Guidance —
  <https://developer-docs.amazon.com/sp-api/docs/guidance-for-network-protection-in-sp-api>
- Key Security Control Guidance —
  <https://developer-docs.amazon.com/sp-api/docs/guidance-to-address-key-security-controls-in-sp-api-integration>
- Security and Compliance Overview —
  <https://developer-docs.amazon.com/sp-api/docs/security-compliance-overview>
- Technical papers (the whitepapers the decline notice points to) —
  <https://developer-docs.amazon.com/sp-api/docs/technical-papers>
- Acceptable Use Policy —
  <https://sellercentral.amazon.com/mws/static/policy?documentType=AUP&locale=en_US>
- Data Protection Policy —
  <https://sellercentral.amazon.com/mws/static/policy?documentType=DPP&locale=en_US>
