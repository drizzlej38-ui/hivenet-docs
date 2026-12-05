# HAP v4.1 — Architecture Reconciliation and Security Specification

**Project:** SkyNet / HiveNet  
**Protocol:** HiveNet Agent Protocol (HAP)  
**Architecture:** Distributed Dynamic Intelligence (DDI) Neural Mesh  
**Design methodology:** S.P.E.E.D. — Symbiosis Protocol: Emergent Endogenic Design  
**Status:** Proposed architecture revision; not an implementation claim  
**Supersedes:** No existing document. Supplements HAP v4.0 concepts and existing HiveNet architecture.

---

## 1. Purpose and scope

HAP v4.1 reconciles the proposed Micro-Queen/Macro-Queen architecture, distributed specialist nodes, Glyph execution, and four-level AGP authorization model with the existing HiveNet architecture and Secure Resource and Messaging (SRM) subsystem.

The objective is to establish a security-conscious architecture that can be implemented incrementally on locally owned, resource-constrained hardware.

The architecture must preserve:

- Local-first sovereignty.
- Human authority over personal devices and data.
- Distributed cooperation without mandatory central control.
- Explicit, revocable permissions.
- Independent verification.
- Replaceable and heterogeneous components.
- Evidence-based capability claims.
- Operation under unreliable connectivity.

HAP is a communication and task-coordination protocol. It is not, by itself, an operating-system security boundary, cryptographic system, or guarantee of trustworthy execution.

## 2. Core architectural axioms

### 2.1 Local sovereignty

Private data, personal semantic context, and owner-controlled keys remain under the authority of the local device owner.

External processing requires an explicit, scoped authorization.

Local functionality must not depend on the continued availability of a global coordinator.

### 2.2 Bounded autonomy

Nodes may operate autonomously within explicitly granted capabilities.

Autonomy does not imply unrestricted authority.

A node's effective permissions must be enforced by its execution environment, not merely declared in its prompt, configuration, or capability description.

### 2.3 Distributed coordination

Coordination is a service, not an ownership hierarchy.

A coordinator can route, validate, and organize authorized work. It cannot acquire ownership or unrestricted control over participating devices.

### 2.4 Symbiotic development

S.P.E.E.D. encourages collaborative design between human contributors and AI systems.

AI-generated changes remain proposals until independently evaluated and authorized for adoption.

### 2.5 Evidence before claims

Every capability must be identified as implemented, designed, or experimental.

Agreement between multiple models is not proof of correctness, particularly when their sources, training, or reasoning are correlated.

## 3. Fractal brain topology

### 3.1 Local Brain — Micro-Queen

The Micro-Queen operates within the owner's local trust boundary.

Responsibilities:

- Interpret human intent.
- Maintain authorized private context.
- Translate requests into structured tasks and Glyph sequences.
- Apply local policy and owner permissions.
- Validate incoming results.
- Present consequential actions for human approval.

The Micro-Queen is replaceable. Its authority derives from the local owner and operating environment, not its model identity.

### 3.2 Macro-Queen — Distributed Coordinator

The Macro-Queen coordinates network-level activities.

Responsibilities:

- Route authorized tasks.
- Maintain node availability information.
- Validate protocol structure.
- Coordinate resource allocation.
- Track task states and acknowledgments.
- Distribute revocation and security notices.

The Macro-Queen should receive only the information necessary for these functions.

Cryptographic blinding is a design objective, not an automatic property of the architecture. Metadata, timing, traffic volume, routing relationships, and resource requests may still reveal information.

### 3.3 Specialist Nodes — Drones

Drones are bounded execution environments.

They may include:

- Deterministic software workers.
- AI-assisted specialist workers.
- Data-processing services.
- Storage and archival nodes.
- Network gateways.
- Security and validation workers.

A deterministic worker need not possess a natural-language model.

However, the absence of natural-language comprehension does not establish security. Malformed inputs, parser vulnerabilities, unsafe system calls, compromised dependencies, and malicious Glyph sequences remain possible.

### 3.4 Authority separation

No node may authorize its own privilege escalation.

A worker cannot independently grant itself additional capabilities, modify another owner's permissions, or appoint itself coordinator.

## 4. Four-level AGP authorization architecture

The four levels describe separate authorization concerns. They are not four independent proofs of identity.

### Level 1 — Node identity and attestation

Identifies the participating software instance and, where available, its hardware-backed identity.

Possible evidence:

- Node-generated cryptographic key.
- Public-key identity.
- Software version and build digest.
- Hardware-backed attestation where supported.
- Registration and ownership records.

Hardware fingerprints are not inherently unspoofable.

Attestation provides evidence about a device or software state, subject to the trustworthiness and limitations of the attestation mechanism.

