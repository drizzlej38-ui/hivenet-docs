# HAP–SRM–ENDCAP Integration Contract v0.1

**Project:** SkyNet / HiveNet  
**Status:** Design reconciliation; proposed interface contract, not an implementation claim  
**Related specifications:** HAP v4.1 Architecture and Security; SRM; AGP v1 draft; ENDCAP v1 / v1-2r source and design records  
**Change policy:** Additive. This document does not replace or silently amend the referenced specifications.

---

## 1. Purpose

This document defines the boundaries and proposed integration contract among:

- **HAP** — agent messages, task routing, acknowledgments, and lifecycle.
- **SRM** — secure communications, content triage, sanitization, and resource-sharing workflows.
- **AGP** — scoped, revocable authorization to access a resource or perform an operation.
- **ENDCAP** — encrypted object/archive storage and retrieval.
- **HiveNet / DDI** — node coordination, specialist execution, and distributed intelligence research.

The goal is to prevent protocol responsibilities from being conflated. HAP message validity, SRM triage results, AGP authorization, and ENDCAP cryptographic integrity are separate checks.

## 2. Evidence and status discipline

The following distinctions apply throughout:

- **Existing definition:** Appears in the existing SRM, HAP, or AGP documentation.
- **Implemented in ENDCAP core:** Present in the reviewed ENDCAP v1/v1-2r implementation source and associated test records.
- **Proposed integration:** A boundary or behavior specified here but not yet integrated or demonstrated.
- **Open decision:** Requires owner or implementation review before the interface is frozen.

The reviewed ENDCAP source explicitly places AGP authorization outside the archive core. The archive implementation must not be described as enforcing AGP until an authorization gate is separately implemented and wired around protected operations.

## 3. Responsibility boundaries

| Component | Owns | Does not establish by itself |
|---|---|---|
| HAP | Message structure, sender/recipient routing, task identifiers, task states, acknowledgments | Sender authenticity, permission to access a resource, correctness of a result |
| SRM | Inbound triage, sanitization, detonation workflow, resource-sharing workflow, security reporting | Cryptographic authorization or proof that content is harmless |
| AGP | Issuer/recipient-bound resource grants, permitted operations, expiry, revocation, replay controls | Encryption, data integrity, or protection against a hostile node that already holds plaintext/key material |
| ENDCAP | Encrypted archives, chunk authentication, manifest validation, object storage/retrieval | Network authorization, remote identity, grant issuance or revocation |
| DDI / HiveNet | Task decomposition, node selection, coordination, validation strategy | Automatic authority over owner devices or private resources |

A message can be syntactically valid but unauthenticated. An authenticated message can be unauthorized. An authorized request can target a damaged archive. A cryptographically valid archive can contain malicious or misleading content. Each layer must make only the claim it can verify.

## 4. ENDCAP v1 facts that constrain integration

The reviewed ENDCAP v1/v1-2r source and design records establish the following implementation facts:

1. Archive encryption uses AES-256-GCM through the established cryptography library; no custom cryptographic primitive is introduced.
2. Each archive receives a fresh random 256-bit data key, wrapped under the owner key.
3. AGP signing keys are intended to be separate from encryption keys. The AGP design draft proposes Ed25519 owner signing keys; that proposal is not evidence that AGP is already integrated.
4. Chunks use per-archive keying and indexed nonces. Associated authenticated data binds object identity, chunk index, and final-chunk status.
5. The object identifier is random (128-bit identifier represented as 32 lowercase hexadecimal characters), not a plaintext content hash.
6. No plaintext content hash is stored. This avoids exposing a stable plaintext fingerprint that could enable possession-testing.
7. The manifest is written last and acts as the archive commit marker. Chunks without a manifest represent an incomplete archive, not a successful commit.
8. Retrieval authenticates chunks and total length through a temporary file before installing the destination. Failed retrieval removes the temporary file and leaves the destination untouched; existing destinations are not overwritten without explicit consent.
9. The reviewed implementation has pilot limits (16 MiB maximum chunk size, 65,536 chunks, 1 GiB maximum archive). These are implementation settings, not universal ENDCAP or AGP protocol limits.
10. The storage provider can observe format/version/algorithm, random object identifier, blob counts and sizes, and upload timing. Filename and other archive metadata are protected in the encrypted manifest.
11. A hostile backend can still cause memory pressure where a backend returns an entire blob before the caller can check its length. A bounded-read/streaming backend interface is documented as deferred, not implemented.
12. The ENDCAP archive core deliberately does not implement AGP authorization.

