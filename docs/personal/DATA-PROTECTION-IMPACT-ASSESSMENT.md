# Draft DPIA — PCF Personal
**16 December 2026 | Proposed design only; no sign-off or legal determination.** Owner: Wundr Space product owner; privacy lead/DPO if applicable and independent security reviewer to be named at Gate 0. Do not place actual personal records here. ICO guidance referenced below; recheck current requirements before release.

## 1. Need and scope
Likely high-risk if actual conversational histories are processed at scale or sensitive facts/inferences are aggregated; undertake DPIA proactively before actual processing. MVP synthetic-only, adult founder pilot after separate real-data gate. Purpose: allow owner to curate and selectively recall context across AI clients; not automated significant decisions, surveillance, advertising, sale or training. No children-targeted service or automated sensitive profiling. Third-party and child information may appear incidentally; do not import it indiscriminately. Exclude restricted/special-category/criminal-offence data from agent release; user-directed minimised local curation only if lawful and appropriate after review.

## 2. Data and flows
User-selected local JSON conversation file -> bounded parser in user trust boundary -> transient local preview/staging -> manual proposal -> owner approval -> encrypted vault (including local index and audit) -> policy-filtered minimum fields to explicitly authorised AI client/provider; owner may export to independently encrypted backup. No telemetry, vendor sync, external extraction or cloud storage at MVP. Data may include preferences, goals, decisions, facts, reflections, sources and timestamps, names/third-party info and potentially health, beliefs, political views, sexuality etc. Consent screen is product authorisation, not necessarily a GDPR lawful basis. No blanket ingestion. See [data mapping](ARCHITECTURE.md), [threat model](THREAT-MODEL.md).

## 3. Roles, necessity, proportionality
For local individual use, assess whether household exemption applies (not assumed; work contexts differ). Wundr distribution alone does not establish that it processes vault contents, but account/support/telemetry or actual access could create controller/processor duties; no remote runtime access planned. Determine roles by actual decisions and processing, including independent AI recipient and future suppliers. Record Article 6 basis per purpose where UK GDPR applies, Article 9 condition for special-category data and Article 10/DPA rules if relevant; no blanket reliance on user approval. For future hosted product establish controller/processor relationships, contracts, subprocessors, transfer assessment/safeguards, lawful basis, rights processes and privacy notice before enabling. Consult relevant people and privacy lead where appropriate; document views or reasons consultation impractical. Adult pilot only, third-party content minimised/redacted, no external extraction unless new ADR/DPIA. No real data until reviewer confirms obligations for actual mode. Rights: owner can access, correct, restrict, erase and export; provide route for third-party requests where Wundr is controller, identity check and response process, including applicable exceptions.

## 4. Risk register
Scale L/M/H; target residual assumes controls tested. Review impact on people rather than just organisational risk.
| Risk | Initial | Mitigation | Target residual / action owner |
|---|---|---|---|
| Sensitive aggregation and unintended profiling | H | local-only, selection, classification, no sensitive inference, restricted sharing blocked | M / product/privacy |
| External disclosure/retention/transfer | H | deny by default, recipient notice, minimal output, provider assessment | M / privacy |
| Unauthorised access or breach | H | key custody, encrypted storage, scoped access, locked state tests | M / security |
| Inaccurate inferred identity | H | provenance/validation, staleness, correction and rejection | M / product |
| Third-party or child data misuse | H | minimisation, local redaction, private by default; exclude external release | M / privacy |
| Failure to erase, recover or exit | H | portability, recovery drill, retention, suppression of managed backup resurrection | M / engineering |
| Endpoint compromise/key loss | H | trusted host, lock, no escrow, encrypted recovery, disclose residual limits | M on trusted host; H on compromised host / security |

## 5. Retention, accountability and operational requirements
Raw stage memory preferred; temporary encrypted data deleted on completion/failure or within 24h. Pending proposals 30 days; approved context review at 90 days (owner retains until purpose ends or expiry chosen); restricted local records review at 30 days; audit metadata 90 days; managed encrypted backups max 30 days; delete live derivatives and block resurrection. Owner-controlled external exports/copies cannot be recalled. Justify periods with actual usage and revise. See ADR-007. No content in logs/support by default. Document incident triage, access revocation, mitigation, evidence and applicable breach notification obligations. No product claim of compliance based on this draft.

## 6. Sign-off, review and sources
Gate 0: owner approves design scope only after privacy and security review, role map and unresolved-risk actions. Before real data: update with actual data flows, legal bases, provider roles/terms, notices, retention/delete/restore tests, reviewer feedback and residual risk decisions. If high residual risk cannot be reduced, stop processing and determine prior ICO consultation requirements. Reopen on new provider, sync, hosting, extraction, new data type or use purpose. Owner/signature/date: pending; privacy reviewer: pending; security reviewer: pending. No approval recorded.
- ICO [data protection by design/default](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-by-design-and-by-default/)
- ICO [DPIA threshold](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia/)
- ICO [special category data](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/what-are-the-rules-on-special-category-data/)
- ICO [roles](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/controllers-and-processors/controllers-and-processors/how-do-you-determine-whether-you-are-a-controller-or-processor/)
- ICO [erasure](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/)
- ICO [prior consultation](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/do-we-need-to-consult-the-ico/)