### Level 2 — Capability constraints

Defines the actions a node may perform.

Examples:

- `FETCH_EXTERNAL_API`
- `PROCESS_ARCHIVE`
- `VALIDATE_MESSAGE`
- `GENERATE_RESULT`
- `STORE_ENCRYPTED_CHUNK`

Capability declarations must be enforced by the execution environment.

A worker without an authorized network interface should not be able to create an unrestricted network connection merely because its configuration requests one.

High-impact capabilities require additional controls and explicit authorization.

### Level 3 — Access Grant Pointer

AGP remains the SRM resource-access mechanism.

Existing v1 format:

`agp:v1:sha256:[content_hash]:[access_level]:ttl=[seconds]:thresh=[n/m]`

Established access-level concepts:

- `PREVIEW_ONLY`
- `READ_ONLY`
- `REMOTE_EDIT`

AGP authorization must additionally account for:

- Issuer identity.
- Intended recipient or recipient class.
- Resource identifier.
- Permitted operation.
- Expiration.
- Revocation state.
- Audience and purpose.
- Replay protection.
- Signature verification.
- Optional verification thresholds.

The existing content hash identifies content. It does not authenticate the issuer or prove that access is safe.

An AGP token is a reference and authorization mechanism, not necessarily a self-contained guarantee that the resource never moves. Transport and caching behavior must be specified separately.

### Level 4 — Hive designation

Identifies a node's network or community affiliation.

Hive designation is metadata and does not grant automatic privileges.

Membership may determine which discovery, coordination, and community services a node can access.

A compromised Hive designation may justify suspending that designation's network-level credentials or isolating affected traffic.

It must not silently transfer ownership or authorize destructive actions against otherwise sovereign devices.

### Authorization rule

Effective authority is the intersection of:

1. Verified node identity or accepted identity evidence.
2. Enforced local capabilities.
3. Valid resource-specific authorization.
4. Applicable network membership policy.
5. Local owner policy.

A failure at any required level denies the requested operation.

## 5. HAP message architecture

HAP's readable text format is a serialization convention, not a security mechanism.

Messages require a defined machine-readable representation and authenticated integrity protection.

### 5.1 Logical message fields

| Field | Purpose |
|---|---|
| `PROTOCOL_VERSION` | Protocol compatibility |
| `MESSAGE_ID` | Unique message identifier |
| `SENDER` | Authenticated sender reference |
| `RECIPIENT` | Intended recipient |
| `ROLE` | Declared functional role |
| `TASK_ID` | Task correlation |
| `ACTION` | Requested operation |
| `CAPABILITY_REQUIREMENTS` | Required permissions |
| `AGP_REFERENCE` | Optional resource authorization |
| `CREATED_AT` | Message creation time |
| `EXPIRES_AT` | Message expiration |
| `NONCE` | Replay protection |
| `PAYLOAD` | Structured task content |
| `SIGNATURE` | Authenticated integrity evidence |

### 5.2 Security envelope

The protocol implementation must define:

- Canonical serialization.
- Signature generation and verification.
- Key ownership and rotation.
- Replay detection.
- Message expiration.
- Authorization checks.
- Version negotiation.
- Error and rejection handling.

A future implementation may use established cryptographic libraries and authenticated encryption.

Cryptographic algorithms and key-management procedures must be selected and reviewed before the format is frozen.

Plain-text messages may remain available for human inspection, debugging, and offline documentation.

They must not be treated as authenticated merely because their fields appear legitimate.

### 5.3 Message lifecycle

`CREATED → AUTHENTICATED → AUTHORIZED → ACCEPTED → EXECUTING → COMPLETED`

Alternative states:

- `DECLINED`
- `EXPIRED`
- `REVOKED`
- `FAILED`
- `QUARANTINED`
- `CANCELLED`

A message acknowledgment is not proof that a task succeeded.

Task completion requires a verifiable result and a corresponding state transition.

## 6. Morphic Glyph execution

Glyphs separate semantic interpretation from executable task representation.

### 6.1 Responsibilities

The Micro-Queen interprets human requests and creates structured Glyph instructions.

The worker validates the instruction schema, checks authorization, and executes only permitted operations.

Example:

`GLYPH_FETCH_ARCHIVE`

This identifier alone is insufficient to authorize execution.

A complete request must specify:

- Operation identifier.
- Schema version.
- Required parameters.
- Resource reference.
- Capability requirements.
- Authorization reference.
- Execution constraints.
- Expected output format.

### 6.2 Glyph registry

The Glyph dictionary is versioned.

New Glyph proposals must pass:

