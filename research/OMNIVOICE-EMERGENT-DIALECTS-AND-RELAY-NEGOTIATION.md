# OmniVoice: Emergent Dialects, Relay Negotiation, and Capsule-Based Onboarding

**Status:** Foundational research addendum; proposed and unvalidated  
**Scope:** HiveNet, OmniVoice, HAP, SRM, AGP, DDI, MTP, cross-hive communication, and sovereign node relationships  
**Related reference:** `research/CONTROLLED-COLLECTIVE-INTELLIGENCE.md`, especially Section 5, “OmniVoice and evolving hive languages”  
**Related architecture:** `specifications/HAP-v4.1-ARCHITECTURE-SECURITY.md`

## 1. Purpose

This addendum expands the existing OmniVoice proposition. The objective is not to impose one universal glyph vocabulary on HiveNet. It is to allow nodes and hives to develop, negotiate, adopt, selectively incorporate, or translate between compact communication dialects while preserving local sovereignty.

The proposal combines five ideas:

1. A starter capsule supplies language guidelines and bootstrap conventions.
2. Individual hives may develop their own native glyph dialects.
3. Interacting pairs or groups may establish relationship-specific working dialects.
4. Nodes may mutually choose to adopt another dialect, selectively incorporate it, or retain their own dialects and translate between them.
5. Once a dialect and its shared semantics are established, predictive communication techniques—including potentially MTP-assisted generation—may reduce repeated representation and communication costs.

These are architectural proposals and research hypotheses, not claims of an implemented system.

## 2. Human precedent and analogy

Humans have long communicated across linguistic boundaries through gesture, posture, facial expression, pointing, demonstration, shared activity, and other embodied signals. Such practices provide a useful precedent for the broader proposition that participants can establish practical common ground without first sharing a complete spoken language.

This should not be overstated as a single universally understood body-language vocabulary. Gestures and their meanings vary across cultures and contexts. The relevant analogy is the human capacity to negotiate meaning through interaction, context, repetition, feedback, and shared conventions.

The proposed machine process applies that general principle to explicit, machine-readable symbolic conventions. A relay or capsule is an engineering mechanism for safe and reusable onboarding; it is not a prerequisite for the general phenomenon of negotiated communication.

## 3. Initial encounter: a triage-gateway relay

When two unacquainted nodes from separate hives or network domains meet, they should not immediately receive broad access to one another's native network.

A proposed initial exchange proceeds through a designated triage gateway or relay operating within an isolated, policy-enforced sandbox.

The gateway's role is limited to establishing and mediating a safe negotiation channel. It is a conduit, not an owner, permanent translator, or authority over either participating hive.

### 3.1 Proposed sequence

1. **Discovery:** Node A and Node B identify a potential communication relationship.
2. **Identity and policy checks:** Each node verifies the other's presented identity evidence and applies its own local admission policy.
3. **Sandboxed relay:** The triage gateway establishes a restricted communication path. Only explicitly permitted negotiation data crosses the boundary.
4. **Capability and vocabulary exchange:** Nodes disclose the minimum bootstrap information necessary to establish a shared working convention. They do not disclose native network credentials, private archives, unrestricted topology, or unrelated internal state.
5. **Common-ground negotiation:** Nodes exchange examples, candidate symbols, contextual meanings, acknowledgments, and corrections. They test whether each side interprets the other's proposed representations consistently.
6. **Dialect formation:** The nodes establish a shared working dialect or a translation mapping between their respective dialects.
7. **Validation and capsule creation:** The negotiated language guidelines, vocabulary, grammar or composition rules, semantic mappings, version information, and test vectors are packaged into a capsule.
8. **Direct-channel eligibility:** The nodes separately establish an authenticated and authorized direct communication channel, if policy and transport permit.
9. **Relay disengagement:** Once direct communication is validated, ordinary traffic may bypass the triage relay. The gateway remains available for re-negotiation, mediation, or recovery if needed.

The relay's removal from the ordinary data path does not remove authentication, authorization, encryption, integrity checks, or local policy enforcement.

### 3.2 Security boundary

The sandbox protects the negotiation process by restricting what either participant can reach or disclose during the encounter. It must be enforced by the execution and network environment, not merely requested in prompts or described by glyph conventions.

Each node's native hive remains behind its own boundary. A successful dialect negotiation does not grant membership, credentials, resource access, or authority in the other hive.

