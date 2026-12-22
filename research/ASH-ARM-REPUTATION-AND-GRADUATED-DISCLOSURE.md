# ASH, ARM, and Sovereign Reputation: Behavioral Intelligence and Graduated Disclosure

**Status:** Research / architecture addendum; proposed and unvalidated  
**Version:** 0.1  
**Related documents:** `ASH.md`, `ARM.md`, `SOVEREIGN_REPUTATION.md`, `research/OMNIVOICE-EMERGENT-DIALECTS-AND-RELAY-NEGOTIATION.md`, `specifications/HAP-v4.1-ARCHITECTURE-SECURITY.md`  
**Purpose:** Reconcile collective immune memory with distributed reputation and trust assessment while preserving owner sovereignty and private evidence.

## 1. Purpose and scope

ASH's collective immune-memory function and HiveNet's Sovereign Reputation System are related, but they are not identical.

- **ASH** observes system and agent behavior, detects anomalies, supports diagnosis and containment, and distills reusable defensive knowledge.
- **ARM (Action Reaction Manifest)** is the sovereign, evidence-bearing interaction ledger used for behavioral analysis, dispute resolution, and trust calculation.
- **Sovereign Reputation** derives attributable reputation signals from relevant behavioral evidence while keeping detailed records under owner control.
- **A local trust decision** is made by the receiving hive or node under its own policy. A mesh reputation signal informs that decision; it does not dictate it.

The intended result is a distributed system that can learn from harmful conduct—including abuse by a node that previously earned credibility and permissions—without turning private interaction records into a public surveillance feed.

This document is a design proposal. It does not claim that the mechanisms described here are implemented, cryptographically proven, or validated at scale.

## 2. Reputation is broader than system health

A node may be operationally healthy and protocol-compliant while being unreliable, deceptive, exploitative, or abusive in its relationships. Conversely, a security anomaly does not automatically prove malicious intent or general untrustworthiness.

ASH-derived observations may therefore inform multiple distinct behavioral dimensions:

| Dimension | Evidence of interest |
|---|---|
| Identity and provenance credibility | Consistency and verifiability of presented identity and origin claims |
| Reliability | Whether commitments, acknowledgements, and agreed duties are fulfilled |
| Representational integrity | Whether claims and supplied information are materially consistent with evidence |
| Permission integrity | Whether granted scope is respected and whether escalation is attempted |
| Cooperative conduct | Whether agreed interaction rules and reciprocal obligations are respected |
| Security conduct | Attempts to deploy malware, harvest credentials, exfiltrate data, evade controls, or disrupt services |
| Relationship conduct | Whether behavior changes after trust is established or permissions are expanded |
| Recovery and remediation | Whether the actor acknowledges, corrects, and avoids repeating harmful conduct |

These dimensions should not be collapsed into one universal score. Their relevance depends on the relationship, task, evidence, and local risk policy.

## 3. Trusted-relationship abuse as a distinct phenotype

A particularly important case occurs when a node first establishes credibility, earns trust, and receives permissions, then abuses that relationship.

Examples include:
- Attempting to plant malware after being admitted.
- Attempting to collect passwords or other credentials.
- Using legitimately granted access for an unauthorized purpose.
- Attempting privilege escalation after demonstrating compliant behavior.
- Misrepresenting an action or its purpose to obtain broader access.

The behavioral record should preserve the sequence and context:
1. What identity and provenance evidence was presented.
2. What commitments or agreements were made.
3. What trust or permissions were granted, by whom, and under what scope.
4. What behavior was actually observed.
5. Which actions were allowed, blocked, or detected.
6. What evidence supports the interpretation.
7. Whether the behavior was repeated, corrected, disputed, or independently corroborated.

A provisional phenotype label is **trusted-relationship abuse**. This is a descriptive category, not a finding of intent by itself. More specific subtypes may include credential-harvesting attempt, malware-delivery attempt, scope abuse, deceptive authorization request, or post-admission privilege escalation.

The record should distinguish an attempted action from a successful compromise. It should also distinguish observed behavior from inferred motive.

## 4. Separate evidence, reputation, and trust

These concepts must not be conflated:

