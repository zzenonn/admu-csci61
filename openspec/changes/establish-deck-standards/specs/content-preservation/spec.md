# Content preservation

## Purpose

Preserve the approved teaching scope through construction and repair.

## ADDED Requirements

### Requirement: Account for the approved baseline [CP-01]

Every required concept, example, qualification, visual and practical SHALL map from the approved outline to slide/state, notes or lab evidence. Each removal or replacement SHALL have an author-approved disposition. Added slides and faithful diagram redraws SHALL retain meaning and attribution.

#### Scenario: Compare a candidate with its baseline

- **WHEN** an initial or repaired candidate is reviewed
- **THEN** the coverage map accounts for every baseline item at its required destination and a preservation diff identifies additions, semantic changes, removals and replacements.
- **AND** missing mandatory material blocks acceptance even when it has no rendered slide.
- **AND** a rebuild accounts for every baseline concept through an explicit author-visible keep, move, correction or approved removal/replacement record; source slide counts do not require the converted layout or a fixed new slide count.

### Requirement: Classify sources before reuse [CP-02]

Supplied material SHALL be classified as reusable source, depth reference or background evidence under the resolved reuse policy below. The inventory SHALL record identity, location, hash, subject evidence, credit/licence, permission, required destination and disposition. Depth references SHALL inform depth without copying their wording, sequence, slides or assets.

#### Scenario: Select a source asset

- **WHEN** material is selected for a content plan
- **THEN** its classification permits the planned use, its subject is verified, and planned reuse remains distinct from confirmed inclusion.
- **AND** the assigned verifier investigates an unknown subject; evidence the run cannot produce or an unresolved licensing/reuse decision becomes a numbered author question.

The following requirements also apply to every applicable instance of this scenario:

Existing CSCI 61 decks and labs are baseline sources to preserve, with author-owned text reusable for rebuild or revision. Under Q18/R16 (2026-12-20, course author), no image or embedded asset from the old decks is reused: every diagram is reconstructed natively as editable Bento shapes, flow diagrams especially, and other old images are not used. The DISCS footer logo is the only retained theme image. Authoritative external documents are depth references: paraphrase with citations, without copying their slides, sequence or artwork. The installed CSCI 273 example is background workflow evidence only and supplies no course content or model routes.

### Requirement: Preserve sequence and earlier passes [CP-03]

Ordered beats SHALL retain their identity and relative order when split into slides or progressive states. Repairs SHALL preserve required content and previously satisfied requirements. Reused evidence SHALL have verified content, environment, specification, rubric and dependency identity, with an explicit binding to the new candidate.

#### Scenario: Review a repair

- **WHEN** a candidate changes
- **THEN** all deterministic checks run again and fresh review covers changed slides, affected sequences and deck-level coherence; any reused evidence names its unchanged scope and dependencies.
- **AND** slide/notes disagreements are corrected together, and neighbouring slides are checked for the same claim and included in the affected scope where needed.