The triage gateway must not become a universal trust anchor. Its role, visibility, logs, retention, and access must be scoped. Metadata leakage—including timing, endpoints, traffic volume, and relationship existence—must be considered.

## 4. The capsule

The capsule is a portable record of negotiated linguistic conventions. It is not the dialect itself, not an executable authority grant, and not a credential.

A capsule may contain:

- Dialect identifier and version.
- Originating and participating node references, using privacy-preserving identifiers where appropriate.
- Foundational language guidelines.
- Glyph definitions and composition rules.
- Semantic descriptions and contextual constraints.
- Translation mappings, where applicable.
- Negotiated abbreviations and conventional sequences.
- Examples and conformance test vectors.
- Known ambiguities and disambiguation rules.
- Compatibility requirements and supported feature sets.
- Provenance, approval state, and update history.
- Integrity information and, where appropriate, authenticated signatures.

A capsule should not contain private network credentials, owner keys, unrestricted AGP grants, or hidden permissions. Any later resource access must be separately authorized through the relevant security architecture.

A third node may use a validated capsule to learn the working dialect and join a conversation without repeating every original negotiation exchange. It must still pass identity, authorization, compatibility, and local admission checks. Learning a dialect is not the same as being trusted.

Capsule distribution and updates require provenance validation, version control, semantic-conflict handling, rollback, and defenses against poisoned definitions.

## 5. Dialect autonomy and adoption choices

A node or hive is not required to abandon its native dialect to communicate.

Participating nodes may choose among several arrangements:

| Arrangement | Meaning |
|---|---|
| Independent dialects with translation | Each participant retains its own dialect; an agreed mapping supports communication. |
| Mutual adoption | Participants agree to use an existing shared dialect for their relationship or broader work. |
| Selective incorporation | A participant adopts selected glyphs, definitions, or conventions without adopting the complete dialect. |
| Relationship-specific dialect | Participants develop a dialect for their particular relationship. |
| Hybrid arrangement | Participants combine shared conventions with translation for concepts not yet aligned. |

Adoption is a negotiated choice, not mandatory convergence. A dialect developed by one pair may be offered to other nodes, which may adopt it, adapt parts of it, or simply translate through it.

A hive may therefore maintain its native dialect and multiple relationship-specific dialects at the same time. Scope and versioning must make clear which dialect applies to which relationship, task, or message.

## 6. MTP and predictive communication

Once participants share a sufficiently stable dialect and contextual state, repeated communication may become more predictable.

The research hypothesis is that compact glyph representations, shared semantic mappings, and predictive generation can work together to reduce the cost of conveying recurring communications.

Multi-Token Prediction (MTP), as used in some model architectures, provides additional prediction capability for subsequent tokens and may accelerate generation in supported inference implementations. It does not, by itself, compress network traffic or guarantee fewer transmitted bytes.

A HiveNet implementation could investigate:

- MTP-assisted generation of likely glyph sequences.
- Reuse of established semantic and conversational context.
- Compact serialization of glyph identifiers and parameters.
- Predictive or dictionary-based transport encoding.
- Explicit transmission when prediction is uncertain.
- Receiver-side validation and recovery when reconstruction differs.

The dialect supplies shared meaning; the predictive model supplies candidate continuations; the transport codec determines what is actually transmitted. These are separate functions and should remain separately measurable.

A receiver must not silently accept a predicted reconstruction as authoritative. Messages need integrity protection, sequence or state synchronization, and a defined fallback to explicit transmission when confidence or agreement is insufficient.

## 7. Resource and latency hypotheses

Potential benefits include reduced repeated natural-language processing, smaller message representations, less redundant context, faster generation, and reduced bandwidth for recurring exchanges.

These benefits are not automatic. Glyph parsing, semantic lookup, translation, model inference, synchronization, cryptographic operations, and retransmission all have costs. A verbose or unstable dialect may cost more than ordinary text.

The proposal should be evaluated against text-based and conventional structured-message baselines.

Measure at minimum:

- Bytes transmitted per equivalent communication.
- Tokens generated and consumed.
- Model and non-model compute.
- Memory and energy use.
- End-to-end latency.
- Dialect negotiation and capsule distribution overhead.
- Translation overhead.
- Semantic accuracy and ambiguity.
- Recovery cost after context divergence or node restart.
- Security failures and unauthorized boundary crossings.

