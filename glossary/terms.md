# LEBOSS Glossary of Terms

**Status:** v0.1.0-rc
**Updated Through:** proposal/0.0.29

---

> This glossary defines the key terms used in the LEBOSS standard. When a term used in this glossary appears in another LEBOSS document, it carries the meaning defined here unless explicitly stated otherwise.

---

## Access Grant

A discrete, explicitly issued authorization from a governing entity (or their designated delegate) that permits a specific party to perform specific operations on specific data within a LEBOSS-compliant system.

An Access Grant is a governance object with defined required fields: a unique identifier, the issuing entity, the subject, a defined scope, permitted operations, purpose, issuance timestamp, expiry conditions, and an explicit revocability flag.

Access Grants are revocable at any time by the governing entity. Validation and lifecycle rules are defined in [`standards/leboss-access-grant-protocol.md`](../standards/leboss-access-grant-protocol.md).

See also: *Governance Object*, *Least Privilege*, *Governing Entity*

Full object definition: [`standards/objects/access-grant.md`](../standards/objects/access-grant.md)

---

## Actor

A party that performs a governed action within a LEBOSS-compliant system. An actor is identified by a stable, unique identifier recorded in the `actor_id` field of every Audit Record. Actors include human users, service accounts, automation processes, and external integrations. Every governed operation must be attributable to an actor.

See also: *Audit Record*, *Governing Entity*

---

## Actor Identity

The stable, portable identity of an actor within a LEBOSS-governed environment. Actor identity requirements mandate that actor identifiers be unique within a governed environment, stable across sessions and operations, and that no actor may assume another actor's identifier. An actor's identity must be consistently represented in all Audit Records produced by that actor's governed actions. Identity portability requires that actor identifiers remain valid and traceable across environment migrations.

Normative rules: LEBOSS-ACTOR-1 through ACTOR-6.

See also: *Actor*, *Audit Record*, *Identity Portability*

---

## Artificial Satellite

See: *Satellite (Element 5)*

---

## Audit Correlation

The practice of linking Audit Records to the governance objects and events that produced them — specifically, referencing the `grant_id` of the Access Grant and the `integration_id` of the Integration Descriptor involved in a governed action.

Correlation enables reconstruction of the full governance history for any event: who acted, under what authorization, through what channel, and in what causal sequence. In cascade events (such as a grant revocation triggering an integration suspension), correlation ensures both Audit Records carry shared identifiers, making the causal chain explicit.

See also: *Audit Record*, *Audit Event*, *Access Grant*, *Integration Descriptor*

Full protocol: [`standards/leboss-audit-protocol.md`](../standards/leboss-audit-protocol.md)

---

## Audit Event

A governed action that a LEBOSS-compliant system must capture as an Audit Record at the moment it occurs. Audit events include all data operations (read, write, transform, export), all Access Grant lifecycle transitions (issuance, revocation, expiration), and all Integration Descriptor lifecycle transitions (registration, authorization, activation, suspension, deactivation).

An audit event that occurs but is not captured as a record is a compliance violation. The completeness of audit event capture — not merely the existence of an audit record mechanism — is a normative requirement.

See also: *Audit Record*, *Audit Correlation*, *Audit Trail*

Full protocol: [`standards/leboss-audit-protocol.md`](../standards/leboss-audit-protocol.md)

---

## Audit Record

A structured governance object recording a single governed event within a LEBOSS-compliant system. Required fields include a unique event identifier, timestamp, actor identifier, action type, resource identifier, and outcome.

Audit Records are immutable after creation and must remain accessible to the governing entity. Retention and integrity rules are defined in [`standards/leboss-audit-protocol.md`](../standards/leboss-audit-protocol.md).

See also: *Governance Object*, *Audit Trail*

Full object definition: [`standards/objects/audit-record.md`](../standards/objects/audit-record.md)

---

## Audit Retention

The requirement that Audit Records be preserved for a minimum defined period following the event they document. Retention is a storage-layer requirement — Audit Records must remain available to the governing entity for the retention period regardless of service status or system migration.

See also: *Audit Record*, *Audit Event*

Full retention rules: [`standards/leboss-audit-protocol.md`](../standards/leboss-audit-protocol.md)

---

## Audit Resolution

The informational floor that audit records must meet to serve their governance function. An audit record satisfies audit resolution requirements when it contains sufficient detail to determine: what specific resources were accessed or affected, what operation was performed, the outcome of that operation, and whether the access described was within the scope of the applicable Access Grant.

Audit records that document event occurrence without resource-level and operation-level detail satisfy recording requirements but fail audit resolution requirements. An audit corpus that requires access to system state, internal nomenclature, or service provider cooperation to interpret does not satisfy this standard.

