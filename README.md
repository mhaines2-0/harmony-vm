# harmony-vm
An open, vendor-neutral governance architecture for non-deterministic computation, preserving human authority over AI through deterministic governance, cryptographically bound context, human-affirmed canonical states and independently verifiable computational lineage.
# Harmony Virtual Machine (HVM)

## An Open Governance Substrate for Non-Deterministic Computation

**Project status:** Architectural specification and proposed open-source initiative.

**Origin:** Australian Provisional Patent Application No. 2025906249, filed 12 December 2025.

**Originator:** Michael Andrew Haines, Australia.

## 1. Purpose

Harmony Virtual Machine (HVM) proposes a vendor-neutral computational architecture for preserving human authority over non-deterministic computation, including generative AI, agentic AI and other stochastic computational engines.

Its foundational principle is:

> Non-deterministic computation may propose what is to become authoritative, but it must not itself possess the authority to make it so.

HVM separates the governance of computation from the computation itself.

It is intended to enable individuals and organisations to benefit from increasingly capable AI systems while retaining independent control over their context, governance rules, authorisation requirements and authoritative computational states.

## 2. The Problem

As AI systems become increasingly agentic, their outputs are being incorporated into organisational workflows, institutional knowledge, decision-making processes and systems capable of consequential actions.

Existing technologies provide important mechanisms for:

- Agent orchestration.
- Human approval.
- Access control.
- Sandboxing.
- Policy enforcement.
- Audit logging.
- Cryptographic provenance.
- Interoperability.

However, the integration of these mechanisms into a common computational architecture with mandatory governance invariants remains an area worthy of investigation.

HVM proposes that human affirmation should be a constitutive element of the formation and identity of an authoritative computational state, rather than simply an approval event recorded alongside it.

## 3. Architectural Overview

HVM separates computation into two principal domains.

### Deterministic Governor

The Governor operates under the control of the individual or organisation deploying HVM.

It is responsible for:

- Maintaining entity-controlled context and governance rules.
- Constructing and sealing invocation contexts.
- Invoking designated computational engines.
- Receiving and suspending provisional outputs.
- Verifying human affirmation.
- Constructing canonical computational states.
- Maintaining cryptographically verifiable lineage.

The Governor does not determine the semantic correctness, meaning or truth of AI-generated outputs.

### Non-Deterministic Associators

Associators are computational engines, including large language models and other stochastic systems, invoked through a controlled interface.

Associators may be provided by competing commercial providers, open-source projects or locally hosted computational services.

They generate provisional artifacts but do not possess authority over the Governor or its canonical states.

The architecture is designed to enable the deploying entity to replace or combine Associators without surrendering control of its governance infrastructure.

## 4. The Eight Architectural Primitives

| Primitive | Purpose |
|---|---|
| Deterministic Governance Substrate | Enforces procedural governance rules and state transitions independently of non-deterministic computation. |
| Bounded Context Frame (BCF) | Cryptographically binds the context, applicable rules, engine identity and execution parameters. |
| Non-Deterministic Expansion Interface (NDEI) | Provides a controlled interface between the Governor and isolated computational engines. |
| Provisional Artifact State | Holds computational outputs in a suspended, non-canonical state pending human affirmation. |
| Affirmation Transition Function (ATF) | Verifies digitally signed approval from an authorised human-controlled credential. |
| Canonical State | Establishes an immutable identity for the affirmed computational result, incorporating its human signature. |
| Genealogical Ledger | Records signed transitions between canonical states. |
| Cryptographic Reconstruction Function (CRF) | Verifies recorded computational lineage without re-executing the original non-deterministic engine. |

The potential contribution of HVM lies in the mandatory relationships between these primitives rather than in the novelty of each mechanism considered independently.

## 5. Proposed Governance Invariants

A conformant HVM implementation should enforce the following invariants within its declared system and threat boundaries:

1. Non-deterministic computation cannot modify the deterministic governance rules governing its invocation.

2. Each governed invocation is associated with an immutable, cryptographically bound context.

3. The output of a non-deterministic engine is initially provisional and non-canonical.

4. A provisional artifact cannot independently acquire canonical status.

5. Canonicalisation requires cryptographically verified affirmation from an authorised human-controlled credential.

