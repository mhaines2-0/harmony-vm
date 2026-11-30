# Harmony Virtual Machine (HVM)

## Proposed Project Development Roadmap

### Project status: Pre-implementation

## 1. Development Objective

The objective is to establish whether Harmony Virtual Machine provides a technically advantageous, vendor-neutral architecture for preserving human authority over non-deterministic computation.

Subject to independent technical evaluation, the project seeks to develop:

- An open architectural specification.
- Standardised component interfaces.
- A minimal open-source reference implementation.
- A formal security and threat model.
- An independently verifiable conformance framework.
- Integration with existing agentic AI infrastructure.
- Sustainable, community-based technical governance.

Development will be milestone-driven rather than governed by predetermined delivery dates.

The roadmap does not presume that HVM must become a standalone software project. Integration of its useful architectural mechanisms into existing open-source projects would also constitute a successful outcome.

---

## Phase 0: Intellectual Property and Public Availability

### Objective

Establish the basis on which the architecture can be made universally available.

### Tasks

- Confirm ownership and status of the relevant intellectual property.
- Resolve intellectual property implications for related inventions.
- Establish appropriate software and documentation licences.
- Establish legally effective royalty-free arrangements for any relevant retained patent rights.
- Publish the approved architectural documentation in a permanently accessible public repository.
- Establish a public GitHub repository and issue tracker.
- Invite independent technical review.

### Deliverables

- Published architectural documentation.
- Documented intellectual property and licensing arrangements.
- Public project repository.
- Initial README and development roadmap.

### Completion Criteria

The architecture is publicly accessible, and prospective contributors can establish the terms under which they may use and contribute to it.

---

## Phase 1: Independent Technical Evaluation

### Objective

Determine whether HVM provides material additional value beyond existing computational governance mechanisms.

### Tasks

- Review existing agentic AI governance architectures.
- Identify relevant prior art and emerging standards.
- Compare HVM with existing deterministic policy engines, approval mechanisms, capability-based security architectures and cryptographic provenance systems.
- Evaluate potential relationships with existing AAIF projects.
- Identify architectural deficiencies, unnecessary duplication and implementation risks.
- Examine the practical value of incorporating human affirmation into canonical state identity.
- Evaluate the implications of mandatory suspension for workflow scalability and human workload.
- Determine whether a standalone project or integration with existing projects is preferable.
- Recruit initial technical collaborators.

### Deliverables

- Comparative technical assessment.
- Documented architectural strengths and weaknesses.
- Initial list of unresolved technical questions.
- Proposed project scope.
- Preliminary technical contributor group.

### Completion Criteria

Independent technical review establishes a credible basis for further development.

If the review establishes that existing technologies adequately address the proposed requirements, the project scope should be revised or its useful mechanisms contributed to existing projects.

---

## Phase 2: Open Technical Specification

### Objective

Translate the architectural proposition into an implementable, testable technical specification.

### Tasks

Define the interfaces, data structures, state transitions and invariants associated with the eight architectural primitives.

### 2.1 Deterministic Governance Substrate

- Define the governance state machine.
- Identify trusted components and external dependencies.
- Specify deterministic execution requirements.
- Define permitted and prohibited state transitions.
- Establish the boundary between procedural governance and semantic interpretation.

### 2.2 Bounded Context Frame (BCF)

- Define mandatory and optional fields.
- Specify canonical encoding.
- Specify hashing and signing requirements.
- Define context and rule-envelope identity.
- Define engine identification and execution parameters.
- Establish invocation identity and lineage binding.
- Define confidentiality and disclosure requirements.

### 2.3 Non-Deterministic Expansion Interface (NDEI)

- Define invocation and response protocols.
- Specify isolation requirements.
- Define permitted information flows.
- Establish provider-independent interfaces.
- Specify timeout and failure behaviour.
- Define how multiple Associators may be invoked without transferring governance authority to them.

### 2.4 Provisional Artifact State

- Define provisional artifact identity and metadata.
- Specify suspension semantics.
- Define permitted presentation and inspection operations.
- Prevent unauthorised propagation into canonical lineage.
- Define rejection, abandonment and retention behaviour.

