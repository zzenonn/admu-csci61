# Curriculum structure

## Purpose

Keep eleven decks, nine lab identities and all teaching references consistent while inserting AI Security after Secure Software Implementation.

Decisions A01–A11 dated 2026-12-16; exact map: content-pack/restructure-map.md.

## ADDED Requirements

### Requirement: Eleven unique ordered decks [CS-01]

The series SHALL insert 06 AI Security after 05, retain 01–05, and map old 06/07/08/09/10 to new 07/08/09/10/11 without removing teaching content. Historical source identities SHALL remain traceable.

#### Scenario: Inspect the series inventory

- **WHEN** the restructured course inventory is reviewed
- **THEN** it has exactly eleven unique numbers 01–11; AI Security follows 05; Cryptography, Cryptography Hands-On, Network Security, Security Operations and Digital Forensics appear as 07–11; every old deck maps to exactly one descendant.

### Requirement: Lab identity and approved numbering [CS-02]

The series SHALL preserve Labs 01–08 by identity and add LAB-AI as the first lab tied to 05/06. Its display number and any existing lab renumbering SHALL follow a dated Q1 answer before files or references change.

#### Scenario: Review the lab schedule and paths

- **WHEN** the lab inventory is prepared for implementation
- **THEN** nine distinct lab identities are present; LAB-AI is first in the 05/06 block before its JWT practicals; the chosen exact number/path map matches Q1. With Q1 unanswered, LAB-AI has no assigned filename and all existing lab paths remain unchanged.

### Requirement: One exact reference migration [CS-03]

Deck, notes, screenshot and notebook paths and internal module references SHALL follow content-pack/restructure-map.md exactly once. Lab references SHALL use the selected Q1 map. Historical evidence SHALL retain its original identity.

#### Scenario: Inspect renamed content and indexes

- **WHEN** the future renames are complete
- **THEN** all mapped destinations exist, current indexes and relative links resolve, covers/metadata and speaker notes use correct module identities, old current links are absent, and code/data numbers remain unchanged unless explicitly mapped; archived baseline paths stay historical.

### Requirement: Prerequisites and handoffs [CS-04]

The outline SHALL preserve 03 threat modeling, 04 least privilege and 05 injection/input/output handling as prerequisites for 06. It SHALL connect 06 to 07/08 signatures and later 10/11 uses without removing existing topics or assigning unapproved assessment weights.

#### Scenario: Follow the course progression

- **WHEN** a reviewer follows the deck purposes and recaps in order
- **THEN** the 03→04→05→06 progression is explicit; 06 bridges to 07, 07 to 08, 08 to 09, 09 to 10 and 10 to 11; final 11 names an application task/resource; crypto overlap and timing stay under Q9/Q15.

### Requirement: Owned planning and later migration [CS-05]

Planning SHALL change only new planning artifacts. Future physical renames SHALL have a selected integration baseline and one owner, preserve source/data bytes except approved edits, and precede affected deck runs. Q3 SHALL govern timing relative to PRs #4/#5.

#### Scenario: Review the planning handoff

- **WHEN** this planning change is delivered
- **THEN** decks, notes, labs, notebooks and screenshots are unchanged; the map identifies owners, descending rename order, stale references and pending baseline timing; no production, render, judge or lab result is claimed.

### Requirement: Approved AI boundaries [CS-06]

AI additions SHALL remain confined to A01–A11. New 09 SHALL gain no AI content. New 10 SHALL add only assisted triage and incident handling, with no prompt or tool-call logging. Social engineering examples SHALL stay within existing 03 threat-agent/vector content.

#### Scenario: Audit additions by deck

- **WHEN** the proposed or implemented additions are compared with the dated decisions
- **THEN** 09 has identity/reference changes only; 10 contains no new AI logging or other AI operations topic; 03 has no new social engineering section; every AI addition has an A01–A11 authority and any proposed extra topic remains a question.