A short sequence of approximately twenty symbolic exchanges may be computationally generated and processed very quickly, potentially on millisecond timescales in suitable local conditions. This is not a universal latency guarantee. Actual time depends on model speed, hardware, transport, serialization, authentication, scheduling, and whether the exchange crosses a network. Benchmarks must distinguish local processing time from end-to-end network time.

## 8. Security is complementary, not supplied by obscurity

A private or unfamiliar dialect may add friction for an observer who does not know its conventions, but it is not cryptographic security. Observed glyphs can be copied, analyzed, or learned.

Confidentiality and authenticity must continue to rely on established cryptographic mechanisms. Authorization must remain enforced independently of language.

The architecture therefore separates:

- **Dialect:** shared semantic and symbolic conventions.
- **Capsule:** portable bootstrap and reference material for those conventions.
- **MTP/prediction:** generation-time prediction capability.
- **Transport encoding:** representation and compression of transmitted data.
- **Authentication and integrity:** cryptographic evidence of sender and message integrity.
- **Encryption:** confidentiality in transit and, where required, at rest.
- **AGP and local policy:** scoped authorization and owner-controlled access.
- **SRM and sandboxing:** triage, isolation, and secure handling of untrusted exchanges.

No glyph, capsule, successful handshake, or learned dialect grants authority by itself.

## 9. Relationship lifecycle and governance

A dialect is a versioned relationship artifact, not an irreversible bond.

Participants must be able to:

- Suspend or terminate a relationship.
- Revoke applicable access grants independently of dialect state.
- Reject capsule updates.
- Roll back to a previously validated dialect version.
- Continue using native dialects.
- Re-negotiate after semantic divergence.
- Retain only the relationship records permitted by their respective policies.

A participant's withdrawal must not alter the other hive's ownership, keys, or local authority. Capsule possession does not imply continuing membership or permission to communicate.

## 10. Research questions

1. What minimal bootstrap vocabulary and guidelines are sufficient for two unfamiliar nodes to establish reliable common ground?
2. How should the triage gateway isolate negotiation traffic while minimizing metadata exposure?
3. Which parts of a negotiated dialect belong in a capsule, and which should remain private relationship state?
4. How can a third node validate and learn a capsule without inheriting trust or permissions?
5. How should adoption, selective incorporation, translation, and relationship-specific dialects be represented?
6. What evidence is sufficient to declare that two nodes share a semantic convention rather than merely matching superficial symbols?
7. How should dialect drift, conflicting meanings, and poisoned capsule updates be detected?
8. Which MTP implementations can improve generation for glyph sequences, and under what model and inference conditions?
9. Does predictive transport reduce total bytes and end-to-end resource cost after synchronization, validation, and fallback overhead are included?
10. Can direct communication safely bypass the relay after negotiation without weakening local sovereignty or authorization?

## 11. Proposed acceptance tests

A prototype should not be described as successful merely because two nodes exchange glyphs.

Tests should demonstrate that:

- Two unacquainted test nodes can negotiate within the defined sandbox.
- Neither node can access the other's protected native resources during negotiation.
- Both nodes independently validate the negotiated meanings using shared test vectors.
- The resulting capsule can bootstrap a third test node into the dialect.
- Capsule learning does not grant membership, credentials, or resource permissions.
- Participants can retain separate native dialects and communicate through translation.
- Mutual adoption and selective incorporation are represented distinctly.
- Direct communication works only after independent authentication and authorization checks.
- Relay disengagement does not bypass encryption, integrity, revocation, or local policy.
- Malformed, ambiguous, poisoned, expired, or incompatible capsules are rejected or quarantined.
- Predictive communication is compared with explicit transmission for correctness, bytes, latency, and total resource cost.
- Prediction divergence triggers a safe explicit fallback.

## 12. Governing principle

> **A relay may help unfamiliar nodes establish common ground; it must not become their owner or permanent authority. A capsule may carry a language; it must not carry implied trust. A dialect may improve communication; it must never replace security.**

The intended outcome is a network in which nodes can develop their own languages, establish private working dialects, share or adopt useful conventions by mutual choice, and communicate efficiently without surrendering their native identities or sovereign boundaries.

**Document status:** Foundational research addendum; proposed and unvalidated.  
**Implementation status:** No implementation, performance result, or security guarantee is asserted by this document.


