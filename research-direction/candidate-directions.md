# Candidate Research Directions

The following directions are initial hypotheses for a literature-led selection process. None is a final thesis topic, and none is currently claimed as novel.

## Direction A — Context-bound verification of selectively disclosed evidence

**Core idea:** Investigate how a verifier can establish not only that disclosed data is cryptographically valid, but that the evidence is bound to the intended subject, issuer, purpose and verification context.

Possible research question:

> Under what conditions can a verification protocol for selectively disclosed digital evidence prevent subject substitution, replay and cross-context confusion while preserving the intended privacy properties?

Potential contribution:
- A narrowly specified binding or verification mechanism;
- Formal security and correctness properties;
- An implementation and adversarial test suite;
- Comparison with relevant credential or proof-based approaches.

Risks:
- Existing standards may already solve much of the problem.
- The contribution must be more than combining known fields or checks.
- Privacy and unlinkability requirements may conflict with strong contextual binding.

## Direction B — Verifiable provenance across evidence transformations

**Core idea:** Study how integrity and provenance can be maintained when digital evidence is redacted, transformed, re-encoded or transferred between systems.

Possible research question:

> How can provenance and integrity claims be preserved and independently checked across a defined class of transformations applied to digital evidence?

Potential contribution:
- A transformation-aware provenance model;
- A verification protocol for a carefully bounded transformation class;
- Adversarial evaluation of missing, reordered or substituted provenance events.

Risks:
- The transformation class must be sharply bounded.
- Existing provenance standards and signed manifests may already cover the chosen case.

## Direction C — Security conformance testing for verification protocols

**Core idea:** Investigate whether independent implementations of a selected verification protocol behave consistently and preserve its stated security properties under malformed and adversarial inputs.

Possible research question:

> Can a model-based or differential testing method systematically detect security-relevant semantic inconsistencies across implementations of a defined verification protocol?

Potential contribution:
- A protocol behaviour model;
- A test-generation or differential-testing method;
- A reproducible benchmark of implementation behaviours;
- Analysis of security-relevant deviations.

Risks:
- Requires access to multiple suitable implementations.
- Finding bugs is not automatically a novel research contribution; the method and resulting evidence must be meaningful.

## Direction D — Privacy and revocation trade-offs in selective disclosure

**Core idea:** Study the interaction between selective disclosure, credential revocation, unlinkability and verifier assurance.

Possible research question:

> What measurable privacy and operational trade-offs arise from alternative revocation and status-checking mechanisms for a defined selective-disclosure credential system?

Potential contribution:
- A threat and privacy model;
- A controlled comparison of approaches;
- Quantified leakage, latency, communication and operational trade-offs.

Risks:
- A comparative study needs a clear new insight, not merely a benchmark.
- The scope must avoid trying to solve every credential privacy problem at once.

## Direction E — Long-term verifiability and cryptographic agility

**Core idea:** Investigate how signed or committed evidence can remain verifiable through key changes, algorithm transitions and trust-anchor updates.

Possible research question:

> How can a defined class of long-lived digital evidence preserve verifiability during cryptographic key and algorithm transitions, under explicit compromise and migration assumptions?

Potential contribution:
- A migration or renewal protocol;
- A formal analysis of trust continuity;
- Experimental comparison of storage, verification and migration costs.

Risks:
- Must be grounded in a concrete application and threat model.
- Post-quantum relevance alone is not sufficient novelty.

## Initial comparison

| Direction | Main strength | Main uncertainty |
|---|---|---|
| A. Context-bound selective disclosure | Direct continuity with PoLI; clear security properties to investigate | Existing standards may already address the gap |
| B. Transformation-aware provenance | Potentially broad relevance to digital evidence | Scope and transformation semantics |
| C. Protocol conformance testing | Strong empirical and reproducibility pathway | Access to implementations and novelty of method |
| D. Privacy and revocation | Clear measurable trade-offs | Risk of becoming a routine comparison |
| E. Long-term verifiability | Important long-horizon security problem | Need for a precise, tractable migration scenario |

## Selection rule

Do not choose by apparent novelty or trendiness. For each direction, establish:

1. What the best existing approaches already achieve.
2. What precise limitation remains.
3. Why that limitation matters.
4. What new mechanism, method or finding would address it.
5. How the claim can be falsified or tested.
6. Whether the work can be completed with available resources.
7. Whether the result would be sufficiently distinct for a strong publication.

The selected thesis may combine elements only if there is one central research question and a coherent contribution.