6. Human affirmation is a constitutive element of canonical state identity.

7. Canonical states and their recorded transitions are immutable, with unauthorised modification detectable.

8. Verification of recorded computational lineage does not require re-execution of the original non-deterministic engine.

9. An unapproved provisional artifact cannot propagate as an authoritative state within the governed computational lineage.

10. Semantic interpretation and judgment remain external to the deterministic governance substrate.

These invariants are architectural objectives requiring implementation, formal analysis and independent verification.

## 6. Canonical State Identity

The filed architecture defines the Canonical State as a five-element tuple:

```
CanonicalState = (
    ContextHash,
    RuleEnvelopeHash,
    EngineVersionHash,
    OutputHash,
    HumanSignature
)
```

The CanonicalStateHash is derived from a canonical encoding of these elements.

Consequently, human affirmation forms part of the cryptographic identity of the authorised result.

A change to any constituent element produces a different canonical state identity.

A future implementation must define the signed approval message, canonical encoding, credential verification, replay protection and associated security requirements.

## 7. Verification Without Re-Execution

Non-deterministic computational outputs may not be reproducible.

The original model may subsequently be modified, withdrawn or become inaccessible.

HVM seeks to address this problem by retaining sufficient cryptographic evidence and underlying records to verify:

- The context supplied to the computational engine.
- The applicable governance rules.
- The identified computational engine.
- The output returned.
- The human affirmation associated with canonicalisation.
- The recorded lineage of approved computational states.

Verification establishes the integrity and authorisation of recorded artifacts. It does not, by itself, establish their factual correctness or the truth of their contents.

## 8. Potential Advantages

### Human Primacy

AI-generated artifacts do not independently acquire authoritative status within the governed system.

### Organisational Sovereignty

Organisational context, rules and approved computational history remain under the control of the deploying entity.

### Provider Independence

Organisations can potentially change or combine AI providers without replacing their underlying governance architecture.

### Cryptographic Accountability

Human affirmation is incorporated into the identity of approved computational states.

### Verifiable Provenance

Recorded computational lineage remains verifiable without dependence on continued access to the original AI engine.

### Containment of Error Propagation

Unapproved outputs cannot silently propagate as authoritative states within the governed computational lineage.

### Institutional Knowledge Continuity

Organisations can progressively accumulate human-affirmed knowledge and artifacts independently of individual AI providers.

## 9. Relationship to Existing Technologies

HVM is not intended to replace existing agentic frameworks, model connectivity protocols, security technologies or orchestration systems.

Potential complementary technologies include:

| Technology | Potential relationship |
|---|---|
| MCP | Standardised connectivity between AI systems, tools and contextual resources. |
| A2A | Interoperable communication between agents and agentic systems. |
| AGENTS.md | Communication of contextual instructions and procedural guidance. |
| goose | Agentic workflows operating within designated governance boundaries. |
| agentgateway | Connectivity, routing, access control and observability. |
| OpenSandbox | Isolated computational execution environments. |
| Policy engines | Deterministic evaluation of procedural constraints. |
| Cryptographic attestation frameworks | Verification of identities, artifacts and provenance. |

These are proposed integration opportunities. No existing integrations are claimed.

A key objective of the project is to identify which HVM functions are already adequately addressed by existing technologies and where the architecture may provide additional value.

## 10. Potential Applications

- Financial services and transaction governance.
- Government administration and accountable AI-assisted decision-making.
- Clinical and healthcare decision support.
- Engineering design and certification.
- Construction assessment and payment approval.
- Critical infrastructure management.
- Software engineering and artifact provenance.
- Enterprise knowledge management.
- Multi-model AI collaboration.
- Personal and organisational AI assistants.

The architecture governs the formation of authoritative computational states. Preventing unauthorised external actions requires appropriate independently enforced execution boundaries.

## 11. Scope and Limitations

HVM does not claim to:

- Make AI-generated information inherently correct.
- Eliminate hallucinations.
- Establish the truth of human-approved information.
- Eliminate human error or malicious human behaviour.
- Establish live human presence solely through a digital signature.
- Prevent every form of administrative or infrastructure compromise.
- Prevent external actions outside its governed system boundary.