Normative rules: LEBOSS-AUD-1 through AUD-6.

See also: *Audit Record*, *Audit Trail*, *Conformance Evidence*, *System of Record*

---

## Audit Trail

The complete set of Audit Records for a governed environment. A complete, tamper-evident record of all operations performed on data within a LEBOSS-compliant system, including who performed the operation, what operation was performed, what data was affected, and when the operation occurred.

The Audit Trail is the mechanism by which data ownership is made verifiable rather than merely asserted.

---

## Audit as System of Record

The LEBOSS principle that the set of Audit Records for a governed environment constitutes the authoritative record of all governed actions performed within that environment. The Audit Record history is not supplementary evidence — it is the canonical source of truth about what actions occurred on governed resources.

A conformant system must not represent the state of a governed resource in a manner that is irreconcilable with the Audit Record history for that resource. The LEBOSS standard does not prescribe how this consistency guarantee is implemented; it requires only that the guarantee holds.

Normative rules: LEBOSS-REC-1 through REC-4.

See also: *Audit Record*, *Audit Trail*, *Irreconcilable State*, *Governed Action*

---

## Brand Entity

An implementation-neutral term for a Galaxy (Element 1): an individual brand, business line, or operating company within a governed environment. The term "brand entity" is used in protocol documents and field definitions where the spatial metaphor name (Galaxy) is not appropriate.

A brand entity's identifier is used to qualify resource namespaces and to scope the authorization level of Integration Descriptors.

See also: *Galaxy (Element 1)*, *Governing Entity*, *Resource Namespace*

---

## Clarity (Principle 1)

The first of LEBOSS's five Foundation Principles. Clarity requires that every part of a business system — including people, brands, workflows, data, and integrations — has a clearly defined role and place within the LEBOSS hierarchy, with no ambiguity about identity, ownership, accountability, or access scope.

---

## Compliance

LEBOSS defines two conformance tiers:

**LEBOSS-aligned** — The structural conformance claim. A system that preserves the LEBOSS ownership hierarchy, data boundaries, dependency rules, and access control relationships defined in the Reference Model, regardless of the internal naming used.

**LEBOSS-compliant** — The normative conformance claim. A system that satisfies all MUST-level requirements in [`standards/conformance.md`](../standards/conformance.md). All LEBOSS-compliant systems are also LEBOSS-aligned.

The term "LEBOSS-conformant" is not a defined LEBOSS conformance term.

See also: *Reference Model*

---

## Conformance Claim

A declaration that a system satisfies the requirements of a LEBOSS conformance tier (LEBOSS-aligned or LEBOSS-compliant). A conformance claim is valid only when it is supportable through observable system behavior and audit records. A conformance claim made in the presence of any non-conformance condition defined in [`standards/conformance.md`](../standards/conformance.md) §4 is invalid.

Normative rules: LEBOSS-VER-1, LEBOSS-VER-2, LEBOSS-VER-3.

See also: *Compliance*, *Conformance Evidence*, *Governing Entity*

---

## Conformance Evidence

The observable artifacts — audit records, access grant records, and behavioral demonstrations of enforcement — that support a conformance claim. Conformance evidence must be independently examinable; documentation, policy declarations, and stated intent do not constitute conformance evidence.

Normative rules: LEBOSS-VER-2, LEBOSS-VER-4, LEBOSS-VER-6.

See also: *Conformance Claim*, *Audit Record*, *Compliance*

---

## Continuity

See: *Legacy and Continuity (Principle 4)*

---

## Committee Vote

The third state in the LEBOSS governance lifecycle. A Committee Vote is a Draft that the committee has formally accepted and opened for member ratification. A ratification period of no less than 14 days is held, during which active members vote. A successful vote advances the standard to Published. An unsuccessful vote returns the document to Draft.

In the LEBOSS version numbering scheme, the `Y` (middle) position increments when a Draft advances to Committee Vote status.

See: [governance/governance.md](../governance/governance.md)

---

## Contributor

Any individual or organization that participates in the LEBOSS community by submitting pull requests, filing issues, engaging in proposal discussions, or adopting and implementing the standard.

Contributors do not hold voting authority on the committee but their participation shapes the standard.

---

## LEBOSS Elements

The six hierarchical architectural elements defined by the LEBOSS standard: Universe (0), Galaxy (1), Star (2), Planet (3), Moon (4), and Satellite (5). Together, the LEBOSS Elements form a complete vocabulary for describing the structure of a local business's digital ecosystem.

---

## Authority Chain

