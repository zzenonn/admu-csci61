# Content accuracy

## Purpose

Keep factual claims, examples and practical evidence trustworthy.

## ADDED Requirements

### Requirement: Verified and dated claims [CA-01]

Claims SHALL be checked against authoritative sources at production time. Rankings, specifications, versions and historical comparisons SHALL state their applicable date or version and retain a verification record supporting the exact claim. Historical observations SHALL remain distinguished from present practice.

#### Scenario: Trace a factual claim

- **WHEN** a reviewer selects a dated or technical claim
- **THEN** its source record identifies supporting evidence, the applicable date/version and when it was checked; inherited claims receive the same verification as new claims.
- **AND** unsupported absolutes and uncertain identifications remain findings.

### Requirement: Honest evidence labels [CA-02]

Theoretical, illustrative and measured results SHALL be labelled distinctly. Measurements and observed command output SHALL trace to actual runs on the recorded environment. A demonstration SHALL not be represented as a learner's measurement or an unrun service as tested.

#### Scenario: Inspect a result

- **WHEN** a chart, screenshot, output excerpt or performance claim is reviewed
- **THEN** its evidence type is explicit and any claimed observation maps to a transcript with inputs, environment and result.

### Requirement: Correct explanations and companion notes [CA-03]

Teaching material SHALL use correct terminology and enough depth for {{series.audience}} with prerequisites {{series.prerequisites}}. Each deck SHALL have a lecture companion in slide order, including explanations, sources, limitations and verified practical steps where applicable. Plain, positive, role-neutral prose SHALL follow {{series.locale}} and {{series.spelling}}.

#### Scenario: Review the learning sequence

- **WHEN** the academic judge reviews slides, speaker notes and the lecture companion together
- **THEN** they agree, prerequisites precede dependent explanations, and examples and caveats support the outline's learning purpose.

### Requirement: Keep production provenance out of teaching prose [CA-04]

Titles, bodies, captions, speaker notes and lecture notes SHALL explain the subject without production-history wording. Source lineage and reuse authorization SHALL live in source records or metadata; useful citations, scholarly attribution and legally required credits SHALL remain available to the audience. Apply the resolved provenance rule:

{{sources.provenance_rule}}

#### Scenario: Review wording and attribution

- **WHEN** audience-facing text and source records are inspected
- **THEN** teaching text contains no references to the old deck or production process, while factual citations and required credits remain intact and lineage remains traceable.
