# Visual evidence

## Purpose

Use visuals as explainable evidence. Keep diagrams editable and external assets attributable.

## ADDED Requirements

### Requirement: Editable conceptual diagrams [VE-01]

Required diagrams SHALL have editable sources and readable rendered counterparts preserving their nodes, relationships, labels and attribution. The profile selects - rect
- ellipse
- line
- text
- table
- code; the theme contract SHALL map those components to actual features or implementation gaps.

#### Scenario: Inspect a delivered diagram

- **WHEN** a reviewer compares its source and rendered view
- **THEN** both express the required semantics and the delivered source allows labels and relationships to be edited.

### Requirement: Authentic archival photos and attributable assets [VE-02]

Photographs offered as evidence of real people, events or artifacts SHALL be authentic archival photographs with verified subject, source, credit and licence or explicit reuse permission. Generated imagery SHALL never stand in for documentary evidence. If the required photograph cannot be authenticated or licensed, record the gap and seek an approved alternative; a labelled illustration SHALL remain an illustration.

#### Scenario: Trace a historical visual

- **WHEN** a photo or replacement illustration is reviewed
- **THEN** the caption identifies its actual subject and evidence type, its inventory row establishes permitted use, and any substituted subject has an approved disposition.

### Requirement: Cultural references as anchors [VE-03]

Cultural references SHALL support the deck's subject rather than become the topic. Artwork SHALL be labelled as artwork, used under documented permission, and subordinate to the verified facts and teaching explanation.

#### Scenario: Review a cultural anchor

- **WHEN** a slide uses a film, book or other cultural reference
- **THEN** the assertion title and explanation teach the intended subject, and no artwork is presented as an archival photograph.