These facts mean the existing AGP conceptual field sha256:[content_hash] cannot simply be treated as the ENDCAP object identifier. They are different identifiers with different privacy and integrity semantics.

## 5. AGP reconciliation

### 5.1 Preserve the existing conceptual token

Retain the documented conceptual form:

    agp:v1:sha256:[content_hash]:[access_level]:ttl=[seconds]:thresh=[n/m]

Retain the established access-level names:

- PREVIEW_ONLY
- READ_ONLY
- REMOTE_EDIT

This string is a legacy/conceptual locator and display form. By itself it is not a complete authenticated grant and must not be accepted as sufficient authorization.

### 5.2 Resource identifier for ENDCAP

ENDCAP V1 uses a random object identifier and intentionally avoids plaintext hashes.

**Proposed integration:** AGP's structured grant should identify the ENDCAP resource using the ENDCAP object identifier, in typed fields such as:

- resource_type = "endcap_object"
- resource_id = the 32 lowercase hexadecimal object_id

Do not silently substitute a plaintext hash, ciphertext hash, or manifest hash into the existing content_hash field. A future AGP version may support typed resource identifiers. Until then, the mapping must be explicit in an integration envelope and documented as an extension.

A ciphertext or manifest digest may be useful as an integrity/reference field, but it is not the ENDCAP object identity and must not be confused with a plaintext hash.

### 5.3 Proposed signed grant envelope

The AGP V1 draft proposes a structured grant containing:

- Issuer public key.
- Recipient public key.
- Unique grant identifier.
- Issued-at time.
- Resource type and identifier.
- Permitted operations.
- Access level.
- TTL / expiry.
- Threshold requirement.
- Delegation policy (non-delegable by default).
- Issuer signature.

The draft proposes Ed25519 signatures and recipient-signed access requests. Exact canonical encoding and wire representation remain undecided.

**Proposed rule:** Sign a canonical structured representation, not an ambiguously normalized display string. The display string may accompany the grant for humans but is not the signed source of truth unless a canonical encoding is explicitly defined.

Signing keys and encryption keys remain separate. Do not use the ENDCAP owner encryption key as an AGP signing key.

### 5.4 Recipient-signed request

A resource request should bind at minimum:

- Grant identifier.
- Recipient identity/key.
- Resource type and identifier.
- Requested operation.
- Fresh nonce.
- Request timestamp or challenge reference.
- HAP message/task correlation identifier.

The recipient signs the canonical request. This proves possession of the recipient signing key for that request; it does not prove that the recipient is trustworthy or that the request is safe.

### 5.5 Authorization gate

A single AGP authorization gate should be called before every protected ENDCAP operation exposed through an integrated service.

Proposed validation order:

1. Parse and schema-validate the grant and request.
2. Resolve the issuer against the locally trusted owner-key policy.
3. Verify the issuer's grant signature.
4. Verify the recipient's request signature.
5. Confirm recipient binding.
6. Confirm resource type and identifier match.
7. Confirm the requested operation is permitted by the grant.
8. Confirm the grant is within its validity window under the configured clock policy.
9. Confirm the grant is not locally revoked.
10. Reject a replayed nonce.
11. Evaluate the required verification threshold.
12. Apply local owner policy and any additional execution constraints.

Any required check failure, missing state, malformed input, or internal authorization error must fail closed. Audit events must not contain secrets, private keys, plaintext content, or sensitive credential material.

The AGP gate belongs at the service/API boundary around ENDCAP operations. It should not be inserted into the archive cryptographic core in a way that couples storage encryption to network identity.

### 5.6 Access-level mapping — proposed, not frozen

| AGP level | Proposed ENDCAP-facing operations | Restrictions |
|---|---|---|
| PREVIEW_ONLY | Request a sanitized preview or permitted status metadata | Must not expose raw archive bytes or decryption keys |
| READ_ONLY | Verify archive; retrieve through an explicitly authorized delivery path | Recipient key distribution/decryption must be separately designed |
| REMOTE_EDIT | Submit a new version or update request through an owner-approved write workflow | Never means unrestricted in-place mutation; deletion remains owner-only unless separately specified |

The precise preview representation and remote-edit/versioning semantics require implementation review.

### 5.7 Critical limit: authorization is not decryption

AGP can gate operations performed by an honest ENDCAP service. It cannot prevent an actor who already controls the stored bytes and possesses the decryption key from bypassing that service.

Granting a remote recipient read access requires a separately designed key-wrapping or controlled-decryption mechanism. The current ENDCAP V1 design does not provide that remote-recipient key distribution mechanism.

