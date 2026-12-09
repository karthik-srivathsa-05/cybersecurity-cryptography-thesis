# Method for Establishing a Defensible Research Gap

## Objective

Establish whether a candidate problem is genuinely unresolved and whether a proposed thesis contribution would add something meaningful beyond existing research and deployed approaches.

## 1. Define the problem precisely

For each candidate, write:

- The asset or capability being protected;
- The system and actors;
- The trust assumptions;
- The adversary and capabilities;
- The security or privacy failure of concern;
- The consequences of that failure;
- The setting in which the problem occurs.

Avoid broad claims such as "existing systems are insecure" or "there is no privacy-preserving solution."

## 2. Search the literature systematically

Use scholarly databases and publisher platforms appropriate to the topic. Search for:

- Foundational constructions and protocols;
- Recent peer-reviewed papers;
- Systematic reviews and surveys;
- Standards and specifications;
- Implementations and technical reports where relevant;
- Papers that challenge or supersede the initial hypothesis.

Record search strings, databases, dates, inclusion criteria and exclusion criteria so that the process can be repeated.

## 3. Build an evidence matrix

For every relevant source, record:

| Field | What to capture |
|---|---|
| Citation | Full bibliographic details and stable identifier |
| Problem | What the work attempts to solve |
| Assumptions | Trust, adversary and deployment assumptions |
| Mechanism | Main technical approach |
| Properties | What is formally or experimentally established |
| Evaluation | Dataset, implementation, baselines and metrics |
| Limitations | Explicit limitations and independently observed boundaries |
| Relevance | How it relates to the candidate thesis problem |

Do not infer a paper's guarantees from its abstract alone. Inspect the threat model, construction, proofs and evaluation.

## 4. Check standards and real implementations

A research gap may be absent even if a paper does not discuss a feature. Check whether standards, protocol specifications, libraries or deployed systems already provide it.

For each candidate, ask:

- Is the proposed capability already standardised?
- Is it already implemented in a widely used system?
- Does the proposed work duplicate a known construction?
- Are apparent differences only terminology or application-specific packaging?
- What failure mode remains after existing mitigations?

## 5. Classify the gap

Possible gap categories include:

- **Security gap:** A relevant adversarial capability is not adequately addressed.
- **Correctness gap:** Existing mechanisms do not establish a required property.
- **Privacy gap:** A required privacy property is not achieved under the stated threat model.
- **Interoperability gap:** Independent systems cannot reliably interpret or verify the same evidence.
- **Implementation gap:** Existing designs are not reliably realised in practice.
- **Evaluation gap:** Important claims lack adequate empirical or comparative evidence.
- **Operational gap:** Key management, revocation, recovery or lifecycle needs remain unresolved.

A gap must be supported by evidence, not just assigned a label.

## 6. Formulate the contribution

State exactly what will be new:

- A construction or protocol;
- A formal model or proof;
- A test-generation or evaluation method;
- A reproducible empirical finding;
- A clearly bounded combination of the above.

Then identify the strongest existing baseline and explain the precise difference.

## 7. Design falsifiable evaluation

For each proposed claim, specify:

- A measurable property or outcome;
- A baseline;
- Test cases, including negative and adversarial cases;
- Experimental controls;
- Metrics and measurement conditions;
- Expected failure conditions;
- Threats to validity.

A good research claim should be possible to disconfirm.

## 8. Novelty and feasibility gate

Do not select a candidate until the following are answered:

1. What is already known?
2. What remains unknown or inadequately addressed?
3. What evidence supports that statement?
4. What exactly will this thesis add?
5. How will the contribution be evaluated?
6. What resources, data and expertise are needed?
7. What are the main risks and fallback options?

## 9. Research integrity

- Cite sources accurately.
- Distinguish source claims from personal interpretation.
- Do not present future work in a paper as proof that the problem remains open.
- Do not equate an unimplemented feature with a research gap.
- Do not claim formal security without a suitable model and analysis.
- Do not generalise beyond the evaluated assumptions and settings.
- Preserve negative results and limitations.
