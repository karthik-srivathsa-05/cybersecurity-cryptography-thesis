# Problem Landscape

This document maps broad problem families that may contain a suitable thesis question. It is an exploration aid, not a literature review and not evidence that any listed issue remains unsolved.

## 1. Integrity versus contextual correctness

Cryptographic integrity mechanisms can help detect changes to committed data. However, a valid integrity proof alone may not establish that the data is about the expected subject, belongs to the intended transaction, was issued by an appropriate authority, or is being interpreted under the correct context.

Questions to investigate:

- Which security properties are actually guaranteed by common integrity mechanisms?
- How are subject, issuer, purpose, time and transaction context bound to evidence?
- Which forms of substitution, replay, mix-up or cross-context reuse are in scope?
- What is already addressed by established credential and protocol standards?

## 2. Privacy-preserving verification

A verifier may need to establish a claim without receiving all of the underlying information.

Questions to investigate:

- What trade-offs exist between selective disclosure, unlinkability, revocation and issuer accountability?
- How can disclosed attributes be bound to the correct subject and credential?
- What metadata leakage remains even when content is hidden?
- Which existing signature, commitment and proof systems already provide the required properties?

## 3. Digital provenance and lifecycle integrity

Digital evidence may pass through multiple systems and actors between creation and verification.

Questions to investigate:

- What constitutes a verifiable provenance record?
- How can provenance claims be authenticated and ordered?
- How should key rotation, revocation, compromise and recovery be represented?
- What happens when evidence is transformed, redacted, aggregated or migrated?
- How can a verifier distinguish an intact record from a trustworthy record?

## 4. Protocol correctness and implementation conformance

A protocol may have a sound design but still be implemented inconsistently or insecurely.

Questions to investigate:

- Do deployed implementations conform to their stated protocol semantics?
- Can differential testing, model-based testing or formal methods reveal security-relevant inconsistencies?
- How should parsers handle ambiguous, malformed or adversarial inputs?
- Which classes of implementation defects are not adequately caught by current test suites?

## 5. Attestation and trust boundaries

Systems often rely on statements made by devices, services, organisations or software components.

Questions to investigate:

- What does an attestation actually prove, and what assumptions does it inherit?
- How can relying parties evaluate the trustworthiness and freshness of attestations?
- How should trust be composed across multiple providers?
- How do compromise, stale state and revocation affect downstream decisions?

## 6. Cryptographic agility and long-term verification

Evidence may need to remain verifiable as algorithms, keys and trust infrastructures change.

Questions to investigate:

- How can long-lived evidence be migrated without losing verifiability?
- What are the security and operational costs of algorithm agility?
- How should signatures and timestamps be renewed or re-established?
- Which post-quantum migration problems are sufficiently specific and experimentally tractable?

## Cross-cutting evaluation dimensions

Candidate topics should be assessed against the dimensions relevant to their threat model:

- Correctness and soundness of verification.
- Resistance to forgery, substitution, replay and context confusion.
- Confidentiality and metadata leakage.
- Key compromise, revocation and recovery.
- Availability and denial-of-service exposure.
- Computational, storage and communication costs.
- Interoperability and implementation complexity.
- Reproducibility and independent verification.

## Important caution

These problem statements are prompts for literature investigation. They must not be presented as confirmed research gaps until current papers, standards and implementations have been examined.