Do not claim that issuing an AGP pointer alone enables secure remote decryption.

### 5.8 Owner authority and recovery

Owner recovery must be explicit, narrowly scoped, auditable, and tested.

The AGP draft mentions an owner-key path that bypasses grants for the owner's own node. This must not blur the distinction between:

- Owner encryption key.
- Owner signing key.
- Device authentication.
- Recovery credentials.

A local owner operation should be authenticated through the owner's designated local authority mechanism. The encryption key must not be repurposed as a signing credential.

## 6. Threshold semantics

The existing AGP/SRM notation thresh=n/m describes the number of triage validators required for a decision. It must not be confused with a cryptographic threshold signature or key-sharing scheme.

The ENDCAP V1 local implementation has no demonstrated multi-node triage consensus integration.

Proposed fail-closed behavior:

- A local-only validation deployment may accept only a threshold it can actually satisfy (initially 1/1).
- A grant requiring 2/3 must be rejected or held pending unless three eligible validators are registered and two independent valid results are received.
- Do not silently downgrade a requested threshold.
- Define validator identity, independence, timeout, duplicate-result, conflict, and collusion handling before enabling multi-node thresholds.
- A validator result is evidence for a policy decision, not proof that content is universally safe.

The SRM reputation ledger may inform risk scoring, but reputation is not a substitute for signature verification, authorization, or cryptographic integrity.

## 7. TTL, revocation, and offline behavior

The AGP draft identifies unresolved clock and revocation issues.

Before production use, define:

- Which clock is authoritative.
- Permitted clock skew.
- Behavior when the device is offline or its clock is unreliable.
- Whether expiry is evaluated at request time, operation start, or throughout a long-running operation.
- How revocation propagates.
- Maximum acceptable stale-revocation window.
- What happens when revocation status cannot be checked.

A locally cached revocation list cannot provide immediate global revocation while nodes are disconnected. Do not claim instantaneous network-wide revocation without a demonstrated delivery and enforcement mechanism.

For high-risk operations, inability to establish current authorization should deny the operation. Lower-risk offline behavior must be explicitly scoped by owner policy.

## 8. SRM and HAP message flow

The following is a proposed logical flow, not a claim that the entire pipeline is implemented:

1. An inbound HAP message arrives with a message ID, sender reference, recipient, task ID, expiry, and authenticated envelope.
2. The receiving node validates message structure and authentication before trusting sender-controlled fields.
3. SRM triage sanitizes or isolates untrusted content according to policy.
4. Detonation or specialist analysis occurs only inside a bounded, disposable execution environment.
5. Triage results are returned as signed, attributable findings with provenance and limitations.
6. If the user or service requests a protected resource operation, the recipient submits an AGP-bound signed request.
7. The AGP gate authorizes or denies the specific operation.
8. ENDCAP verifies or retrieves the object using its own cryptographic and manifest checks.
9. The service returns a structured result and HAP task-state update.
10. The owner-facing component decides whether any result is persisted or further shared.

A HAP ACCEPTED acknowledgment means the task was accepted, not that the resource was accessed or the task completed. Completion requires an independently validated result.

## 9. SRM claims requiring careful status labels

The original SRM document contains strong design aspirations. Until supported by implementation and tests, the following must be labeled proposed or unverified rather than guaranteed:

- Every incoming message passes through mandatory sanitizer/triage nodes.
- Detonation containers reliably prevent all outbound communication.
- Consensus establishes that a message is clean.
- Ephemeral routing identities implement perfect forward secrecy.
- Reputation propagates instantly across all nodes.
- The network becomes self-immunizing.
- A compromised node can always self-terminate without affecting the host.

These ideas may remain in the architecture. Their guarantees require precise threat models, enforcement mechanisms, and adversarial tests.

In particular, a triage result should be expressed as bounded evidence (what was inspected, by which version, under which policy, and with what limitations), not as an absolute assertion that content is harmless.

## 10. Proposed integration interfaces

These are logical interfaces for implementation planning. Names and exact signatures are not yet frozen.

### HAP boundary

- validate_message(envelope) -> validated_message | reject
- transition_task(task_id, expected_state, new_state) -> result
- record_result(task_id, result_ref, provenance) -> result

### SRM boundary

- triage(content_ref, policy_id) -> signed_triage_report
- sanitize(content_ref, policy_id) -> sanitized_representation
- isolate(task_ref, containment_policy) -> isolation_result

### AGP boundary

