# PoLI — Preliminary Technical Progress

This document records the current project context at a high level. It is not a security audit, final evaluation report or claim of publication-ready evidence.

## 1. Work explored

The Phase 2 work has included:

- A versioned envelope design;
- Merkle-based integrity structures;
- Verification and acceptance/rejection scenarios;
- Tests involving subject or context consistency;
- Performance and capacity-oriented experiments;
- Consideration of permissioned versus permissionless operation;
- Discussion of disclosure and access-policy requirements.

## 2. Reported test work

The project notes record an F2 test set of 168 observations, comprising 102 ACCEPT and 66 REJECT outcomes.

The project notes also record F3 timing and capacity experiments. The raw methodology, units, environment, scripts and outputs should be retained and reviewed before any of those measurements are used in a thesis or publication.

F4 was marked PARTIAL because independent human review had not been completed. Publication was therefore not considered ready on that basis.

## 3. Interpretation limits

The observations above should be treated as preliminary project results. Before relying on them academically, the research must:

1. Preserve the exact test definitions and expected outcomes.
2. Document the software version, environment and dependencies.
3. Re-run tests from a clean setup.
4. Establish whether the test set represents realistic and adversarial cases.
5. Identify coverage gaps and false acceptance/rejection risks.
6. Obtain independent review where appropriate.
7. Report limitations and deviations transparently.

A successful test suite demonstrates only the behaviours it actually tests. It does not, by itself, prove the security of the overall system.

## 4. Evidence to collect

The following artefacts should be linked or archived as they become available:

- Source code and tagged commits;
- Test specifications and fixtures;
- Reproducible test commands;
- Raw test outputs;
- Environment and dependency records;
- Performance measurement scripts and raw measurements;
- Threat model and security-property definitions;
- Independent review notes;
- Known limitations and unresolved issues.

## 5. Thesis relevance

The most valuable output from PoLI may be the experience and concrete failure cases it provides. The final thesis should not inherit its architecture without justification. Any reused component must be evaluated against the final research question and threat model.
