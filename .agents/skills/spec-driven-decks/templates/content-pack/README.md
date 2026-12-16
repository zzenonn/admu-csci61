# Fill a content pack

The profile supplies series policy. The outline supplies teaching scope. Each run adds execution bindings and one deck's inputs. These templates describe a contract; no file here runs a build or installs an OpenSpec extension.

## Copy destinations

| Template | Destination in a new deck repository |
|---|---|
| `deck-series.yaml`, `outline.md` | `content-pack/` |
| `run-inputs.yaml`, `run-brief.md`, `deck-addendum.md` | `content-pack/runs/<run-id>/` |
| `revision-addendum.md` or `restructure-brief.md` | The corresponding new run directory, when needed |
| `change/` | `openspec/changes/add-deck-NN-<slug>/`; rename the capability folder too |
| Sibling `deck-standards/*/spec.md` | `openspec/changes/establish-deck-standards/specs/<capability>/spec.md` |
| `verification-map.csv`, `termination-policy.yaml`, `judge-rubric.md`, `source-asset-inventory.csv` | `orchestration/` |
| `lecture-notes/README.md` | The deck's notes folder |
| Package `references/theme-contract.md` | `content-pack/theme-contract.md`, adapted to the chosen pin |

Existing repository paths take precedence: put the actual paths in the run inputs. If OpenSpec is used, create any required change metadata through the project's normal workflow. The templates are delta artifacts, not a complete initialized OpenSpec project.

## Resolve values in order

1. Fill `deck-series.yaml`. A token such as `{{series.audience}}` names the exact field to replace with a real value. Comments state expected types. Replace a whole-value token with a YAML list, map, boolean or number where specified; do not leave a string that merely describes that type.
2. Fill `run-inputs.yaml`. `run`, `deck`, `outline`, `revision`, `restructure` and `notes` are its namespaces. These plus the profile namespaces are the complete token dictionary. Mark unused mode fields `not applicable: <reason>`; use `[]` for an empty list. Missing production authorization remains explicit and prevents launch.
3. Resolve the other templates from those two records. In prose, expand maps/lists as readable tables or lists; summarize table-cell values inline or move long values below the table. In YAML, insert native values with correct indentation and quoting. In CSV, quote cells containing commas, quotes or newlines. There is no implicit shell or template-engine evaluation.
4. Rename the `deck-NN-slug` capability folder and each `DNN-` requirement prefix to the selected deck number, for example `deck-03-topic` and `D03-`. Repeat the topic and visual requirement skeletons for the actual scope, assigning new stable IDs. Replace scaffolding instructions with finished content. Fill all outline rows and lecture explanations.
5. Preserve native renderer tokens. Bento's `{{page}}` and `{{pages}}` are runtime fields, not profile keys. Dotted tokens belong to this content pack. Inventory any other native tokens explicitly; an unresolved dotted token is always an incomplete input.
6. Check the selected theme against its real source and generated template. Every layout, component, size, colour, footer, logo and check must map to a feature or an owned adaptation/gap. A different theme needs a new mapping. A required unresolved gap blocks acceptance.
7. Expand verification rows to every scenario and actual scope. Complete inventory dispositions, judge anchors and termination policy. Bind `budgets.final_p2_invocations` and `budgets.final_p2_minutes` into the policy and run brief. Copying the example rows does not establish coverage.
8. Reread the instantiated files together. Confirm one baseline, consistent paths and IDs, numeric contrast, bounded budgets, evidence ownership and source permissions. Check that the final P2 and goldfish/reporting reserves fit inside the invocation and wall-time totals. Obtain only outstanding decisions and execution authorization; retain prior explicit authorization.

For a series without software practicals, set `labs.required: false`, `labs.software_stack: []`, and a host-spec map recording non-applicability and its reason. Mark the deck's practical, lab path and lab binding accordingly. Remove DNN-03 and its task/verification references before approval; retain CA-03 and the lecture companion. In the resolved brief, replace the conditional stack/host section with the recorded no-practical disposition. Optional archival photos and cultural references likewise need explicit applicability, not invented content to fill a section.

The profile's numeric budgets and residual P2 limits are proposed local defaults. `review.max_p2_per_deck` and `review.max_p2_per_slide` cover only P2s requiring author decisions or unavailable evidence. Clear fixes remain loop work, and mandatory failures always block. The final pass is defined once in `termination-policy.yaml` under `final_p2_pass`; its profile allowances are reserved within the total budget. Approve or replace the operating values before freezing; they are neither research-derived limits nor native OpenSpec settings. Role values may name people, models or project adapters. A route change cannot remove independent judgment.

## Content and source records

The outline identifies each deck's purpose, prerequisites, required concepts, visuals, practical and handoff. The content plan expands that into slide/state IDs, beat IDs, kind, kicker, assertion title, visible text, visual intent, notes, sources/assets, requirement IDs and intended takeaway. Keep one canonical plan and regenerate or edit any readable export together with it.

The source inventory records occurrences, not just unique files: one image used twice has two uses with the same hash. Separate reusable sources from references supplied only to indicate depth. Track planned inclusion separately from confirmed inclusion and retain author-approved removals. Use public factual/credit links in delivery material; keep credentials and operational resource IDs outside the content pack.

For each verification row, all listed verifiers must supply evidence. Expand broad scopes into stable object IDs before freezing. `blocking=yes` means a failure or unknown result prevents acceptance. A required human review remains unknown until the author supplies it. Mark run-close scenarios in applicability: applying the stop policy, recording the final P2 pass disposition and producing the goldfish/handoff report occur after candidate evaluation, so they are checked at run close rather than required as inputs to their own decision.

## Numbered questions

Use `QUESTIONS-mNN.md` for each deck, or map the repository's existing equivalent to `run.questions_path`. Register only scope or spec changes, version or tool choices, image licensing, contradictions between author rules, and fixes needing evidence the run cannot produce. For each `Q1`, `Q2`, … record: decision needed; why it matters; options; recommendation and basis; affected IDs; `[Answer]:`; answer date and authority. Copy a clear answer from the conversation into the register. Continue work independent of an unanswered question.

Repair clear factual, wording, slide/notes and layout findings in the loop at every severity, with P2s included in each repair round. Request available evidence from its verifier first. Unfinished clear fixes remain in the findings ledger and final report with their owner and stopping bound; the question register contains author decisions.

For a working filled profile and addendum, see [the course example](../../examples/csci273/README.md). Its values are examples, not defaults for a new series.
