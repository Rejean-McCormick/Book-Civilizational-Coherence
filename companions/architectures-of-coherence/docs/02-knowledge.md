# 02 — Semantic Knowledge Heritage

[Contents](../README.md)

## From documents to knowledge structures

A document is a manifestation of knowledge, not necessarily its most reusable representation. The Semantic Web raised the problem of identifying concepts and making their relationships computationally useful. kOA extends that ambition by connecting knowledge structures to educational, linguistic and organizational uses.

## Kristal: crystallization and polymorphism

A Kristal is a structured knowledge artifact. The model aims to make assertions, relationships, contexts, values and references explicit. It must be able to distinguish a binary proposition from a continuous measurement, a graded assessment or a condition.

The value of a property, confidence in that value and recognition by an authority are distinct. An uncertain assertion can be preserved with its status; competing interpretations can coexist without imposing a choice on everyone.

Arketype provides compositional forms suited to different objects: taxonomy, chronology, topology, invariants, causality, protocols, layered interpretations and hybrid structures. Polymorphism is essential to covering diverse domains without reducing all knowledge to a single form.

## Acquisition and EncyKlopedia

The heritage can be enriched through Wikidata, Wikipedia, specialized sources, human contributions and AI-assisted transformations. In particular, EncyKlopedia aims to convert encyclopedic knowledge into semantic structures on an industrial scale. Acquisition is not equivalent to validation.

The target architecture explicitly separates research, source custody, mapping, authoring, qualification and publication. A corpus should be selectable, distributable and enrichable independently of the entire encyclopedia. No final size is assumed here.

## Konstellation: making knowledge navigable

Konstellation aims to enable navigation across conceptual relationships. Konstellation Light is a static reading interface distinct from the full server; its documentation describes semantic previews and integrity checks. A successful preview does not confer publication authorization, and the actual scope of a collection must be verified when it is distributed.

Its epistemic value lies in making relationships visible that may remain implicit in prose: prerequisites, conditions, causes, exceptions and contradictions. This logical enrichment is an objective to be checked against sources, not an automatic guarantee of fidelity.

## Cumulative refinement

```mermaid
flowchart LR
    S[Sources] --> A[Acquisition]
    A --> K[Candidate Kristal]
    K --> Q[Qualification]
    Q --> P[Authorized publication]
    P --> N[Navigation and projections]
    N --> C[Challenge or improvement]
    C --> K
```

Purity here means measurable improvements in accuracy, consistency and traceability, not an absolute truth score. Fidelity checks, independent reviews and explicit corrections can progressively refine corpora. AI contributes to this work, but its revisions do not constitute proof by themselves.

## Seals, provenance and pluralism

A contributor can attest to a version of their work. A specialist, university or professional association can then recognize that version within its own scope. International organizations could in turn recognize corpora or competent authorities; this is a scenario, not an established partnership.

Attestations should remain tied to the exact version and scope, with verifiable identity, date, revocation capability and preservation of original attribution. Artifact integrity does not establish the truth of its assertions.

A community can create a corpus variant and challenge particular assertions. This freedom does not transfer attestations from one version to another. Authorities, evidence and disagreements remain inspectable.

## Distributed reconciliation

A common backbone — compatible schemas, conventions, identifiers and tools — facilitates exchange. It cannot by itself resolve substantive contradictions. Variants, lineage and attestation scope must be preserved; compatible improvements can be merged while substantive conflicts require explicit review.

## Reconciliation without compulsory convergence

Replicas share a backbone by origin: schemas, identity conventions and contracts simplify exchange. This is not a guarantee of semantic agreement or automatic merge. Record lineage, dependencies, conflicting assertions, recognition scopes and correction receipts; merge compatible improvements without silently replacing dissent. A reference institution may recognize a version, while another community retains a competing version. No institution is a necessary global arbiter.

A seal must be understood as scoped recognition or attestation, not truth itself. Technical signature validity, author attribution, competence, and scientific validity are distinct. An institutional recognition scenario is not a partnership or a credential already issued. See [implementation boundaries](../../../book-definition/core/07_KOA_IMPLEMENTATION_BOUNDARIES.md), and the existing [knowledge contributor scenario](../../../scenarios/knowledge/SCN-KNOW-001-unknown-contributor-kristall.md).

[Next: language](03-language.md) · [References](12-sources.md)
