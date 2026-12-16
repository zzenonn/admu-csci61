# CSCI 61 AI security planning summary

Prepared 2026-12-16 on `spec/ai-security-curriculum`, from the ten-deck baseline `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`.

The plan adds 06 AI Security and an attack-then-harden prompt-injection lab. It preserves the existing course, shifts old 06–10 to 07–11, and places the approved short AI additions in the relevant decks. Network Security gains no AI content. Security Operations gains assisted triage and incident handling only.

There are twelve OpenSpec changes: shared standards, the restructure, the new deck/lab, and nine existing-deck revisions. The two crypto decks have separate revisions. Together they contain 17 specs, 66 requirements and 67 testable scenarios. All 131 implementation tasks remain unchecked.

The repository had no agent instructions. The package was copied intact to `.agents/skills/spec-driven-decks/`, and the new one-paragraph `AGENTS.md` selects it. All 35 copied files match the read-only reference. This is the skill-location choice for the draft PR summary. Local OpenSpec was initialized without AI-tool integrations.

File list:

| Files | Contents |
|---|---|
| `AGENTS.md`, `.agents/skills/spec-driven-decks/**` | Selector and intact reusable package |
| `content-pack/deck-series.yaml`, `outline.md` | Course profile, eleven dated decisions, all eleven purposes, sources, handoffs and labs |
| `content-pack/restructure-map.md`, `baseline-inventory.csv` | Exact future deck/lab/path/reference maps and preserved source identities |
| `content-pack/decks/06-ai-security.md` | New deck sequence, visuals, risk list and lab contract |
| `content-pack/theme-contract.md`, `source-verification.md` | Checked template features, numeric contrast, checker limits and authoritative source records |
| `content-pack/questions.md` | Eighteen numbered decisions with answer fields |
| `content-pack/runs/ai-security-planning/{run-inputs.yaml,run-brief.md,restructure-brief.md,lecture-notes-scaffold.md}` | Planning bindings and future companion requirements |
| `openspec/config.yaml`, `openspec/specs/.gitkeep`, `openspec/changes/archive/.gitkeep` | Minimal local setup; no accepted or archived specs |
| `openspec/changes/establish-deck-standards/` | Design, accuracy, preservation, visual-evidence, runtime and review specs |
| `openspec/changes/restructure-ai-security-curriculum/` | Curriculum spec and design with full rename/internal-reference maps |
| `openspec/changes/add-deck-06-ai-security/` | New deck and lab specification |
| `openspec/changes/revise-deck-01-ai-cia/`, `revise-deck-02-ai-governance/`, `revise-deck-03-ai-threat-modeling/` | Scoped additions to 01–03 |
| `openspec/changes/revise-deck-04-ai-secure-design/`, `revise-deck-05-ai-secure-software/` | Scoped additions to 04–05 |
| `openspec/changes/revise-deck-07-model-signing/`, `revise-deck-08-model-signing/` | Brief signing/provenance additions to both crypto decks |
| `openspec/changes/revise-deck-10-ai-triage/`, `revise-deck-11-ai-evidence/` | Operations and forensics additions |
| `orchestration/verification-map.csv`, `verification-scopes.yaml` | 327 scenario assignments, including all 490 baseline slide IDs and required new teaching units |
| `orchestration/source-asset-inventory.csv` | 87 source/asset occurrences with permission and evidence status |
| `orchestration/termination-policy.yaml`, `judge-rubric.md` | Proposed budgets, acceptance rules and future review criteria |
| `content-pack/PLANNING-SUMMARY.md` | This handoff and draft PR summary |

Every change directory contains `.openspec.yaml`, `proposal.md`, `design.md`, `tasks.md` and its `specs/*/spec.md` files.

Validation: OpenSpec 2.4.1, `openspec validate --all --strict` — **12 passed, 0 failed**. YAML/CSV parsing, requirement/scenario coverage, unique verification assignments, numeric contrast calculations, exact map consistency and all 43 baseline file/directory hash records were checked. All new files were reread. Existing decks, screenshots, notes, labs and notebook remain unchanged. No slides were built, nothing was rendered, and no lab, judge or server was run. Planning validation does not establish deck acceptance.

There are **18 open questions**. They cover lab numbering and model/cost, PR #4/#5 timing, the reported cover/title issues, incomplete companions, crypto overlap, a broken lab index link, source editions, theme/calibration choices, routes, budgets, pacing, inherited claim corrections, standards adoption and asset permissions. ISO source access returned 403 and EUR-Lex returned empty responses; their missing details remain explicitly unverified. Role routes are placeholders and budgets are proposals.

The proposed production pilot is deck 06 with LAB-AI. Its dependent choices remain pending. All work here is committed locally; push and draft PR creation remain with the supervisor.

Workflow refresh: upstream `5e51a4d` is copied intact. Its clear-fix repair rules, paired notes corrections, neighbouring-claim checks, severity calibration and defect deduplication are applied to shared content-preservation/deck-review specs, all change designs/tasks, briefs, addendum, rubric and verification rows. The profile and policy now use the v2 final P2 pass structure and reserve six invocations/ten minutes plus one invocation/five minutes for handoff within the totals. Run inputs map author decisions to the question register. Curriculum decisions from the revised brief are the next planning update.