The actual security guarantees depend upon the implementation, trusted computing boundary, credential infrastructure and threat model.

These limitations are intended to be addressed explicitly through technical review and development rather than concealed behind broad claims of AI safety.

## 12. Current Project Status

The project currently comprises:

- An architectural specification.
- A provisional patent specification filed on 12 December 2025.
- Supporting architectural diagrams.
- Proposed governance invariants.
- A proposed development roadmap.

There is not yet:

- A working software reference implementation.
- An independently verified security model.
- A formal conformance test suite.
- An established software maintainer community.
- Documented external adoption.

The project is seeking technical collaboration to establish whether its architectural contribution warrants implementation and further development.

## 13. Proposed Open Development

The immediate objectives are to:

1. Subject the architecture to independent technical evaluation.
2. Identify relevant prior art and existing implementations.
3. Determine whether HVM adds material value to existing technologies.
4. Refine and publish an open technical specification.
5. Develop a minimal reference implementation.
6. Establish a formal threat model.
7. Test the proposed governance invariants.
8. Demonstrate interoperability with multiple AI providers and agentic frameworks.
9. Establish an independently verifiable conformance framework.
10. Develop sustainable, neutral community governance.

See [ROADMAP.md](ROADMAP.md) for the proposed development pathway.

## 14. Intellectual Property and Licensing

The originator's objective is universal availability rather than exclusive proprietary commercial exploitation.

The proposed licensing arrangements are:

- Software: Apache License 2.0.
- Documentation and architectural specifications: Creative Commons Attribution 4.0 International.
- Any relevant retained patent rights: worldwide royalty-free availability through appropriate legally effective arrangements.

These are proposed arrangements pending formal adoption and legal confirmation.

This statement does not itself constitute a patent licence or covenant.

## 15. Community Governance

The project is initially coordinated by its originator.

The intention is to transition towards transparent, vendor-neutral, community-based technical governance.

The project is interested in collaboration with the Agentic AI Foundation (AAIF) and its existing projects.

No Foundation affiliation, acceptance or endorsement is currently claimed.

If the architecture's useful components can be delivered more effectively through existing open-source projects, that outcome would be consistent with the project's purpose.

## 16. Contributions Welcome

Contributions are particularly welcome in:

- Computational architecture.
- Distributed systems.
- Cryptography.
- Formal verification.
- Capability-based security.
- Trusted execution environments.
- Agentic AI frameworks.
- Human identity and authorisation.
- Software provenance.
- Threat modelling.
- Adversarial testing.
- Open standards development.

Technical criticism, identification of existing equivalent mechanisms and demonstrations that proposed invariants cannot be achieved are equally valuable contributions.

The objective is not to defend the original architecture against criticism, but to determine its practical value and improve it wherever possible.

## 17. Supporting Documentation
The following documents comprise the original Harmony VM architectural specification and supporting documentation.

**Australian Provisional Patent Application No. 2025906249**

**Filing date:** 12 December 2025

- [Harmony Machine: System and Method for Governance of Non-Deterministic Computation – Original Provisional Patent Specification](Harmony_Architecture_Provisional_Patent_Specification_Filed_12_Dec_2025%2820261130-101124%29.pdf)

- [Figure 1 – Architectural Overview of the Harmony Machine](Fig.%201%20-%20Architectural%20Overview%20of%20the%20Harmony%20Machine.pdf)

- [Figure B – Governor–Associator Interface and Processing Sequence]([FIG%20B%20%E2%80%93%20Governor%E2%80%93Associator%20Interface%20and%20Processing%20Sequence.pdf](https://github.com/mhaines2-0/harmony-vm/blob/main/FIG%20B%20%E2%80%93%20Governor%E2%80%93Associator%20Interface%20and%20Processing%20Sequence.pdf))

- [Project Development Roadmap](ROADMAP.md)

The documents are made available to facilitate independent technical evaluation, comparative assessment and collaborative development of an open, vendor-neutral computational governance architecture.
- Project Development Roadmap.

## 18. Contact

Michael Andrew Haines

Australia

GitHub: https://github.com/mhaines2-0

Please use the project issue tracker for technical discussion and expressions of interest in collaboration.

---

**Harmony VM seeks to make AI capability available without making AI the ultimate source of computational authority.**