The traceable sequence of grants from a delegated action back to the root governing entity grant. Every access action authorized through a delegated grant must be resolvable to an authority chain that terminates at a valid grant issued by the governing entity. An authority chain that cannot be fully traced, that contains a revoked link, or that terminates at an unknown or invalid authority does not satisfy LEBOSS delegation requirements.

Normative rules: LEBOSS-DEL-2, LEBOSS-DEL-3, LEBOSS-DEL-4.

See also: *Delegated Grant*, *Access Grant*, *Governing Entity*

---

## Delegated Grant

An Access Grant issued by a delegate acting on behalf of the governing entity, rather than directly by the governing entity. A delegated grant must reference the originating grant that authorized the delegation, must not exceed the scope, operations, or duration of the delegating grant, and must be invalidated when the originating grant is revoked.

Delegation authority must be explicitly included in the delegate's own Access Grant. Delegation does not create implicit or inherited access — every step in a delegation chain is bounded by explicit grant scope.

Normative rules: LEBOSS-DEL-1, LEBOSS-DEL-2, LEBOSS-DEL-5, LEBOSS-DEL-6.

See also: *Authority Chain*, *Access Grant*, *Governing Entity*

---

## Delegation Chain

The sequence of delegated grants tracing from the acting party back to the root governing entity grant. A delegation chain must be independently verifiable for its entire active lifetime: the audit evidence supporting each step must persist for at least as long as the delegation remains active. A delegation chain that has become unverifiable — whether through loss of supporting audit evidence or any other cause — must be treated as having no valid authority.

A delegation chain is only as verifiable as its least-verified link. Loss of verifiability in any link propagates as a validity failure to all grants in the chain. A conformant system must not substitute its own assertions, internal state, or configuration as evidence of delegation authority when independent audit evidence is unavailable.

Normative rules: LEBOSS-DCL-1 through DCL-6.

See also: *Authority Chain*, *Delegated Grant*, *Access Grant*, *Audit Record*

---

## Data Fiduciary

A party who holds and manages data on behalf of another party, under an obligation to act in the interests of the data's rightful owner. In the LEBOSS model, service providers who access primary operational data are expected to act as data fiduciaries.

*Note: This is an informative, conceptual term expressing the philosophical obligation underlying LEBOSS's service provider requirements. It is not used normatively in current standards documents. See [charter/mission.md](../charter/mission.md) for the philosophical foundation.*

See also: *Service Provider*, *Steward*

---

## Data Portability

The practical ability of a governing entity to obtain their complete operational data environment — including primary operational data, configuration state, integration records, and audit records — in a machine-readable, independently usable form, through a mechanism within their direct control.

Data portability is a normative requirement of LEBOSS-compliant systems. Conformance requirements and export completeness rules are defined in [`standards/leboss-data-portability-protocol.md`](../standards/leboss-data-portability-protocol.md).

See also: *Operational Data Export*, *Environment Migration*, *Primary Operational Data*

Full protocol: [`standards/leboss-data-portability-protocol.md`](../standards/leboss-data-portability-protocol.md)

---

## Data Residency

The physical location — including the legal jurisdiction — where data is stored and processed. LEBOSS requires that governing entities be informed of data residency and retain the right to enforce residency requirements where legally or operationally necessary.

---

## Data Sovereignty

The practical control a governing entity exercises over their operational data, determined not only by legal right but by architectural reality — specifically, by the topology of the systems that store, process, and grant access to that data.

LEBOSS treats data sovereignty as the core problem the standard is designed to solve.

---

## Draft

The second state in the LEBOSS governance lifecycle. A Draft is a Proposal that has been accepted for formal committee review. The committee assigns a Draft to a milestone and opens a discussion period of no less than 14 days. A Draft may advance to Committee Vote or be returned to Proposal status.

In the LEBOSS version numbering scheme, the `Z` (rightmost) position represents the draft iteration count.

See: [governance/governance.md](../governance/governance.md)

---

## Derived Data

Data generated by processing or analyzing primary operational data. Examples include aggregated analytics, behavioral models, and performance metrics derived from business operations.

Under LEBOSS, service providers may collect limited derived data (such as operational telemetry) under disclosed and consented conditions, but may not use derived data to benefit third parties or to build products sold to others without explicit authorization from the governing entity.

---

## Environment Migration

The process of moving a governing entity's complete operational data environment from one LEBOSS-compliant system to another. A successful migration results in the receiving system being capable of operating the governed environment with equivalent functionality, using data exported from the originating system.

Environment migration is a SHOULD-level capability under the Data Portability Protocol. The protocol does not define import mechanisms or receiving-system compatibility requirements — those are deferred to a future proposal. What the current standard requires is that exports be produced in a form that makes migration technically feasible: machine-readable, documented formats accompanied by a complete manifest.