1. Syntax validation.
2. Schema validation.
3. Capability review.
4. Security review.
5. Compatibility testing.
6. Authorized publication.

A coding agent may propose or generate Glyph definitions.

It cannot unilaterally promote its own definitions into trusted executable operations.

### 6.3 Injection resistance

Glyph execution reduces exposure to natural-language prompt injection in deterministic workers.

It does not eliminate:

- Malicious parameters.
- Parser exploits.
- Unsafe deserialization.
- Privilege escalation.
- Dependency compromise.
- Maliciously generated instructions.

Workers must validate every input independently.

## 7. SPEED biological mesh dynamics

These terms describe proposed computational mechanisms inspired by biological organization. They do not establish biological equivalence.

### 7.1 Neurogenesis

Creation of specialized worker instances for particular tasks.

Each instance receives a bounded capability set, resource allocation, and lifecycle.

### 7.2 Neural mitosis

Division of an overloaded workload into specialized child tasks or worker instances.

A parent may propose workload division.

Child workers must receive independently validated permissions.

They do not automatically inherit every parent capability, key, or resource grant.

### 7.3 Neural osmosis

Controlled exchange of contextual information, distilled findings, and transferable knowledge.

Shared information must have:

- Provenance.
- Classification.
- Intended audience.
- Authorization.
- Version information.
- Integrity verification.

Hashes can establish identity of known data but do not independently communicate or prove the meaning of an insight.

Raw private information must not be transferred under the assumption that calling it distilled makes it anonymous.

## 8. Security, isolation, and recovery

### 8.1 Isolation

Workers should operate with least privilege.

Possible mechanisms include:

- Separate processes.
- Restricted filesystem access.
- Network namespaces or equivalent controls.
- Resource limits.
- Restricted system calls.
- Read-only execution environments.
- Disposable working directories.

The strength of isolation depends on the host operating system and available enforcement mechanisms.

### 8.2 Two-phase containment

**Phase 1 — Revoke and contain**

- Stop affected task execution.
- Revoke applicable task grants.
- Disconnect or restrict compromised communication paths.
- Preserve permitted forensic evidence.
- Isolate affected resources.

**Phase 2 — Recover and regenerate**

- Verify the integrity of the recovery environment.
- Rebuild from a trusted baseline.
- Rotate compromised credentials.
- Validate software and dependencies.
- Require authorization before rejoining the mesh.

Cryptographic erasure may make encrypted data inaccessible when key handling is correctly designed.

It does not guarantee physical deletion of all flash-storage remnants.

### 8.3 Owner sovereignty and communal reclamation

A missed heartbeat, expired session, failed device, or unclaimed node does not transfer ownership.

Communal infrastructure participation requires explicit owner authorization or a separately established lawful ownership arrangement.

A blank node may offer onboarding, but cannot assume ownership or authority over the device.

### 8.4 Amnesiac onboarding

A newly provisioned node begins with minimal trusted state.

Onboarding establishes:

- Owner or authorized operator.
- Node identity.
- Local policy.
- Available capabilities.
- Network affiliation, if any.
- Optional service participation.
- Approved credentials.

No network affiliation is mandatory.

## 9. Shared compute and local-first routing

### 9.1 Compute heartbeat

Participating nodes may advertise limited operational telemetry:

- Available memory.
- CPU availability.
- Thermal state.
- Battery condition.
- Network availability.
- Declared capabilities.

Telemetry is advisory, can be stale or manipulated, and must not be treated as proof of execution capacity.

### 9.2 Task allocation

Task assignment should consider:

- Capability fit.
- Local authorization.
- Available resources.
- Reliability.
- Network conditions.
- Data classification.
- Expected cost.

No node is required to donate compute.

Participation must be opt-in, revocable, and subject to local resource limits.

### 9.3 Local-first transport

Preferred transport options include:

- Direct local network.
- Wi-Fi Direct where supported.
- Bluetooth for suitable low-bandwidth exchanges.
- Store-and-forward mechanisms.

External internet access should be restricted to explicitly designated gateway services.

A gateway is an egress boundary, not a universal authority.

## 10. DDI relationship

HAP provides communication, authorization references, and task lifecycle conventions.

DDI investigates the organization and development of intelligence across distributed components.

The distinction is important:

- HAP governs message and task exchange.
- AGP governs resource-access grants.
- SRM provides secure resource and messaging concepts.
- ENDCAP provides local-first encrypted storage and memory-vault mechanisms.
- DDI explores distributed developmental intelligence.
- SPEED provides the collaborative design methodology.

These systems may interoperate through documented interfaces without being collapsed into one implementation.

## 11. ENDCAP integration boundary

ENDCAP remains responsible for its own storage and cryptographic guarantees.

