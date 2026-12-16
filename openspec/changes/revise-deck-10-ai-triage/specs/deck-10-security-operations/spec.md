# AI-assisted incident decisions

## Purpose

Add a bounded assisted-triage example within existing incident handling while retaining human decisions and all operations coverage.

A10; sources BASE-09, OWASP-2025 and NIST-RMF; new number 10 follows the restructure map.

Baseline preservation uses content-pack/baseline-inventory.csv at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. Shared standards apply; pending legacy remediation cannot be treated as a pass. This specification plans a future revision and authorizes no source edits now.

## ADDED Requirements

### Requirement: Assisted triage and incident handling only [D10-01]

The deck SHALL show AI assisting triage and incident handling through an illustrative summary or recommendation checked by a person against source evidence. It SHALL make no unsupported performance or autonomous-action claim.

#### Scenario: Evaluate an assisted recommendation

- **WHEN** the learner reviews the addition beside old slides 14 and 16–18
- **THEN** the example distinguishes model suggestion, evidence check and human decision before response; uncertainty or an incorrect suggestion is handled through verification.

### Requirement: Preserved baseline and limited scope [D10-02]

The revision SHALL preserve every concept, example, qualification, visual and practical in BASE-09, including all 35 ordered source slides, and synchronize additions with its companion. Unrelated corrections SHALL remain pending their numbered decisions. New AI content SHALL exclude prompt/tool-call logging, AI telemetry, model monitoring and new logging infrastructure; existing general log management remains.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-09 and the approved outline
- **THEN** every original slide ID has a preserved destination, all approved additions are identified, no original topic or practical disappears, and any semantic replacement has a dated author disposition; the additions contain no prompt/tool-call logging, AI telemetry, model monitoring or new logging infrastructure, and existing general log management remains.