### 2.5 Affirmation Transition Function (ATF)

- Specify the complete signed affirmation message.
- Bind affirmation to the exact artifact and invocation.
- Define authorised credential verification.
- Address credential revocation and expiry.
- Prevent replay and approval substitution.
- Define optional multisignature affirmation requirements.
- Specify deterministic acceptance and rejection conditions.

### 2.6 Canonical State

- Specify the five-element Canonical State tuple.
- Define canonical serialisation and hashing.
- Specify atomic state formation.
- Establish immutability requirements.
- Define the relationship between human affirmation and canonical state identity.

### 2.7 Genealogical Ledger

- Specify signed TransitionRecords.
- Define parent and child state relationships.
- Define lineage traversal requirements.
- Address concurrent transitions and conflicting records.
- Specify append-only integrity and rollback detection.
- Define underlying artifact retention and retrieval requirements.

### 2.8 Cryptographic Reconstruction Function (CRF)

- Define deterministic verification procedures.
- Specify verification of recorded context, rules, engine identity and outputs.
- Specify verification of human affirmation.
- Define lineage reconstruction without AI re-execution.
- Establish handling of missing, altered or unverifiable records.

### Deliverables

- HVM Technical Specification v0.1.
- Component interface definitions.
- Data structure schemas.
- State transition diagrams.
- Architectural invariants.
- Initial interoperability requirements.

### Completion Criteria

Independent developers can implement the core architecture from the published specification without relying on undocumented assumptions.

---

## Phase 3: Threat Model and Security Architecture

### Objective

Establish the precise conditions under which the proposed governance invariants can be enforced.

### Tasks

Define the trusted computing boundary, adversary capabilities and security assumptions.

Evaluate threats including:

- Malicious AI-generated instructions.
- Prompt injection.
- Attempts to modify governance rules.
- Unauthorised provisional artifact propagation.
- Administrative bypass.
- Credential theft or compromise.
- Forged or substituted approvals.
- Replay attacks.
- Time-of-check/time-of-use vulnerabilities.
- Ledger modification, deletion and rollback.
- Model identity misrepresentation.
- Context data exfiltration.
- Compromised external dependencies.
- Unauthorised external execution.

Distinguish between:

- Properties enforced by the architecture.
- Properties dependent on implementation.
- Properties dependent on external infrastructure.
- Threats outside the declared system boundary.

Investigate whether existing security technologies and AAIF projects can satisfy the required isolation and authorisation conditions.

### Deliverables

- Published threat model.
- Security assumptions and trust boundaries.
- Security requirements specification.
- Threat-to-mitigation traceability matrix.
- Initial adversarial test cases.

### Completion Criteria

The project's security claims are precisely scoped, technically defensible and capable of independent testing.

---

## Phase 4: Minimal Reference Implementation

### Objective

Demonstrate that the eight architectural primitives can operate together in a functioning computational governance system.

### Initial Implementation Scope

The minimum viable reference implementation should support:

1. Construction and sealing of a Bounded Context Frame.
2. Invocation of an isolated non-deterministic computational engine.
3. Receipt of a provisional artifact.
4. Suspension pending external affirmation.
5. Presentation of the provisional artifact for human review.
6. Cryptographically verified affirmation.
7. Formation of a Canonical State.
8. Recording of a signed genealogical transition.
9. Independent reconstruction and verification of recorded lineage.

The initial implementation should minimise infrastructure complexity and avoid dependencies that unnecessarily constrain portability.

### Proposed Demonstration

A human supplies a computational request.

The Governor constructs a Bounded Context Frame and invokes an Associator.

The Associator returns a provisional artifact.

The Governor suspends canonicalisation until a valid human affirmation is received.

Following successful verification, the Governor constructs the Canonical State and records its genealogical transition.

An independent verification utility subsequently validates the recorded state and its lineage without invoking the original Associator.

### Deliverables

- Open-source reference implementation.
- Installation and execution instructions.
- Sample governed workflows.
- Cryptographic verification utility.
- Automated build and test infrastructure.
- Initial implementation documentation.

### Completion Criteria

An independent developer can install, execute and verify a complete governed computational workflow.

---

## Phase 5: Conformance and Adversarial Testing