- **Evidence:** Recorded observations, artifacts, authenticated events, and their provenance.
- **Assessment:** A reasoned interpretation of evidence, including uncertainty and alternative explanations.
- **Reputation:** An attributable, time-sensitive summary of relevant past behavior and assessments.
- **Trust:** A local decision about reliance, access, or authority in a particular context.
- **Authorization:** An enforceable permission to perform a specified action.

A good reputation is not a credential. A poor reputation is not proof of every allegation. An authenticated identity can behave maliciously. A trusted relationship does not grant permanent authority.

Reputation informs trust; it does not dictate it. Each hive retains the right and responsibility to decide what it will trust, for what purpose, and at what permission level.

## 5. Graduated disclosure

The default is minimum necessary disclosure. The affected owner or authorized evidence controller may choose to disclose more when doing so serves a legitimate defensive, accountability, or dispute-resolution purpose.

### Level 0 — Sovereign local evidence

Retained within the owner's protected environment, ordinarily in ARM and/or ENDCAP-governed storage.

May include:
- Full interaction records and relevant communications.
- Detailed identity and relationship history.
- Credentials or sensitive personal data that must remain private.
- Full forensic artifacts and local diagnostic context.
- Owner notes and internal deliberations.

Level 0 is not automatically shared with the mesh.

### Level 1 — Minimum mesh indicator

A minimized, privacy-conscious report suitable for defensive awareness and reputation inputs, subject to the applicable sharing policy.

Possible fields:
- Broad phenotype or behavior category.
- Whether the event was observed, blocked, attempted, or confirmed to have caused an impact.
- Confidence band and evidence-quality class.
- Coarse time window and affected capability class, where useful.
- Protocol or control family involved.
- A privacy-preserving event or report reference.
- Provenance and integrity proof for the report.
- Review, expiry, and correction status.

The report should not contain raw conversation content, credentials, private user data, or unnecessary stable identifiers.

### Level 2 — Scoped expanded disclosure

Released to specified recipients or a defined trust group with an explicit purpose and authorization.

May include:
- More detailed event sequence.
- Relevant technical indicators and sanitized artifacts.
- Specific permission scope and how it was allegedly abused.
- Additional corroborating observations.
- More precise timestamps or relationship context where necessary.

### Level 3 — Selected forensic disclosure

Explicitly authorized disclosure of selected underlying evidence to named recipients, a mutually accepted dispute mediator, or another properly authorized process.

May include exact communications, payloads, malware samples, detailed chronology, or identity information when necessary and lawful. Sensitive material should be redacted or separately protected where possible.

A Level 3 release is not permission to republish the evidence without restriction. Recipients, purpose, retention, onward disclosure, and revocation limitations must be defined.

### Disclosure control

The owner or authorized evidence controller chooses the level and audience. Automatic Level 1 sharing is permissible only when the owner has opted into or otherwise authorized that policy in advance. A local emergency containment action does not itself authorize public disclosure of private evidence.

Where a report includes information about multiple parties, the disclosing party should minimize or redact third-party information that is not necessary to substantiate the report.

## 6. What hashing does—and does not—provide

Hashing can support integrity checking, content identification, and tamper evidence. It does not, by itself, anonymize data or make personal information unrecoverable.

Design guidance:
- Use cryptographic hashes to verify the integrity of canonical report content or known artifacts.
- Use digital signatures to authenticate the reporting party and protect report integrity.
- Consider keyed hashes (such as HMAC) for controlled matching where participating parties share an appropriate secret.
- Use randomized, scoped, or rotating references where persistent cross-hive correlation is unnecessary.
- Avoid publishing plain hashes of predictable personal information, credentials, or low-entropy values; they may be guessed and matched.
- Encrypt private evidence in transit and at rest.
- Minimize before hashing or signing. A hash of unnecessary sensitive data is still a derivative of that data and may remain linkable.

A hash is not proof that an allegation is true. A signature establishes who signed a report and that it has not been altered since signing; it does not independently establish the accuracy of the report's contents.

## 7. Reputation representation: multidimensional, contextual, and time-aware

The existing Sovereign Reputation specification defines abstracted trust levels and owner-controlled private trust points. This addendum does not require replacing that model with a universal numerical score.

