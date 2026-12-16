# Spec-driven decks

Build slide decks from an approved content specification, review the rendered result, and repair every clear finding within scope and a fixed budget, including P2s with P0/P1s. Each deck ships with editable sources, a lecture companion, and evidence showing what passed and what still needs review. Author questions cover decisions the loop cannot make.

Use this package for a course, a conference series, a workshop, or a single talk. It also supports rebuilding an existing deck: first identify what must be preserved and which source assets may be reused. A small wording correction can follow the author-review procedure without starting a full production run.

The package has two parts:

- **Shared standards and procedure:** the teaching, accessibility, evidence, and completion rules stay consistent across decks.
- **Content pack:** the audience, outline, sources, theme, models, lab environment, budgets, and delivery policy belong to the project.

```text
Author approves scope, sources, policy, budget, and execution
                         |
Freeze inputs → Write content + notes → Review content
                         |
                Build → Render → Check
                         |
            Fresh visual + academic judges
                         |
                Apply frozen stop policy
                 /                  \
       Targeted repair          Accept or stop
        within budget                 |
             |             Final P2 pass if accepted
             +──→ build               |
                              Report-only goldfish
                                      |
                              Author review + handoff
```

The [termination policy](templates/content-pack/termination-policy.yaml) defines the final P2 pass, its frozen allowance and deliverable selection. Residual P2 limits cover only author decisions or unavailable evidence. Mandatory failures block acceptance at every severity.

The goldfish pass is a fresh reader's account of the slides alone: a teach-back for each slide, the story told by the titles, and terms used before explanation. Its observations inform author review; they do not restart repairs or alter the frozen acceptance rules.

## Who does what

| Role | Responsibility |
|---|---|
| Author | Chooses scope and project policy, authorizes production, and supplies final human review. |
| Supervisor | Maintains the series plan, resolves questions with the author, assigns worktrees, integrates results, and delivers them. |
| Orchestrator | Freezes one run, routes work, tracks evidence and budget, and applies the stop policy. |
| Content writer | Writes explanations, assertion titles, notes, sources, and content repairs. |
| Builder | Implements the approved content in the selected theme and repairs layout or runtime defects. |
| Visual and academic judges | Review the exact candidate in separate fresh, read-only contexts. |

People or agents can fill these roles. Model and tool choices are profile values; independence comes from the evaluation context and permissions.

## Bootstrap into a deck repository

1. Read the target repository's instructions and inspect its existing slide, notes, and build conventions.
2. Copy this entire directory into the target's documented local skill location, preserving relative paths. If it has no skill convention, use a project documentation directory and link its `SKILL.md` from the existing agent instructions. Preserve unrelated instructions.
3. Follow [the content-pack guide](templates/content-pack/README.md). Fill the series profile, outline, and run inputs; instantiate the shared specs and one per-deck change. Map existing paths explicitly instead of relocating an established project.
4. Inventory sources and reuse permissions. Resolve the theme commit, type sizes, actual contrast pairs, lab needs, role routes, and bounded completion policy. Bind `budgets.final_p2_invocations` and `budgets.final_p2_minutes` in the policy and run brief; check that final-pass and handoff reserves fit within the totals. Complete the [theme contract](references/theme-contract.md): map each theme-dependent requirement to a real feature, a deck-side adaptation, or an explicit gap.
5. Give the author the concrete pilot scope and numbered unresolved questions. Existing explicit authorization counts; a bootstrap or planning request alone does not authorize deck production, judge runs, or servers.
6. After the author says go, follow [SKILL.md](SKILL.md). Start with one representative deck before expanding the series.

Example request:

> Read this package, bootstrap it into my deck repository, and prepare a content pack for a three-talk series. Use the existing theme and notes folders. Present the pilot scope and any numbered decisions before production.

## Package map

| Path | Use |
|---|---|
| [SKILL.md](SKILL.md) | Complete operating procedure and bootstrap sequence. |
| [templates/deck-standards/](templates/deck-standards/) | Six reusable OpenSpec-style capabilities with stable requirement IDs. |
| [templates/content-pack/](templates/content-pack/) | Profile, outline, change, briefs, review policy, and notes templates. |
| [references/](references/) | Contracts for execution, parallel work, revisions, labs, and recurring pitfalls. |
| [Theme contract](references/theme-contract.md) | Checked template features, limitations, and the mapping to replace when selecting another theme. |
| [Worked example](examples/csci273/README.md) | A filled profile and addendum, with a pointer to an existing loop harness. |

This is an instruction package. It includes no renderer, controller, scripts, or validators. A project can implement the [harness contract](references/loop-and-roles.md) with its own tools or a supervised manual process.

The template is an implementation input, not proof that a deck meets the standards. The checked template's default title bars need a contrast override, its repeated footer logo needs an explicit profile exception, and its checker can exit successfully while reporting defects. The theme contract records these gaps so a new series can keep the same requirements.

## Basis of the rules

[MIT Communication Lab guidance](https://mitcommlab.mit.edu/eecs/commkit/slideshow/) informs one-message slides, takeaway titles, figure introductions, readable type, and restrained branding. [WCAG contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [non-text contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) supply the numeric contrast thresholds adopted here.

Topic kickers, the recap–End pair, the provenance boundary, and cultural references as teaching anchors carry the originating author's decisions into this package. Fresh judges, frozen evidence, bounded repair, and the goldfish pass are this workflow's local conventions. Theme values and audience choices remain explicit content-pack decisions.