See also: *Operational Data Export*, *Data Portability*

---

## Extensibility (Principle 5)

The fifth of LEBOSS's five Foundation Principles. Extensibility requires that LEBOSS-compliant systems allow new capabilities, workflows, and integrations to be added without disrupting existing operations. No capability should be entangled with others in a way that makes its removal or replacement destructive.

---

## Galaxy (Element 1)

The second element of the LEBOSS Reference Model. A Galaxy represents an individual brand, business line, or operating company owned by a Universe. A single Universe may contain multiple Galaxies, each with its own branding, teams, operational settings, and data boundary.

Example: Smith Plumbing is a Galaxy within the Smith & Sons LLC Universe.

---

## Governance Object

A structured data primitive defined by the LEBOSS standard that gives operational form to a normative rule. Governance objects define required fields and normative properties without prescribing implementation format or storage mechanism.

The three governance objects are: Access Grant, Integration Descriptor, and Audit Record.

See also: *Access Grant*, *Integration Descriptor*, *Audit Record*

---

## Governed Action

An operation performed within a LEBOSS-compliant system that is subject to normative
requirements. Governed action categories include: data access, grant issuance, grant
validation, grant revocation, audit record creation, and data export.

Governed actions must be subject to rule enforcement at the time they occur. A governed
action that proceeds without enforcement of applicable normative requirements is a
conformance violation.

See also: *Audit Event*, *Operational Enforcement*, *Access Grant*

---

## Governing Committee

See: *Committee* (defined in [governance/committee.md](../governance/committee.md))

---

## Governing Entity

The root owner of a LEBOSS-compliant system: the person, family, or registered legal entity that owns the business enterprise and holds ultimate authority over all data access decisions. In the LEBOSS Reference Model, the Governing Entity corresponds to the Universe (Element 0).

The term "Governing Entity" is used in implementation-neutral contexts where the spatial metaphor name (Universe) is not appropriate.

See also: *Universe (Element 0)*

---

## Governing Entity Authenticity

The requirement that a party claiming to act as a governing entity in a LEBOSS-compliant system be verifiably identifiable as the actual governing entity. A conformant system must not accept or act on governing entity assertions that are unverifiable, externally asserted without internal verification, or that conflict with the established governing entity identity for the governed environment.

Governed actions taken on the basis of an unauthenticated governing entity claim are not authorized. A governing entity credential or assertion that cannot be independently verified does not satisfy this standard.

Normative rules: LEBOSS-GEA-1 through GEA-6.

See also: *Governing Entity*, *Actor Identity*, *Conformance Evidence*

---

## Integration Descriptor

A governance object that records the authorization of an external integration to receive data from a LEBOSS-compliant system. An Integration Descriptor must exist before any external integration may receive primary operational data.

Required fields include a unique integration identifier, the provider name, the authorizing entity, the authorization timestamp, the authorization level (governing entity or brand entity), granted permissions, and data flow descriptions.

See also: *Governance Object*, *Satellite (Element 5)*

Full object definition: [`standards/objects/integration-descriptor.md`](../standards/objects/integration-descriptor.md)

---

## Integration Deactivation

The permanent, irreversible termination of an external integration's authorization within a LEBOSS-compliant system. A deactivated integration must not receive or transmit primary operational data. Deactivation takes effect immediately and cannot be reversed — if the governing entity later wishes to reconnect the same external platform, a new Integration Descriptor with a new integration identifier must be created.

Upon deactivation, the linked Access Grant must be revoked if not already revoked. The Integration Descriptor itself must be retained for audit purposes.

Contrast with: *Integration Suspension*

See also: *Integration Descriptor*, *Integration Lifecycle*

---

## Integration Lifecycle

The defined set of states an external integration passes through during its operational lifetime within a LEBOSS-compliant system: `registered`, `authorized`, `active`, `suspended`, and `deactivated`. State transitions are governed by the Integration Descriptor Protocol.

Registration records the integration but does not confer authorization. Authorization requires a valid, linked Access Grant. An active integration must pass a five-step operational validation before each data operation. Suspension is immediate and reversible; deactivation is immediate and permanent.

See also: *Integration Descriptor*, *Integration Suspension*, *Integration Deactivation*, *Grant Lifecycle*

Full protocol: [`standards/leboss-integration-protocol.md`](../standards/leboss-integration-protocol.md)

---

## Integration Suspension

The immediate, reversible halting of an external integration's data access by the governing entity. A suspended integration must not receive or transmit primary operational data. Suspension takes effect at the moment it is issued and may not be deferred.