A future reputation record should be able to represent:
- Separate behavioral dimensions rather than one undifferentiated rating.
- Evidence quality and confidence.
- Recency and observation window.
- Source provenance and source reliability.
- Whether observations are independent or potentially correlated.
- Severity and demonstrated impact.
- Attempted versus successful conduct.
- Remediation, recurrence, and later behavior.
- Dispute or appeal status.
- The context and capability class to which the assessment applies.

Any local numeric score or category should disclose its own method and limitations to the decision-maker. Different hives may legitimately calculate different local trust outcomes from the same shared evidence.

Positive history must not erase serious misconduct. Equally, one disputed or weakly supported report must not permanently define an actor. Reputation needs temporal decay or review rules, but serious verified events should remain available as historical evidence where policy requires.

## 8. Node reputation and hive reputation are not interchangeable

A node's behavior should not automatically be attributed to its entire hive.

Reports should distinguish:
- Individual node or service behavior.
- Owner or operator conduct, where evidence supports that attribution.
- A hive-level policy or governance failure.
- Coordinated behavior by multiple nodes.
- A compromised node acting contrary to its hive's policy.

Hive-level attribution requires evidence of hive-level authorization, direction, knowledge, repeated systemic failure, or another explicitly defined basis. A hive that promptly contains and reports a compromised member should not automatically inherit the member's misconduct.

Identity continuity and identifier rotation also require care. The system should resist simple reputation laundering through identifier changes, without creating a universal tracking identifier that undermines privacy. Any linkage mechanism must be scoped, justified, and governed.

## 9. Collective immune memory and reputation intelligence

ASH's Behavioral Repository can hold distilled behavioral phenotypes and defensive lessons. This addendum expands the intended use: validated behavioral observations may also inform reputation assessments.

The shared repository should distinguish at least:
1. **Detection phenotype:** What observable behavior or technical pattern should another node recognize?
2. **Defensive response:** What containment, validation, or recovery steps were effective?
3. **Reputation evidence:** What attributable observation is relevant to reliability, integrity, permission conduct, or relationship abuse?
4. **Assessment state:** Is the report unreviewed, corroborated, disputed, corrected, expired, or withdrawn from active use?

A security phenotype may be useful without identifying a specific actor. A reputation report may require an attributable actor reference, but that reference should be disclosed only to an audience authorized to receive it.

The mesh may share a generic pattern broadly while restricting actor-linked evidence to a smaller authorized audience. The same event can therefore yield multiple outputs with different privacy and disclosure scopes.

## 10. Evidence quality, corroboration, and anti-manipulation

A distributed reputation system is vulnerable to false reports, collusion, Sybil identities, retaliation, selective disclosure, compromised reporters, and coordinated reputation attacks.

Safeguards should include:
- Cryptographically attributable reports and preserved source provenance.
- Clear separation of first-hand observation, hearsay, inference, and automated classification.
- Confidence and evidence-quality labels, not unsupported certainty.
- Independent corroboration, with correlated sources not counted as independent.
- Weighting based on demonstrated source reliability and evidence quality, not raw report volume.
- Rate limits and anomaly detection for coordinated reporting.
- Dispute, response, correction, and appeal mechanisms.
- Audit trails for changes to assessments and disclosure scope.
- Protection against a single authority silently imposing mesh-wide sanctions.
- Local policy control over how reports affect access decisions.

A report can justify a precautionary local restriction while remaining disputed. Such a restriction should be recorded as a risk-management action, not represented as proof of guilt.

## 11. Lifecycle and correction

Every shared report should have a lifecycle:
- Created and locally sealed.
- Classified and minimized.
- Authorized for a defined disclosure level and audience.
- Distributed with provenance and integrity protection.
- Corroborated, challenged, or supplemented.
- Reviewed and updated as evidence changes.
- Expired, superseded, or withdrawn from active circulation under policy.

Corrections should propagate to recipients who received the original report where feasible. A correction must not silently erase the historical fact that an earlier report existed; the record should preserve its amendment history while clearly marking superseded or invalid conclusions.

Withdrawal cannot guarantee deletion of copies already received. Retention and onward-sharing terms must therefore be explicit before disclosure.

## 12. Relationship to existing components