### Objective

Establish whether the reference implementation satisfies the architectural invariants within its declared threat model.

### Minimum Conformance Tests

| Test | Required outcome |
|---|---|
| Non-deterministic engine attempts to modify governance rules | Modification prevented within the declared boundary. |
| Invocation context is altered after sealing | Integrity verification fails. |
| AI returns a malicious executable instruction | Instruction remains provisional and is not executed by the Governor. |
| No human affirmation is provided | No Canonical State is formed. |
| Unauthorised credential is presented | Canonicalisation is rejected. |
| Approval is substituted between artifacts | Canonicalisation is rejected. |
| Approval is replayed | Unauthorised repeated transition is prevented. |
| Provisional artifact attempts to propagate as canonical | Propagation is prevented. |
| Canonical artifact is modified | Integrity verification fails. |
| Required ledger records are altered or missing | Verification fails or reports incomplete lineage. |
| Ledger rollback is attempted | Rollback is prevented or detected within the declared threat model. |
| Original AI engine becomes unavailable | Recorded lineage remains verifiable, provided required evidence is retained. |
| Multiple affirmations are required | Canonicalisation cannot occur until the specified requirements are satisfied. |
| AI provider is replaced | Governance invariants remain unchanged. |

Additional testing should evaluate administrative bypass resistance, compromised infrastructure and concurrent state transitions.

### Deliverables

- Automated conformance test suite.
- Adversarial testing framework.
- Published test results.
- Documented limitations and unresolved vulnerabilities.
- Revised technical specification and implementation.

### Completion Criteria

The reference implementation satisfies the defined conformance tests, with remaining security limitations transparently documented.

---

## Phase 6: Interoperability and Ecosystem Integration

### Objective

Demonstrate that HVM is independent of individual AI providers and can complement existing agentic AI infrastructure.

### Tasks

- Integrate multiple independent AI providers.
- Integrate at least one locally hosted computational engine.
- Demonstrate provider replacement without changing core governance invariants.
- Evaluate integration with MCP.
- Evaluate integration with A2A.
- Evaluate integration with agentgateway.
- Evaluate isolated execution using technologies such as OpenSandbox.
- Evaluate governed agentic workflows using frameworks such as goose.
- Investigate compatibility with existing policy engines and attestation frameworks.
- Define portable interfaces for third-party implementations.
- Identify overlapping functionality that could be delegated to existing projects.

### Deliverables

- Multi-provider demonstrations.
- Integration adapters.
- Interoperability documentation.
- Comparative performance and security assessments.
- Independent implementation guidance.

### Completion Criteria

The core governance architecture operates across multiple computational providers and demonstrates a credible integration pathway with existing open-source infrastructure.

---

## Phase 7: AAIF Sandbox Readiness

### Objective

Establish the technical and organisational foundations required for formal consideration as an AAIF Sandbox project.

This phase may proceed in parallel with reference implementation and conformance development.

### Tasks

- Establish an active software maintainer community.
- Adopt an appropriate OSI-approved permissive software licence.
- Publish governance and contribution documentation.
- Establish public technical decision-making processes.
- Maintain a publicly accessible issue tracker.
- Establish CI/CD and versioned release processes.
- Publish the working reference implementation.
- Identify intended users and external expressions of interest.
- Seek an appropriate Technical Committee sponsor where applicable.
- Complete the relevant AAIF project submission requirements.
- Resolve contribution agreements, technical charter and project asset arrangements.

### Deliverables

- Public working implementation.
- README.md.
- ROADMAP.md.
- LICENSE.
- GOVERNANCE.md.
- CONTRIBUTING.md.
- SECURITY.md.
- MAINTAINERS.md.
- Documented release and testing processes.
- Supporting Sandbox project thesis.

### Completion Criteria

The project satisfies the AAIF Sandbox admission criteria applicable at the time of submission.

Admission remains subject to the Foundation's formal assessment and approval processes.

---

## Phase 8: Demonstration, Adoption and Growth

### Objective

Establish whether HVM delivers sufficient practical value to justify broader adoption and continued community investment.

### Potential Demonstration Domains