Suspension is reversible — the governing entity may reactivate a suspended integration after confirming that the linked Access Grant remains valid. If the linked Access Grant is revoked while the integration is suspended, a new grant must be issued before reactivation.

Contrast with: *Integration Deactivation*

See also: *Integration Lifecycle*, *Integration Descriptor*

---

## Irreconcilable State

A condition in which the represented state of a governed resource within a LEBOSS-compliant system cannot be reconciled with the Audit Record history for that resource. Irreconcilable state is a non-conformance condition under the LEBOSS standard (LEBOSS-REC-2).

A state and its Audit Record history are irreconcilable when the history does not account for how the state came to exist — that is, when no sequence of governed actions in the Audit Record can explain the current state of the resource.

The LEBOSS standard does not prescribe how systems detect or prevent irreconcilable state. It requires only that the condition not exist.

See also: *Audit as System of Record*, *Audit Record*, *Governed Action*

---

## Grant Lifecycle

The defined set of states an Access Grant passes through during its operational lifetime: `requested`, `issued`, `active`, `revoked`, and `expired`. State transitions are governed by the Access Grant Protocol.

A grant confers no authorization until it is `active`. A `revoked` grant permanently loses its authorization and cannot be reactivated. An `expired` grant has automatically transitioned out of active status upon satisfaction of its `expires_at` condition.

See also: *Access Grant*, *Grant Revocation*, *Grant Validation*

---

## Grant Revocation

The immediate, permanent invalidation of an Access Grant by the governing entity. Revocation is effective at the moment it occurs — no governed action may be authorized under a revoked grant for any reason. A revoked grant cannot be reactivated — new access requires a new grant.

A conformant system must evaluate grant state using authoritative, current grant state at the time of access evaluation. Enforcement based on cached, stale, or previously recorded authorization state when the current authoritative state of the grant is revoked does not satisfy this standard.

Revocation is a core enforcement mechanism for the governing entity's right to control data access. It must be technically supported in any LEBOSS-compliant system, not merely contractually promised.

Normative rules: LEBOSS-ACC-3, LEBOSS-REV-1 through REV-6.

See also: *Access Grant*, *Grant Lifecycle*

---

## Grant Validation

The required sequence of checks a LEBOSS-compliant system must perform before authorizing any data access under an Access Grant. The seven steps are: grant existence, issuer authority, subject match, expiration check, revocation check, scope check, and operation check.

A failure at any step must result in access denial. Access denial must generate an Audit Record.

See also: *Access Grant*, *Grant Lifecycle*

---

## Infrastructure Topology

The physical and logical arrangement of systems — including where data is stored, where it is processed, who can access it, and under what conditions — that determines the practical distribution of data ownership power.

LEBOSS treats infrastructure topology as a first-class concern of data governance.

---

## Implementation

A system — software, platform, service, or product — built to satisfy the normative requirements of the LEBOSS standard. An implementation expresses LEBOSS governance rules through specific technology choices; those choices are explicitly outside the scope of the standard.

Implementations MAY reference LEBOSS rules and use the LEBOSS Reference Model as a design vocabulary. Implementations MUST NOT redefine, override, or selectively apply normative LEBOSS requirements while claiming LEBOSS alignment or compliance. The standard does not designate any specific implementation as preferred or required.

See also: *Conformance*, *Reference Model*, *LEBOSS-aligned*, *LEBOSS-compliant*, *Specification Boundary*

---

## Least Privilege

The information security principle that a party should have access only to the data and capabilities they need to perform their authorized function — no more. In LEBOSS, least privilege applies not only to internal system design but to all vendor and service provider relationships.

---

## Legacy and Continuity (Principle 4)

The fourth of LEBOSS's five Foundation Principles. This principle requires that LEBOSS-compliant systems be designed for long-term resilience, transparent ownership transitions, and deliberate succession planning — acknowledging that local businesses often outlast any particular software platform, service agreement, or individual owner.

---

## Maintainer

A member of the LEBOSS governing body who holds administrative authority over the repository and final responsibility for the integrity of the standard. See [governance/committee.md](../governance/committee.md) for full role definition.

---

## Modularity (Principle 2)

The second of LEBOSS's five Foundation Principles. Modularity requires that business operations and capabilities be organized as interchangeable components that can be adopted, replaced, or removed independently without requiring reconstruction of the broader system.

---

## Moon (Element 4)

The fifth element of the LEBOSS Reference Model. A Moon is a natural satellite: a company-owned, company-operated internal capability that operates within the data boundary of a brand entity (Galaxy). Moons provide specialized functional modules — such as sales management, service delivery, or accounting — that are owned and controlled by the business.

