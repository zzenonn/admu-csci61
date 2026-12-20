# Security Operations

## Purpose

Rebuild operations with preserved monitoring, incident response, availability and change management, integrating assisted triage and handling only.

A10; sources BASE-09, OWASP-2025 and NIST-RMF; new number 10 follows the restructure map.

Baseline preservation uses content-pack/baseline-inventory.csv at a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e. Shared standards apply to the whole rebuilt deck; R03 includes legacy corrections and a complete slide-order companion. This specification plans a future rebuild from scratch and authorizes no teaching-file edits now. Source slide numbers identify coverage anchors, not fixed final positions.

## ADDED Requirements

### Requirement: Assisted triage and incident handling only [D10-01]

The deck SHALL show AI assisting triage and incident handling through an illustrative summary or recommendation checked by a person against source evidence. It SHALL make no unsupported performance or autonomous-action claim.

#### Scenario: Trace an assisted recommendation to a human decision

- **WHEN** the addition beside old slides 14 and 16–18 is reviewed
- **THEN** the example distinguishes model suggestion, evidence check and human decision before response; uncertainty or an incorrect suggestion is handled through verification.

### Requirement: Baseline concepts accounted for in the rebuild [D10-02]

The rebuild SHALL use BASE-09, including all 35 source slide identities, as source material under CP-01. Every concept, example, qualification, visual meaning and practical outcome SHALL be kept or have an explicit author-visible disposition. Removals and semantic replacements SHALL have recorded author approval. Approved additions SHALL be integrated into the relevant teaching sequence.

#### Scenario: Compare the rebuilt deck with its source

- **WHEN** the rebuilt deck and companion are compared with BASE-09 and the outline
- **THEN** every source item maps to stable candidate slide/state and companion destinations or a dated author-approved disposition; the coverage map records keeps, moves, corrections, additions and replacements, and missing required meaning blocks acceptance.
- **AND** factual corrections retain source evidence and explain the changed claim; splitting or combining source slides preserves every required concept and its prerequisites.
- **AND** existing general log management and Lab 06 RAID remain; new AI content is limited to assisted triage and handling, with no prompt/tool-call logging, AI telemetry, model monitoring or new logging infrastructure.

### Requirement: Rebuilt deck and complete companion meet shared standards [D10-03]

The deck SHALL be rebuilt from scratch to the shared design, accuracy, visual, runtime and review standards. Its lecture companion SHALL explain every slide in presentation order. The rebuild SHALL resolve meaningful titles for p27–p29 RAID visuals and a verified, dated NIST incident-response model within the approved scope.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles/kickers, editable visuals, numeric contrast, readable type and recap–End closing satisfy the shared standards, and inherited/new claims agree with sourced speaker and lecture notes.
- **AND** all required candidate scopes have fresh evidence; each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks. Run-close evaluation follows DR-03/DR-04 after the candidate loop.
