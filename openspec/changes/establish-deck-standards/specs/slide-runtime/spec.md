# Slide runtime

## Purpose

Establish that the delivered artifact renders and behaves as intended.

## ADDED Requirements

### Requirement: Reproducible artifact and complete evidence [RT-01]

Each deck SHALL open in the profile's presentation environment Proposed Bento Slides 1.3.2 shell, 1280×720 presentation canvas, Chromium via Playwright. Host, browser and Playwright versions remain unbound under Q13; no runtime executed., load required assets and fonts, and render all required slides and states. Evidence SHALL identify artifact hashes, theme/tool versions and stable slide/state IDs.

#### Scenario: Open the delivery artifact

- **WHEN** the artifact is rendered in the recorded environment
- **THEN** validation, asset/font checks, browser errors and a screenshot manifest cover ordinary, backup, hidden and progressive states that the content plan requires.
- **AND** screenshots identify the delivered artifact, rather than an earlier build with similar content.

### Requirement: Text fit and explicit check outcomes [RT-02]

Required text and graphics SHALL remain visible within intended bounds at approved sizes, including code, table cells, labels and captions.

#### Scenario: Inspect bounds and findings

- **WHEN** every slide/state is checked and visually reviewed
- **THEN** no required content clips, overlaps illegibly or runs outside its intended bounds; blocking findings produce `FAIL`, even when the underlying tool exits zero.

#### Scenario: Handle incomplete checks

- **WHEN** required evidence is missing or evaluation cannot finish
- **THEN** the affected artifact status remains `UNKNOWN`, the report names the failure and recovery owner, and acceptance remains unavailable.
- **AND** automated check adapters return a failing process status for blocking defects or incomplete execution.

The following requirements also apply to every applicable instance of this scenario:

Footer clearance SHALL follow Native ft-rule at y=652; teaching content ends above y=652. Preserve page/total tokens, ft-page at (64,666), DISCS logo at (980,660), and department identity at (1016,662). Identity-only text uses the listed 16px/12px exceptions.. Intentional decorative bleed or overlap SHALL have a scoped disposition that preserves required information.

The checks below SHALL produce attributable `PASS`, `FAIL` or `UNKNOWN` outcomes. Successful tool exit alone SHALL never establish acceptance. Tool limitations SHALL have assigned supplemental verification.

Parse check.py validation findings, slide/screenshot counts, loaded fonts and browser errors. Add all-element and footer geometry, actual contrast, glyph review, presenter navigation and state coverage. Record PASS/FAIL/UNKNOWN; a zero raw checker exit is insufficient.

### Requirement: Verify navigation and instructional states [RT-03]

Required navigation, interactions and instructional motion SHALL have execution evidence covering their relevant states, transitions and return paths. Static presentation SHALL remain valid where no interaction is required.

#### Scenario: Exercise a required interaction

- **WHEN** motion or interaction teaches a required relationship
- **THEN** its action trace, before/after frames and observed outcomes show correct execution and readable content; an editor screenshot alone is insufficient.