Implementations are not required to use the name "Moon" or to name specific modules in any particular way. The defining characteristic is company ownership and operational control, which distinguishes Moons from Satellites.

Contrast with: *Satellite (Element 5)*

---

## Natural Satellite

See: *Moon (Element 4)*

---

## Operational Enforcement

The property of a LEBOSS-compliant system by which normative requirements are enforced
at the time governed actions occur — not documented, stated as intent, or expressed
as policy alone.

Operational enforcement is a conformance requirement. A system that permits governed
actions to proceed without enforcement of applicable normative requirements is
non-conformant, regardless of its documented policies or stated architectural intent.

The LEBOSS standard defines the obligation to enforce. It does not prescribe the
architecture, mechanism, or technology by which enforcement is achieved.

See also: *Governed Action*, *Conformance*, *LEBOSS-compliant*

---

## Operational Data Export

A governed operation in which a LEBOSS-compliant system produces a complete, manifest-accompanied package of the governing entity's operational data environment. The export package MUST include primary operational data, configuration state, integration records, audit records, and associated governance objects.

An Operational Data Export is initiated exclusively by the governing entity or a party holding an explicit Access Grant with `export` permission. All export events — request, authority verification, generation start, generation completion, and delivery — must produce Audit Records under the Audit Record Collection Protocol.

See also: *Data Portability*, *Environment Migration*, *Audit Record*, *Access Grant*

Full protocol: [`standards/leboss-data-portability-protocol.md`](../standards/leboss-data-portability-protocol.md)

---

## Complete Export

A data export that satisfies the LEBOSS completeness requirement: it includes all primary operational data, all governance objects (Access Grants and Integration Descriptors), and all Audit Records within the system's retention window, with no governed resource category omitted without explicit governing entity authorization.

Completeness is a normative requirement, not a best-effort goal. An export that omits any governed resource category without authorization is a non-conformance condition regardless of the reason for the omission.

Normative rules: LEBOSS-PORT-1, LEBOSS-PORT-2.

See also: *Operational Data Export*, *Export Manifest*, *Reconstructable Export*

---

## Export Manifest

A structured artifact included with every data export in a LEBOSS-compliant system that identifies the scope of the export: the resource categories included, the time range covered, and the record counts for each category. The manifest enables the governing entity to verify export completeness independently, without requiring access to the source system or cooperation from the service provider.

Normative rule: LEBOSS-PORT-6.

See also: *Complete Export*, *Operational Data Export*, *Data Portability*

---

## Reconstructable Export

A data export that is sufficient to rebuild the governed environment's operational state in an independent system without reliance on the exporting system, its service providers, or proprietary infrastructure. Reconstructability requires that the export include all resources, their relationships, and all governance and audit history needed to establish the state of the environment at the time of export.

An export that requires vendor assistance, proprietary tools, or access to the source system in order to be used is not reconstructable and does not satisfy LEBOSS portability requirements.

Normative rules: LEBOSS-PORT-3, LEBOSS-PORT-4, LEBOSS-PORT-5.

See also: *Complete Export*, *Export Manifest*, *Data Portability*, *Environment Migration*

---

## Planet (Element 3)

The fourth element of the LEBOSS Reference Model. A Planet is the backend service that powers a Star. It provides the business logic, data persistence, and operational functionality that makes a customer experience meaningful. A Planet must serve at least one Star; without a Star, it has no purpose in the hierarchy.

Example: A booking API that powers a plumbing company's customer scheduling portal.

---

## Primary Operational Data

The body of data that is materially required for the operation, continuity, accountability, or reconstruction of a governed business environment. Primary operational data is owned by the governing entity and subject to the full data ownership doctrine of the LEBOSS standard.

The boundary of primary operational data is functional, not categorical. Data labeled as auxiliary, metadata, configuration, or supplementary is still primary operational data if it is materially required for continuity, accountability, or reconstruction of the governed environment. A conformant system MUST NOT narrow the scope of primary operational data in a way that excludes materially required operational content from ownership, audit, or portability obligations.

Illustrative examples include customer records, transaction history, appointment records, communications between the business and its customers, workflow state and operational configuration when materially required for reconstruction, inventory records, and employee records. These examples do not define the boundary — the governing criterion is functional role.

Normative rules: LEBOSS-OWN-1, LEBOSS-OWN-9, LEBOSS-OWN-10.

Contrast with: *Derived Data*

---

## Proposal

The first of four standard states in the LEBOSS governance model. A Proposal is a pull request against the LEBOSS repository that introduces or modifies content in the standards documents. Any contributor may open a Proposal.