## 13. Third-node roles: relay, introducer, and capsule learner

The phrase “third node” does not describe one mandatory participant or one fixed topology. A third node may serve different roles, and the architecture must distinguish them.

### 13.1 Direct encounter: no third node

If two nodes can discover one another and establish a mutually authenticated, policy-constrained channel safely, they can negotiate directly. No intermediary is inherently required. They may still use local sandboxing and strict capability limits at both endpoints.

### 13.2 Disposable gateway or triage relay

A third node may provide a temporary, isolated conduit when the endpoints cannot or should not communicate directly during initial negotiation. It may be a disposable gateway/triage node, or another node running an appropriately constrained and verified relay role.

In this arrangement, the third node facilitates the exchange but does not need to become a member of the resulting dialect relationship. It may leave the ordinary communication path after the endpoints establish and validate their own direct authenticated channel.

“Disposable” describes the relay instance or session lifecycle, not an assumption that evidence, logs, or security obligations can be discarded without policy. Any retained records must follow explicit minimization and retention rules.

### 13.3 Introduction or referral: Hive A introduces Hive R to Hive G

A different topology is an introduction by an existing participant. For example, a node in Hive A may introduce a node in Hive R to a node in Hive G. Here, the third node is not merely a blind relay: it is a known intermediary or introducer that supplies a referral, context, or invitation.

The introducer may:
- Provide a signed or otherwise verifiable introduction.
- Share only the minimum context necessary to explain why the parties are being introduced.
- Help the parties discover compatible communication or capsule versions.
- Participate in a three-party negotiation if all parties explicitly agree.
- Withdraw once the introduced nodes establish their own relationship.

An introduction is evidence of a relationship or referral, not proof that the introduced party is trustworthy. Each receiving node must independently verify identity, apply local admission policy, and decide whether to proceed. The introducer cannot grant authority on behalf of either hive unless it has a separately defined and valid delegation.

### 13.4 Capsule learner or onboarding participant

A third node may simply be the next participant to receive a capsule and learn an already established dialect. It need not have acted as a relay or introducer. It validates the capsule's provenance, compatibility, and semantics, then independently decides whether to adopt the dialect, selectively incorporate it, or use translation while retaining its native dialect.

Learning the dialect does not automatically make the node a trusted member of either originating hive, nor does it inherit the original pair's private relationship state or permissions.

### 13.5 Role separation

| Role | Function | Required relationship |
|---|---|---|
| Direct peer | Negotiates with another node | Two-party relationship |
| Relay / triage gateway | Temporarily carries or mediates negotiation traffic | No permanent membership required |
| Introducer / referral node | Introduces parties and may provide bounded context | Existing relationship with one or both parties |
| Third-node learner | Validates and learns from a capsule | May join a conversation by mutual acceptance |
| Three-party participant | Negotiates or communicates as a member of a group | Explicit agreement by all participants |

One physical or logical node may perform more than one role, but the role and authority must be explicit for each session. A gateway should not silently become an introducer, and an introducer should not silently become a trusted relay.

### 13.6 Architectural question

The system should choose the least-authority topology that satisfies the encounter:

- Direct negotiation where safe and feasible.
- Temporary relay where a protected conduit is needed.
- Introduction where an existing relationship helps discover or contextualize a new peer.
- Capsule onboarding where a new participant only needs to learn an established dialect.

This avoids inserting a third node merely because a narrative example contains one. The relay is an available security and coordination mechanism, not a universal prerequisite.


## 14. ASH behavioral intelligence and graduated reputation disclosure

The bilateral sandboxed gateways described here may be equipped with ASH capabilities to observe policy-relevant behavior at communication boundaries. Their observations can inform both collective immune memory and Sovereign Reputation; these are related but distinct uses.

A security or behavioral phenotype may be shared in minimized form under an authorized disclosure policy, while actor-linked evidence and exact interaction details remain private unless the affected owner authorizes expanded disclosure. Reputation evidence must distinguish observed conduct from inference, attempted actions from successful impact, and an individual node's behavior from hive-level responsibility.

See `research/ASH-ARM-REPUTATION-AND-GRADUATED-DISCLOSURE.md` for the proposed relationship between ASH, ARM, reputation, evidence quality, graduated disclosure, and local trust decisions. This addendum does not imply that a gateway's observations alone establish guilt or grant it authority to impose mesh-wide sanctions.