- issue_grant(owner_context, recipient, resource, operations, constraints) -> signed_grant
- authorize(request, local_policy) -> allow | deny
- revoke(grant_id, owner_authorization) -> revocation_record

### ENDCAP boundary

- archive(source, owner_key, limits) -> object_id, archive_status
- verify(object_id, owner_key, limits) -> verification_result
- retrieve(object_id, owner_key, destination, limits) -> retrieval_result

The AGP service must wrap protected ENDCAP calls. The ENDCAP core remains responsible for archive cryptography and storage integrity.

## 11. Minimum integration test plan

No integration capability is marked implemented until reproducible tests demonstrate it.

### HAP / message security

- Malformed envelope rejected.
- Invalid sender signature rejected.
- Wrong recipient rejected.
- Expired message rejected.
- Replayed message ID/nonce rejected for protected actions.
- Task acknowledgment cannot falsely mark completion.

### SRM

- Active HTML/script/remote loads do not execute in the user interface.
- Sanitizer output is distinguishable from original content.
- Detonation worker cannot reach unauthorized network destinations.
- Triage reports include tool/policy versions and bounded findings.
- Conflicting validator results do not silently become CLEAN.

### AGP

- Forged grant signature rejected.
- Untrusted issuer rejected.
- Wrong recipient rejected.
- Wrong resource type or ID rejected.
- Operation beyond access level rejected.
- Expired grant rejected.
- Revoked grant rejected where revocation state is available.
- Replayed nonce rejected.
- Invalid threshold rejected; no silent downgrade.
- Request signed by a non-recipient rejected.
- Clock-skew boundary behavior tested.
- Owner recovery path is separately authenticated, scoped, logged, and tested.

### ENDCAP

- Existing archive, verify, and retrieve tests remain passing.
- Tampered manifest/chunk rejected.
- Reordered or swapped chunk rejected.
- Missing chunk and incomplete archive reported distinctly.
- Retrieval failure leaves destination untouched.
- Existing destination is not overwritten without explicit consent.
- Configured implementation limits are enforced consistently.
- AGP denial prevents the integrated service from invoking protected operations.
- Direct access to the ENDCAP core is treated as a trusted local-code boundary, not as something AGP can police after a key has escaped.

### Cross-layer

- Valid HAP message with invalid AGP grant is denied.
- Valid AGP grant with corrupt ENDCAP archive fails integrity verification.
- Clean triage result does not bypass AGP.
- AGP authorization does not bypass ENDCAP authentication.
- Macro-Queen/coordinator outage does not revoke local owner authority.
- Disconnected-node revocation limitations are observable and documented.

## 12. Open decisions before freezing AGP v1 integration

1. Final resource identifier representation and backward-compatible token display.
2. Canonical structured-grant encoding.
3. Exact Ed25519 key lifecycle, enrollment, rotation, and revocation.
4. Recipient public-key exchange and fingerprint confirmation.
5. Access-level to operation mapping.
6. Remote read key wrapping / controlled-decryption design.
7. Threshold validator identity and independence model.
8. Clock source and offline TTL policy.
9. Revocation propagation and stale-grant policy.
10. Delegation policy (non-delegable proposed default).
11. Owner recovery authentication and separation from encryption keys.
12. Whether SRM preview is rendered by a trusted local component or an isolated render proxy.

These decisions should be recorded explicitly rather than inferred from example strings.

## 13. Implementation sequence

1. Keep ENDCAP archive core unchanged; preserve its existing tests.
2. Specify and test the standalone AGP grant/request schema.
3. Implement a local AGP authorization gate with fail-closed behavior.
4. Wrap ENDCAP service operations with the gate.
5. Add HAP task/message correlation and signed result envelopes.
6. Add SRM sanitization and bounded triage interfaces.
7. Test one local node with 1/1 validation.
8. Add multi-node threshold behavior only after validator identity and failure semantics are specified.
9. Add remote-recipient key distribution only as a separately reviewed feature.

## 14. Governing rule

> HAP carries the request. SRM evaluates untrusted content. AGP grants scoped authority. ENDCAP protects stored data. The owner remains sovereign.

No layer inherits the guarantees or authority of another layer. A valid message is not permission. A clean triage report is not permission. A permission pointer is not a decryption key. Encrypted storage is not a network authorization system. Coordination is not ownership.

**Document status:** Proposed integration contract v0.1.  
**Implementation status:** This document does not claim that HAP–SRM–AGP–ENDCAP integration exists or has passed tests.  
**Change policy:** Existing specifications and ENDCAP source remain intact pending separately reviewed changes.