See: [governance/governance.md](../governance/governance.md)

---

## Published

The fourth and final standard state in the LEBOSS governance model. A Published standard is an approved version of the LEBOSS specification, assigned a version number, and treated as immutable. Changes to a Published standard require a new version proceeding through the full governance workflow.

---

## Reference Model

The LEBOSS Reference Model is the six-element conceptual architecture defined in Section 5 of the LEBOSS standard, using the spatial naming convention: Universe (0), Galaxy (1), Star (2), Planet (3), Moon (4), Satellite (5).

The Reference Model is an illustrative framework, not a required naming convention. Implementations MAY use any internal terminology while still claiming LEBOSS alignment, provided they preserve the underlying ownership hierarchy, data boundaries, dependency rules, and access control relationships defined in the standard.

See also: *LEBOSS Elements*

---

## Resource

An identifiable operational asset within a LEBOSS-governed environment that is owned by a governing entity, can be the target of a governed operation, can be referenced by an Access Grant or Audit Record, and exists within a defined namespace.

Resources are not system constructs — they represent real operational assets the business generates and relies upon. A dataset of customer records, a workflow definition, a configuration artifact, and a service endpoint are all resources in the LEBOSS sense if they are operational assets within the governed environment and may be the target of a governed operation.

See also: *Resource Identifier*, *Resource Type*, *Resource Namespace*, *Primary Operational Data*

Full model: [`standards/leboss-resource-model.md`](../standards/leboss-resource-model.md)

---

## Resource Identifier

The stable, unique label by which a resource is referenced within governance objects, audit records, and export manifests. A resource identifier must be unique within its namespace, stable for the lifetime of the resource, consistent across export and import operations, and human-interpretable in context.

Resource identifiers appear in Access Grant `scope` fields, Audit Record `resource_identifier` fields, Integration Descriptor `data_flows` entries, and Data Portability export manifests. An identifier that cannot be correlated to a resource without access to proprietary internal state is non-compliant.

See also: *Resource*, *Resource Namespace*

Full model: [`standards/leboss-resource-model.md`](../standards/leboss-resource-model.md)

---

## Cross-System Resource Mapping

The requirement that a receiving system be able to map each resource in a LEBOSS export to an internal equivalent, without access to the source system or its service providers. Cross-system mapping depends on each resource carrying sufficient identity information — including namespace context — within the export package.

A system that imports a LEBOSS export MUST be able to establish the identity and relationships of every resource from the export alone. Mapping that requires querying the source system, accessing proprietary tooling, or relying on undocumented processes does not satisfy this requirement.

Normative rules: LEBOSS-MAP-3, LEBOSS-MAP-4, LEBOSS-MAP-5, LEBOSS-MAP-6.

See also: *Identity Portability*, *Resource Identifier*, *Resource Namespace*, *Reconstructable Export*

---

## Identity Portability

The requirement that a governed resource's identity — the stable label by which it is referenced in governance objects — persists through export and import without alteration. A resource exported from one LEBOSS-compliant system and imported into another carries its original identity, keeping all Access Grants, Audit Records, and Integration Descriptors that reference that resource valid across environments.

Identity portability requires that the export include namespace definitions sufficient for the receiving system to resolve every identifier independently, and that the identity used in the export match the identity used in governance objects within the source environment.

Normative rules: LEBOSS-MAP-1, LEBOSS-MAP-2.

See also: *Cross-System Resource Mapping*, *Resource Identifier*, *Resource Namespace*

---

## Resource Namespace

The bounded scope within which resource identifiers are unique and meaningful. A namespace must include at minimum the governing entity identifier and, where applicable, the brand entity identifier. Every resource identifier must be qualified by a namespace — a bare identifier without namespace context cannot be resolved unambiguously across environments.

Namespace qualification must be consistent across all governance objects within a governed environment: an Access Grant scope, an Audit Record resource identifier, and an export manifest entry referring to the same resource must use the same namespace-qualified identifier.

See also: *Resource*, *Resource Identifier*

Full model: [`standards/leboss-resource-model.md`](../standards/leboss-resource-model.md)

---

## Resource Type

A classification of an operational asset by its functional role within a LEBOSS-governed environment. Every resource must be assigned a type. The five required type categories are: `data_collection` (structured sets of primary operational records), `configuration` (settings and structural definitions), `governance_object` (formal LEBOSS governance artifacts), `service_endpoint` (addressable interfaces for data flows), and `workflow` (defined sequences of operations or business logic).

Type classification determines which governance rules apply to a resource, how it maps to data categories in Access Grant scopes and Integration Descriptor flow definitions, and how it appears in export manifest categories.

