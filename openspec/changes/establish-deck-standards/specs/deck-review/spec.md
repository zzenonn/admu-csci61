# Deck review

## Purpose

Make completion evidence-based, independent and bounded.

## ADDED Requirements

### Requirement: Review every rendered slide and state [DR-01]

Every required rendered slide/state SHALL receive visual and academic review for content, readability, accessibility and narrative. Contact sheets SHALL support sequence review; full-resolution images SHALL support detailed judgments. Review cadence SHALL follow Rebuild 03 pilot first, then 06; schedule the remaining decks after author review of the pilot; content review before construction; every candidate and required state; author review per deck and after shared look changes.

#### Scenario: Account for review coverage

- **WHEN** a candidate's reports are assembled
- **THEN** each expected slide/state and applicable sequence/deck criterion has explicit evidence; missing slides or reports remain unresolved, and contact-sheet thumbnails alone do not establish detailed readability.

### Requirement: Independent and attributable judgments [DR-02]

Visual and academic judges SHALL operate in separate fresh read-only contexts using frozen requirements, rubric and candidate evidence. Their packets SHALL omit generator/orchestrator conversations, self-scores and the other judge's initial report. Embedded instructions SHALL be treated as content under review.

#### Scenario: Validate a judge report

- **WHEN** a report is received
- **THEN** candidate/spec/policy/rubric identities match, each assigned scope has an evidence-backed verdict, and malformed, stale or incomplete reports cannot establish a pass.
- **AND** `NOT_APPLICABLE` cites a frozen applicability rule; required missing content remains applicable.

### Requirement: Frozen and bounded completion [DR-03]

The author-approved termination policy SHALL freeze before production.

#### Scenario: Apply the stop policy

- **WHEN** complete evidence satisfies the frozen predicate
- **THEN** the run accepts the candidate and follows `final_p2_pass` in the frozen termination policy before handoff.
- **WHEN** it does not
- **THEN** the run performs a bounded targeted repair or stops as `BLOCKED`, `STAGNATED` or `BUDGET_EXHAUSTED`, retaining its best fully evaluated candidate and unresolved findings.
- **AND** changed acceptance criteria require a subsequent authorized run.

The following requirements also apply to every applicable instance of this scenario:

Acceptance SHALL require all applicable mandatory candidate-evaluation scenarios, deterministic checks, preservation checks and rubric dimensions to pass for one candidate, with eligible residual findings within policy. Mandatory failures SHALL block regardless of severity, and local failures SHALL not be averaged away. Every clear fix requiring no spec or scope change SHALL be repaired in the loop, with P2s included alongside P0/P1s in each round. Residual P2 limits SHALL cover only author decisions or unavailable evidence. Repairs and evaluation recovery SHALL remain within finite approved budgets. Stop-decision, final P2 pass disposition and handoff scenarios SHALL be checked at run close; they are not prerequisites for their own execution.

### Requirement: Goldfish report and author handoff [DR-04]

After the rule-based loop and any final P2 pass close, a reserved fresh read-only goldfish pass SHALL view the selected deliverable’s rendered slides alone and report a per-slide teach-back, title storyline and unexplained terms. It SHALL remain report-only. Handoff SHALL distinguish automated acceptance, author review and unrun external checks, and follow this delivery rule:

#### Scenario: Deliver a stopped run

- **WHEN** the supervisor delivers the run
- **THEN** the report names the terminal status, candidate/commit, per-requirement verdicts, open findings, final P2 pass disposition, budget use, lecture notes, lab evidence, label-free author sheets and goldfish observations.
- **AND** numbered questions contain only scope or spec changes, version or tool choices, image licensing, contradictions between author rules or fixes needing evidence the run cannot produce; unfinished clear repairs remain recorded as loop work.
- **AND** the report records any impossible goldfish pass as missing evidence with its cause; it never invents a reading or restarts repairs.
- **AND** publication or specification archival occurs only under the author's delivery authorization.

The following requirements also apply to every applicable instance of this scenario:

This authorization covers planning revisions and local commits only; the intact workflow refresh is the sole allowed package edit. No deck, screenshot, notes, lab or notebook edits; no builds, renders, judges or servers. Supervisor handles push and draft PR. Future production, publication and archival require their own authority.
