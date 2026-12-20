# Curriculum structure

## Purpose

Keep eleven decks, eight existing lab identities and all teaching references consistent while inserting AI Security after Secure Software Implementation.

Decisions A01 and A03–A11 with R01–R05 (2026-12-16), refined by R06–R17 (2026-12-20), authority course author; exact map: content-pack/restructure-map.md. R17 restructures the two crypto decks into 07 Classical and Symmetric Cryptography and 08 Asymmetric Cryptography and Cryptographic Implementation, both rebuilt from both old crypto decks through content-pack/decks/07-08-coverage-map.md.

## ADDED Requirements

### Requirement: Eleven unique ordered decks [CS-01]

The series SHALL insert 06 AI Security after 05, retain 01–05, map old 08/09/10 to new 09/10/11, and map old 06/07 jointly to new 07/08 through the R17 coverage map, with every baseline concept kept or explicitly disposed under CP-01. Historical source identities SHALL remain traceable.

#### Scenario: Inspect the series inventory

- **WHEN** the restructured course inventory is reviewed
- **THEN** it has exactly eleven unique numbers 01–11; AI Security follows 05; Classical and Symmetric Cryptography, Asymmetric Cryptography and Cryptographic Implementation, Network Security, Security Operations and Digital Forensics appear as 07–11; old 08–10 each map to exactly one descendant, and every slide and notebook cell of old 06/07 has one disposition in the coverage map.

### Requirement: Existing lab identities and paths [CS-02]

The series SHALL retain Labs 01–08, their current numbers, paths and learning outcomes. Deck 06 SHALL be lecture-only. The 07 and 08 demonstration notebooks and the 11 demos/Lab 08 SHALL receive the execution evidence their specifications require before acceptance.

#### Scenario: Review the lab schedule and paths

- **WHEN** the inventory is prepared for implementation
- **THEN** it contains exactly eight existing lab identities at their original paths; the 06 content plan has no practical dependency, and the 07, 08 and 11 acceptance plans include their mandatory recorded execution.

### Requirement: One exact reference migration [CS-03]

Deck, notes, screenshot and notebook paths and internal module references SHALL follow content-pack/restructure-map.md exactly once. Lab references SHALL retain Lab 01–08 identities and paths. Historical evidence SHALL retain its original identity.

#### Scenario: Inspect renamed content and indexes

- **WHEN** the future renames are complete
- **THEN** all mapped destinations exist, current indexes and relative links resolve, covers/metadata and speaker notes use correct module identities, old current links are absent, and code/data numbers remain unchanged unless explicitly mapped; archived baseline paths stay historical.

### Requirement: Prerequisites and handoffs [CS-04]

The outline SHALL preserve 03 threat modeling, 04 least privilege and 05 injection/input/output handling as prerequisites for 06. It SHALL connect 06 to 07 integrity and 08 signatures and later 10/11 uses with explicit CP-01 dispositions and without assigning unapproved assessment weights.

#### Scenario: Follow the course progression

- **WHEN** a reviewer follows the deck purposes and recaps in order
- **THEN** the 03→04→05→06 progression is explicit; 06 bridges to 07, 07 to 08, 08 to 09, 09 to 10 and 10 to 11; final 11 names Lab 08 and a further resource without assigning students a task (DD-09); 07 and 08 each integrate theory and code, and 07's recap bridges to 08 through key distribution (R17); class-time pacing remains Q15b.
- **AND** 04's conceptual federation links forward to 05 JWT; 06's retrieval/tool and layered-defence sections apply 04's general design principles; 08 key exchange/certificates feed 09's TLS 1.3/channel comparison, 09 recalls 04 defence in depth, and 09 hands network/edge controls and alerts to 10 monitoring/triage/response (R18).

### Requirement: Owned planning and later migration [CS-05]

This revision SHALL change only authorized planning artifacts; the completed package refresh SHALL remain read-only. Future physical renames SHALL have a selected integration baseline and one owner, preserve source/data bytes except approved edits, and precede affected deck runs. The selected source baseline SHALL be integrated main at a747b8a after PRs #4/#5/#7.

#### Scenario: Review the planning handoff

- **WHEN** this planning change is delivered
- **THEN** decks, notes, labs, notebooks and screenshots are unchanged; the map identifies owners, descending rename order, stale references and the selected integrated baseline and verified hashes; no production, render, judge or lab result is claimed.

### Requirement: Approved AI boundaries [CS-06]

AI additions SHALL follow A01 and A03–A11 with R01–R10. Deck 04 SHALL have no AI content; its four former applications SHALL appear in 06 B04/B06. New 09 SHALL gain no AI content. New 10 SHALL add only assisted triage and incident handling, with no prompt or tool-call logging. Social engineering examples SHALL stay within existing 03 threat-agent/vector content.

#### Scenario: Audit additions by deck

- **WHEN** the proposed or implemented additions are compared with the dated decisions
- **THEN** 09 follows R18’s security story with all 65 source dispositions and no AI content; 10 contains no new AI logging or other AI operations topic; 03 has no new social engineering section; every AI addition has an active dated authority and any proposed extra topic remains a question.
- **AND** 04 teaches general design and operational IAM without AI examples; 06 integrates agent least privilege, untrusted model output/context and human approval in B04/B06 with a backward reference to 04.

### Requirement: Explicit deck modes and companions [CS-07]

Decks 01–05 and 07–10 SHALL be rebuilt from scratch to shared standards using the baseline as source material under CP-01; R17 makes 08 a rebuild. Deck 11 SHALL be kept and revised with recorded execution before acceptance. Every rebuild SHALL produce its slide-order companion, and the revise-only deck SHALL complete its companion in its revision.

#### Scenario: Inspect production scope by deck

- **WHEN** the per-deck changes and ownership map are reviewed
- **THEN** nine rebuild changes, one revision change and one new lecture-deck change cover all eleven identities; covers, placeholder titles, inherited claims and standards adoption belong to their rebuild owners; all companions are assigned to their deck changes; 07 and 08 share one coverage map.

### Requirement: Pilot before the remaining schedule [CS-08]

The production sequence SHALL produce 01, 02 and 03 as the first released batch, one deck at a time, and 06 AI Security next. The remaining decks SHALL be scheduled after the course author reviews 01–03. R16 (2026-12-20, course author) supersedes the earlier 03-only pilot. Class-time allocations SHALL remain explicit open decisions under Q15b until supplied.

#### Scenario: Review the pilot handoff and schedule

- **WHEN** production is scheduled
- **THEN** the first deliverables are the complete 01, 02 and 03 rebuilds and companions with preservation/review evidence, 06 follows, and the remaining schedule records the author's review of 01–03; no invented class hours or silent content cuts fill the pacing gap.
