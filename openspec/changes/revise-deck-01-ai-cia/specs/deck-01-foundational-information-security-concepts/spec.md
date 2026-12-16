# CIA examples for AI

## Purpose

Connect AI security examples to the existing CIA explanations while preserving every foundational security topic in deck 01.

A03; sources BASE-01, NIST-AML, OWASP-2025.

Baseline preservation uses content-pack/baseline-inventory.csv at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. Shared standards apply; pending legacy remediation cannot be treated as a pass. This specification plans a future revision and authorizes no source edits now.

## ADDED Requirements

### Requirement: AI examples within CIA [D01-01]

The deck SHALL place training-data leakage beside confidentiality, data poisoning beside integrity, and model denial of service and runaway cost beside availability. Each example SHALL identify the affected asset and property without replacing existing examples.

#### Scenario: Classify four AI failures

- **WHEN** the learner reviews the confidentiality, integrity and availability sections
- **THEN** each required AI example appears in its matching section with an explained effect; leakage assumptions are stated, and resource/cost exhaustion is tied to the ability to provide service.

### Requirement: Preserved baseline and limited scope [D01-02]

The revision SHALL preserve every concept, example, qualification, visual and practical in BASE-01, including all 47 ordered source slides, and synchronize additions with its companion. Unrelated corrections SHALL remain pending their numbered decisions.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-01 and the approved outline
- **THEN** every original slide ID has a preserved destination, all approved additions are identified, no original topic or practical disappears, and any semantic replacement has a dated author disposition; unresolved existing issues remain recorded rather than silently fixed