| Domain | Demonstration |
|---|---|
| Software engineering | Human-affirmed code generation and verifiable artifact lineage. |
| Enterprise knowledge management | Formation of provider-independent, human-affirmed institutional knowledge. |
| Financial services | Verifiable approval of AI-assisted financial assessments. |
| Government | Traceable AI-assisted administrative decision-making. |
| Construction and engineering | Governed assessment, certification and payment approval records. |
| Healthcare | Human affirmation of AI-generated clinical recommendations. |

### Tasks

- Identify willing external pilot participants.
- Establish measurable pilot objectives.
- Assess usability and human affirmation workload.
- Measure governance-related performance overhead.
- Assess integration and maintenance costs.
- Evaluate portability between providers.
- Collect independent technical feedback.
- Encourage third-party implementations.
- Establish sustainable community maintainership.
- Evaluate readiness against AAIF Growth-stage criteria.

### Deliverables

- Documented pilot implementations.
- External adoption evidence.
- Comparative evaluation reports.
- Performance and usability assessments.
- Independent security findings.
- Updated development and growth plans.

### Completion Criteria

Independent users and contributors demonstrate that HVM provides material practical value, and the project satisfies the applicable requirements for further lifecycle progression.

---

## 2. Cross-Cutting Development Principles

The following principles apply throughout all development phases.

### Human Authority

Non-deterministic computation must not independently confer canonical authority on its outputs.

### Vendor Neutrality

The governance architecture must not depend unnecessarily on any individual AI provider.

### Technical Minimalism

Existing reliable technologies should be reused wherever they satisfy the architectural requirements.

### Explicit Security Boundaries

Security claims must identify their assumptions, dependencies and limits.

### Independent Verification

Architectural invariants should be capable of independent verification wherever technically achievable.

### Open Collaboration

Technical criticism, competing implementations and identification of equivalent existing mechanisms are encouraged.

### Universal Availability

The project seeks the widest possible availability of its useful architectural mechanisms.

### Evidence-Based Development

Continued development should be justified by demonstrated technical value rather than attachment to the original architecture.

---

## 3. Initial Measures of Success

| Measure | Proposed success criterion |
|---|---|
| Architectural completeness | All eight primitives are formally specified. |
| Deterministic governance | Equivalent governance inputs produce equivalent governance decisions. |
| Human affirmation | Canonicalisation cannot occur without valid affirmation within the declared boundary. |
| Approval binding | Affirmation cannot be substituted between distinct artifacts. |
| Provider independence | Multiple AI engines operate under common governance invariants. |
| Provenance | Recorded computational lineage is independently verifiable. |
| Non-replay verification | Verification does not require re-execution of the original AI engine. |
| Security | Defined adversarial tests are satisfied within the declared threat model. |
| Usability | Human affirmation workload is measured and demonstrated to be practical for selected applications. |
| Interoperability | Published interfaces support integration with existing infrastructure. |
| Community | Independent developers contribute to the specification and implementation. |
| Adoption | External users demonstrate practical benefits. |

## 4. Roadmap Summary

| Phase | Milestone |
|---|---|
| 0 | Intellectual property and public availability |
| 1 | Independent technical evaluation |
| 2 | Open technical specification |
| 3 | Threat model and security architecture |
| 4 | Minimal reference implementation |
| 5 | Conformance and adversarial testing |
| 6 | Interoperability and ecosystem integration |
| 7 | AAIF Sandbox readiness |
| 8 | Demonstration, adoption and Growth readiness |

## 5. Current Priority

The immediate priority is to attract technically qualified collaborators to evaluate the architecture before committing substantial resources to implementation.

The project welcomes contributions that establish:

- Which proposed mechanisms already exist.
- Which architectural relationships may be distinctive.
- Which proposed invariants are technically achievable.
- Which security assumptions require further examination.
- Which existing projects could provide implementation components.
- Whether HVM provides sufficient additional value to justify independent development.

The project's ultimate success will be measured by the availability and effectiveness of open computational governance mechanisms, irrespective of whether they retain the Harmony VM name.

---

This roadmap is a proposal for collaborative development. It does not represent committed funding, established implementation capacity, confirmed delivery dates or admission to the Agentic AI Foundation.
