# Series restructure — {{run.id}}

This planning run updates the series contract and ownership map. Deck construction and lab execution need their own assigned runs.

## Decision and baseline

{{restructure.decision}}

Baseline: {{run.base_commit}}. Worktree/branch: {{run.worktree}} / {{run.branch}}.

## Old-to-new map

{{restructure.mapping}}

Include deck number, title, folder, capability, requirement prefix and removal disposition. Allocate a new identity for new content; retain an explicit old/new trace for renamed content.

## Ownership

{{restructure.ownership}}

Owned paths: {{run.owned_paths}}. Read-only paths: {{run.read_only_paths}}.

Verification rows: {{run.verification_ownership}}.

The planning writer updates only assigned shared outline, structure, standards and unowned deck changes. Active deck workers keep their own slides, notes, labs and changes. List required edits in those paths for their owner; the supervisor applies each renumbering once.

## Teaching connections

{{restructure.handoffs}}

Update prerequisites, recap bridges, shared examples, project connections and pacing. Keep indicative schedules labelled indicative. For upward renumbering, process highest old number first; use temporary names for collisions in other mappings. Scan content and identifiers, not only folder names. Preserve historical run evidence and archived snapshots.

## Verification and report

{{restructure.validation}}

Run {{run.validation_command}}. Check unique IDs, total deck count, all forward/back references and exact verification-row ownership. Resolve shared-file conflicts by owned rows, preserving unrelated rows and line endings. Give already-running deck owners the new cross-reference map before they write closing slides.

Write the planning report to {{run.evidence_dir}} with changed paths, old/new map, validation results, commits and follow-ups grouped by owner. Updated specs do not establish that previously built decks have been updated or reviewed.
