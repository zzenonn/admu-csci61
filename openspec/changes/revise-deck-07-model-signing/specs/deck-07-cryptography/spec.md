# Model signing in cryptography

## Purpose

Use a brief model-file example to clarify the existing digital-signature guarantees while preserving all crypto theory coverage.

A08; sources BASE-06 and OWASP-SUPPLY; new number 07 follows the restructure map.

Baseline preservation uses content-pack/baseline-inventory.csv at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. Shared standards apply; pending legacy remediation cannot be treated as a pass. This specification plans a future revision and authorizes no source edits now.

## ADDED Requirements

### Requirement: Brief model integrity and origin example [D07-01]

The signature sequence SHALL include a brief model-file signing/provenance example that explains integrity and origin relative to a trusted key. It SHALL state that a valid signature does not establish safe behavior or truthful output.

#### Scenario: Interpret a signed model artifact

- **WHEN** the learner reviews the example beside old slides 30–31
- **THEN** the learner explains the effect of changing signed bytes and the need for a trusted verification key, and distinguishes verified origin/integrity from model safety.

### Requirement: Preserved baseline and limited scope [D07-02]

The revision SHALL preserve every concept, example, qualification, visual and practical in BASE-06, including all 66 ordered source slides, and synchronize additions with its companion. Unrelated corrections SHALL remain pending their numbered decisions. The addition SHALL introduce no model lab and no removal of theory/hands-on overlap.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-06 and the approved outline
- **THEN** every original slide ID has a preserved destination, all approved additions are identified, no original topic or practical disappears, and any semantic replacement has a dated author disposition; the addition creates no model lab, and theory/hands-on overlap remains until Q9 authorizes a change.
