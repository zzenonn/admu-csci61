# Model signing in crypto practice

## Purpose

Relate the existing signature code to model-file integrity while preserving and executing the notebook, code examples and practical outcomes.

A08; sources BASE-07, NOTEBOOK-07 and OWASP-SUPPLY; new number 08 follows the restructure map.

Baseline preservation uses content-pack/baseline-inventory.csv at a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e with the R11 author removal of the seatwork slide and notebook cells in b4159d3 and the author's removal of the notebook ECB/CBC image exercise (zero-based cells 21–22) and student-directed notes wording in 16f73e2 (both 2026-12-20, on main). R12 applies DD-09: slides, speaker notes and companion ask nothing of students. Shared standards apply to the retained deck; R04 requires completed notes and recorded practical execution before acceptance. This specification plans a future revision and authorizes no source edits now.

## ADDED Requirements

### Requirement: Conceptual model-artifact interpretation [D08-01]

The existing signature slides 49–50 SHALL briefly relate signature verification to model artifacts and state its provenance limits. A conceptual analogy SHALL not be presented as an executed model verification experiment.

#### Scenario: Read the signature example and analogy

- **WHEN** sign-v and sign are reviewed with the added interpretation
- **THEN** the original signing/verification and changed-byte behavior remain, the model analogy is labelled conceptual unless separately evidenced, and no model download, training or new code exercise is required.

### Requirement: Preserved deck and complete companion [D08-02]

The revision SHALL retain BASE-07 and account for every concept, example, qualification, visual and practical in its 65 source slides under CP-01; the 66th, `seatwork`, was removed by the author (R11). It SHALL complete the lecture companion in slide order and integrate the approved AI additions. Verified corrections SHALL preserve learning outcomes and be recorded with source support and author-visible dispositions.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-07 and the approved outline
- **THEN** every source item has a retained destination or recorded author-approved disposition, and the complete companion agrees with the slides and practical evidence.
- **AND** the notebook, code demonstrations and practical learning outcomes are kept; execution may require source-backed corrections, which remain visible in the preservation diff. No seatwork or notebook exercise is restored (R11; 16f73e2 removed the notebook's image exercise, while `ecb-image` keeps its pre-rendered ECB/CBC images as a demonstration), and no model download, training, model-specific code exercise or other student deliverable is added; remaining baseline wording that directs students is rewritten under R12 (DD-09).

### Requirement: Recorded execution before acceptance [D08-03]

Before acceptance, the revision SHALL execute the full notebook and every demonstration end to end. The environment, inputs, procedure and actual outputs SHALL be retained under the package’s labs-and-notes evidence contract. Observed outputs SHALL agree with the slides, companion and applicable lab; missing required execution SHALL block acceptance.

#### Scenario: Verify the notebook and demonstrations

- **WHEN** the revised deck is evaluated for acceptance
- **THEN** a retained clean-kernel run covers the entire notebook and every slide/demo claim, including valid-signature and changed-byte cases; observed outputs or explicitly labelled variable fields match the slides and companion, and no failed or unrun required step is treated as passed.
- **AND** the evidence identifies exact versions, OS/architecture/resources, learner user and working directory, input hashes, literal steps, stdout/stderr or GUI observations, exit outcomes, timestamps and cleanup; a successful exit alone is insufficient.
- **AND** semantic or claim mismatches go to the content writer, runtime/setup failures go to the builder, and mixed findings go to content first; paired slide/notes repairs and affected execution are verified before acceptance.