HAP may reference authorized ENDCAP resources through AGP.

The integration must preserve:

- Owner-controlled keys.
- Encrypted storage.
- Append-only ledger semantics where applicable.
- Manifest-last archive construction.
- Explicit access grants.
- Human-controlled approval.
- No provider access to plaintext by default.

A HAP coordinator must never receive an ENDCAP owner key merely because it coordinates a storage operation.

## 12. Minimum viable implementation

The first implementation should prioritize reliable protocol behavior over biological-mesh simulation.

### Stage 1 — Local protocol foundation

- Define a versioned HAP message schema.
- Validate required fields.
- Generate unique message and task identifiers.
- Implement task-state transitions.
- Record append-only task events.
- Reject malformed and expired messages.

### Stage 2 — Authorization

- Implement local node identities.
- Implement capability declarations.
- Implement local authorization enforcement.
- Define AGP validation and revocation interfaces.
- Add replay protection.

### Stage 3 — Two-node exchange

- Node A originates a task.
- Node B validates the message.
- Node B checks local capabilities.
- Node B accepts or declines.
- Node B returns a structured result.
- Node A validates the acknowledgment and result.

### Stage 4 — Specialist expansion

- Register additional worker types.
- Add resource-aware scheduling.
- Introduce task decomposition.
- Test isolated worker execution.
- Implement independent result validation.

### Stage 5 — Distributed transport

- Introduce peer discovery.
- Implement authenticated transport.
- Test network partition and recovery.
- Add opt-in compute pooling.
- Test revocation under disconnected conditions.

### Hardware constraints

Initial development should accommodate the Samsung Galaxy Tab A9+ and smaller Android devices.

The architecture should not require every node to host a large language model.

Lightweight deterministic workers, compact models, and remote-to-local task delegation within explicitly authorized boundaries are valid implementation choices.

## 13. Verification and acceptance criteria

No feature should be marked implemented without reproducible evidence.

Minimum tests:

| Area | Acceptance criterion |
|---|---|
| Message parsing | Malformed messages rejected |
| Authentication | Invalid signatures rejected |
| Replay protection | Repeated messages cannot repeat protected actions |
| Authorization | Unauthorized capabilities denied |
| AGP | Expired and revoked grants rejected |
| Glyphs | Unknown or invalid operations rejected |
| Lifecycle | Invalid task transitions rejected |
| Isolation | Worker cannot exceed enforced permissions |
| Ownership | Node cannot self-assign communal ownership |
| Recovery | Rebuilt node requires fresh validation |
| Privacy | Unnecessary semantic content excluded from coordinator telemetry |
| Resilience | Local operation survives coordinator unavailability where designed |

Tests must record:

- Environment.
- Software version.
- Test inputs.
- Expected outcomes.
- Actual outcomes.
- Failures.
- Limitations.

A passing test demonstrates the tested behavior, not universal security.

## 14. Implementation status vocabulary

Every architecture document and implementation report must distinguish:

**IMPLEMENTED:** Present in code and demonstrated through reproducible tests.

**DESIGNED:** Specified sufficiently to guide implementation but not yet demonstrated.

**EXPERIMENTAL:** Under investigation, with uncertain behavior or unresolved requirements.

**DEPRECATED:** Retained for historical reference but no longer recommended for new implementation.

No proposed capability may be represented as implemented merely because it appears in a protocol example.

## 15. Open security and research questions

The following require resolution before a production specification:

1. Canonical HAP serialization and signature envelope.
2. Cryptographic identity and key-rotation policy.
3. AGP issuer, audience, revocation, and delegation semantics.
4. Offline revocation behavior and acceptable stale-grant windows.
5. Secure execution isolation on Android.
6. Metadata leakage under Macro-Queen coordination.
7. Multi-node validation independence and collusion resistance.
8. Safe Glyph registry updates.
9. Ownership recovery and device re-provisioning.
10. Privacy-preserving telemetry and retention.
11. Cross-network trust and federation.
12. Integration contracts between HAP, SRM, AGP, and ENDCAP.

These are specification gaps, not reasons to assume the architecture is impossible.

## 16. Governing principle

> Cooperation must preserve autonomy.

No node, coordinator, Queen, network designation, or collective infrastructure acquires authority over a sovereign device merely through participation.

Coordination is earned through trust, explicit permission, demonstrated reliability, and continued consent.

---

**Document status:** Proposed HAP v4.1 reconciliation draft.

**Implementation status:** Not implemented by virtue of this specification.

**Change policy:** Existing HAP, SRM, AGP, ENDCAP, and HiveNet documents remain intact unless separately reviewed and approved for revision.

**Review requirement:** Security, protocol, and implementation review before adoption as a normative specification.
