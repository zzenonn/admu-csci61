# {{deck.title}}

## Purpose

{{deck.purpose}}

Content authority: the approved outline at {{series.outline_path}}. Shared standards apply. Tool choices belong in design.md.

Applicable author decisions: {{deck.decisions}}

## ADDED Requirements

### Requirement: Required teaching sequence [DNN-01]

The deck SHALL teach the following concepts, examples and qualifications at the depth needed for {{series.audience}}:

{{deck.sequence}}

#### Scenario: Follow the required explanation

- **WHEN** the audience encounters the relevant teaching sequence
- **THEN** the visible explanation and companion support this observable outcome: {{deck.acceptance_example}}.
- **AND** the source-to-slide mapping accounts for every required beat in its specified order.

### Requirement: Required visual evidence [DNN-02]

The deck SHALL display the following subjects and relationships with readable labels and accurate evidence types:

{{deck.visuals}}

#### Scenario: Inspect the required visuals

- **WHEN** the deck is rendered
- **THEN** every specified visual is present, its labels and relationships match the source brief, and required editable sources accompany it.

### Requirement: Practical outcome [DNN-03]

The practical SHALL support the following public-documentation-based procedure and observable outcome:

{{deck.practical}}

#### Scenario: Reproduce the practical

- **WHEN** the learner follows the delivered steps on the recorded environment
- **THEN** the specified result is observable and any reported measurement traces to actual execution.

For a deck without a practical, remove DNN-03 and its task/verification references before approval; record why in applicability. Split DNN-01 and DNN-02 into separately testable requirements for distinct topic groups; allocate new stable IDs and update tasks/verification rows. Do not leave these drafting instructions in an approved spec.