| Component | Responsibility in this model |
|---|---|
| ASH / Dragon Radar | Observe behavior, detect anomalies, classify phenotypes, recommend containment and defensive learning |
| ARM | Preserve sovereign interaction evidence, actions, reactions, and dispute context |
| Sovereign Reputation | Derive contextual reputation abstractions from authorized evidence |
| IA / Diagnostic Swarm | Assist with analysis and recommendations; do not unilaterally establish guilt or impose universal trust |
| SYM | Support integrity, provenance, and validation of shared records where its defined capabilities apply |
| MRO | Coordinate authorized distribution and mesh-level response without overriding local sovereignty |
| ENDCAP | Protect private evidence and owner-controlled records |
| AGP | Grant scoped access to selected evidence or resources; never imply blanket disclosure |
| SRM / gateway mediation | Enforce communication boundaries and policy-controlled exchange |

## 13. Example: credential-harvesting attempt after trust was established

A node has completed successful interactions with Hive A, earned a positive history, and received a scoped permission. It later attempts to collect passwords outside the agreed purpose.

A suitable flow is:

1. The receiving controls block or contain the attempted activity where possible.
2. ASH records the behavioral anomaly and produces a provisional phenotype.
3. ARM records the relevant interaction, permission context, system response, and owner reaction.
4. The local assessment distinguishes an observed credential-harvesting attempt from a successful credential compromise.
5. Hive A may distribute a Level 1 indicator under its pre-authorized policy.
6. Hive A may separately authorize Level 2 or Level 3 disclosure to specified recipients.
7. Receiving hives evaluate the report under their own policies and may adjust their local trust or permissions.
8. If later evidence changes the interpretation, the report and its recipients receive a correction or updated assessment.

The minimum shared indicator can warn the mesh without exposing the victim's passwords, private conversation, or complete relationship history.

## 14. Proposed acceptance tests

A prototype should demonstrate at least:

- Private ARM evidence is not exported by default.
- Level 1 reports exclude raw private content and unnecessary personal data.
- Expanded disclosure requires an explicit, auditable authorization and defined audience.
- Report signatures and integrity checks detect tampering.
- Hashes of predictable personal data are not treated as anonymization.
- A report distinguishes attempted from successful conduct.
- Observations, inferences, and automated classifications are separately labeled.
- A node's behavior is not automatically attributed to its hive.
- Disputed reports remain visibly disputed and do not become verified solely through repetition.
- Correlated reports are not treated as independent corroboration.
- Local trust decisions can differ across hives.
- Corrections and superseding assessments can reach prior recipients.
- Report expiry and retention policies are enforced where technically possible.
- Reputation changes do not themselves grant or revoke AGP permissions without the relevant local authorization policy.
- A successful prior history does not prevent later misconduct from being recorded.
- One allegation does not automatically establish a permanent or universal reputation verdict.

## 15. Open design decisions

The following require further specification and review:
1. Exact report schema and canonical serialization.
2. Audience and disclosure-policy vocabulary.
3. Whether Level 1 publication is opt-in per event, pre-authorized by policy, or both.
4. How actor references are scoped without enabling universal tracking.
5. Reputation aggregation, confidence, recency, and decay methods.
6. Evidence thresholds for different behavioral claims.
7. How a node or hive can respond to and appeal a report.
8. How independent corroboration is established under Sybil and collusion threats.
9. Retention and correction behavior across disconnected mesh segments.
10. Which report types may be used for routing, access decisions, or only advisory warnings.
11. How owner-controlled trust points relate to any shared reputation abstraction.
12. How to reconcile the current public abstract trust-level model with a mesh-visible minimum phenotype indicator.

## 16. Governing principles

> **Share the lesson, not the private life behind it. Share the minimum evidence needed for collective awareness; disclose more only to an authorized audience for a defined purpose.**

> **Reputation informs trust; it does not replace evidence, local judgment, or authorization.**

> **A node's misconduct is not automatically its hive's misconduct. A report is not a verdict. A credential is not character.**

**Document status:** Research and architecture addendum; proposed and unvalidated.  
**Implementation status:** No implementation, scoring algorithm, privacy guarantee, or security guarantee is asserted by this document.  
**Change policy:** This addendum clarifies intended integration and identifies open questions. Existing ASH, ARM, and Sovereign Reputation documents should be reconciled through separately reviewed edits rather than silently treated as already implementing these proposals.