See also: *Resource*, *Primary Operational Data*

Full model: [`standards/leboss-resource-model.md`](../standards/leboss-resource-model.md)

---

## Satellite (Element 5)

The sixth element of the LEBOSS Reference Model. A Satellite is an artificial satellite: a connection to a third-party platform or external service operated outside the business's direct control. Satellites represent the boundary of greatest data sovereignty risk, as they are points at which primary operational data may flow to external systems.

Every Satellite must be explicitly authorized at the Galaxy or Universe level before receiving any data, and all data flows through Satellites must be logged and auditable.

In implementation-neutral contexts, a Satellite may be referred to as an **external integration**. This term is used in protocol documents where the spatial metaphor is not appropriate.

Example: A Google Business Profile integration; a QuickBooks sync; a Facebook Ads connection.

Contrast with: *Moon (Element 4)*

---

## Security (Principle 3)

The third of LEBOSS's five Foundation Principles. Security requires that data be separated by business entity, that access follow the principle of least privilege, and that all data operations be auditable. In LEBOSS, security is a structural property of the architecture — not a feature added to an insecure foundation.

---

## Service Provider

Any entity that stores, processes, transmits, or has the ability to access or control primary operational data on behalf of the governing entity. Service providers include, but are not limited to: application developers, platform operators, managed service providers, and entities providing infrastructure, hosting, or administrative support to systems containing primary operational data — regardless of whether their access is direct, delegated, purposeful, or incidental.

An entity does not become exempt from LEBOSS obligations by characterizing its role as infrastructure, utilities, or support. The governing criterion is the ability to access or control primary operational data, not the label applied to the relationship.

Service providers are stewards of business data, not owners. They must operate within explicitly granted Access Grants, disclose subprocessors, maintain audit records, and facilitate data portability upon exit.

Normative rules: LEBOSS-SVC-1 through SVC-9, LEBOSS-ACC-1.

See also: *Subprocessor*, *Access Grant*, *Governing Entity*, *Steward*

---

## Star (Element 2)

The third element of the LEBOSS Reference Model. A Star is the customer experience: the interface through which the outside world interacts with a business. Stars include websites, mobile applications, booking portals, customer kiosks, and any other interface through which customers, partners, or stakeholders make contact with the business.

A Star cannot function without a Planet to support it. Without a Star, a Planet serves no one.

---

## Steward

A party who holds and manages data or a system on behalf of its rightful owner, bound by an obligation to act in the owner's interest. Under LEBOSS, all service providers are stewards. Being a steward does not confer ownership.

---

## System of Record

The authoritative source of truth about governed actions in a LEBOSS-compliant environment. Under LEBOSS, the set of Audit Records constitutes the system of record for governed actions. The system of record is not a supplementary log — it is the canonical representation of what occurred.

See also: *Audit as System of Record*, *Audit Record*, *Audit Trail*

---

## Specification Boundary

The formal separation between what the LEBOSS standard defines normatively and what it defers to implementing systems.

LEBOSS defines: the organizational hierarchy, data ownership doctrine, access control requirements, audit requirements, service provider obligations, and conformance criteria.

LEBOSS does not define: runtime environments, API designs, infrastructure platforms, user interface designs, or specific software architectures.

Normative rules governing this boundary: LEBOSS-SPEC-1 through SPEC-4.

See also: *Implementation*, *Conformance*, *Reference Model*

---

## Subprocessor

A third-party entity used by a service provider that has the ability to access primary operational data — including entities providing infrastructure, hosting, or administrative support to systems containing primary operational data. A subprocessor is a service provider under this standard (LEBOSS-SVC-8) and must be disclosed to the governing entity (LEBOSS-SVC-5). Subprocessors are subject to the same LEBOSS service provider obligations as the primary service provider (LEBOSS-SVC-6).

See also: *Service Provider*, *Access Grant*, *Governing Entity*

---

## Succession Planning

The deliberate architectural design of a system to support the transfer of ownership — of data, credentials, contracts, and operational control — from one person or entity to another. LEBOSS's Legacy and Continuity principle requires that all compliant systems support succession planning.

---

## Universe (Element 0)

The first and foundational element of the LEBOSS Reference Model. The Universe is the root owner: the person, family, or registered legal entity that owns the entire business enterprise and everything within it. The Universe is the ultimate authority over all data access decisions in the LEBOSS hierarchy.

A Universe is not a software construct. It is a legal and organizational reality that LEBOSS-compliant systems must reflect and respect.

---

*LEBOSS Glossary of Terms — Open for community contribution through the standard Proposal process.*
