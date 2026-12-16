# Secure System Design

## Purpose

Rebuild secure system design with preserved principles, controls and models, integrating agent privileges, approval and output/context trust boundaries.

A06; sources BASE-04, OWASP-INJECTION, OWASP-OUTPUT, OWASP-2025.

Baseline preservation uses content-pack/baseline-inventory.csv at a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e. Shared standards apply to the whole rebuilt deck; R03 includes legacy corrections and a complete slide-order companion. This specification plans a future rebuild from scratch and authorizes no teaching-file edits now. Source slide numbers identify coverage anchors, not fixed final positions.

## ADDED Requirements

### Requirement: Agent privilege and action approval [D04-01]

The deck SHALL apply least privilege to agent tools and require human approval before risky actions. An explanation SHALL distinguish model-proposed actions from application authorization and execution.

#### Scenario: Compare permitted and risky actions

- **WHEN** the learner reviews the least-privilege and approval example
- **THEN** the agent has only the tools/data needed for its task; a risky action cannot proceed with approval absent or denied; a model-generated approval claim does not satisfy the control.

### Requirement: Output and context trust zones [D04-02]

The deck SHALL treat model output as untrusted under zero trust and place user/retrieved context in an untrusted zone. The diagram SHALL show validation or policy enforcement before crossing into trusted effects.

#### Scenario: Follow a trust boundary

- **WHEN** the learner reviews the output/context example beside existing zero-trust and zone material
- **THEN** the model, untrusted context, application enforcement and tool/data effects are distinct; labels explain why neither a fluent output nor a retrieved document grants authority.

### Requirement: Baseline concepts accounted for in the rebuild [D04-03]

The rebuild SHALL use BASE-04, including all 57 source slide identities, as source material under CP-01. Every concept, example, qualification, visual meaning and practical outcome SHALL be kept or have an explicit author-visible disposition. Removals and semantic replacements SHALL have recorded author approval. Approved additions SHALL be integrated into the relevant teaching sequence.

#### Scenario: Compare the rebuilt deck with its source

- **WHEN** the rebuilt deck and companion are compared with BASE-04 and the outline
- **THEN** every source item maps to stable candidate slide/state and companion destinations or a dated author-approved disposition; the coverage map records keeps, moves, corrections, additions and replacements, and missing required meaning blocks acceptance.
- **AND** factual corrections retain source evidence and explain the changed claim; splitting or combining source slides preserves every required concept and its prerequisites.

### Requirement: Rebuilt deck and complete companion meet shared standards [D04-04]

The deck SHALL be rebuilt from scratch to the shared design, accuracy, visual, runtime and review standards. Its lecture companion SHALL explain every slide in presentation order. The rebuild SHALL resolve editable trust/control diagrams and verified design explanations within the approved scope.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles/kickers, editable visuals, numeric contrast, readable type and recap–End closing satisfy the shared standards, and inherited/new claims agree with sourced speaker and lecture notes.
- **AND** all required candidate scopes have fresh evidence; each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks. Run-close evaluation follows DR-03/DR-04 after the candidate loop.
