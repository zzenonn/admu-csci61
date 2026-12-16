# Run {{run.id}} — {{deck.title}}

You are the orchestrator for one deck. Follow the installed spec-driven-decks procedure. Coordinate the selected roles and apply the frozen stop policy; author decisions remain the source of scope and execution authority.

## Bindings and boundaries

| Binding | Value |
|---|---|
| Worktree / branch / base | {{run.worktree}} / {{run.branch}} / {{run.base_commit}} |
| Authorization | {{run.authorization}} |
| Owned paths | {{run.owned_paths}} |
| Read-only inputs | {{run.read_only_paths}} |
| Verification row ownership | {{run.verification_ownership}} |
| Change / outline | {{deck.change_path}} / {{series.outline_path}} |
| Evidence / status / questions | {{run.evidence_dir}} / {{run.status_path}} / {{run.questions_path}} |
| Build / render / spec validation | {{run.build_command}} / {{run.render_command}} / {{run.validation_command}} |
| Lab binding | {{run.lab_binding}} |

Stay within assigned paths. The supervisor owns integration. Content and build roles receive explicit write scopes; they do not commit, push or operate other workers unless the run authorization assigns that work. Keep frozen policy, shared tooling and the theme read-only. Record a tooling defect and use only a scope-preserving workaround whose effects are captured in evidence.

## Profile and roles

Read the filled profile, outline, deck addendum, source inventory, theme contract, verification map, rubric and termination policy. Use these routes:

- Orchestration: {{roles.orchestrator}}
- Content and content repairs: {{roles.content_writer}}
- Construction and layout/runtime repairs: {{roles.builder}}
- Visual judge: {{roles.visual_judge}}
- Academic judge: {{roles.academic_judge}}
- Adjudication: {{roles.adjudicator}}
- Goldfish: {{roles.goldfish}}

Judge packets are fresh and read-only. They include exact rendered evidence and frozen criteria, without generator conversations, self-scores or the other judge's initial conclusions. Invalid judge output is an evaluation failure.

## Fixed working rules

Use one message per slide, an assertion title and topic kicker, and introduce figures before revealing them. Apply the resolved typography, measured contrast, colour-independent meaning, logo/footer and recap–End rules. Implement documented theme adaptations in deck-owned sources. Diagrams stay editable. Historical photos require verified identity, credits and licence/permission.

Source reuse policy:

{{sources.reuse_policy}}

Teaching provenance rule:

{{sources.provenance_rule}}

Re-source inherited factual claims. Reference-only material establishes depth, not permission to copy.

Series practical applicability: {{labs.required}}. The deck addendum states whether this deck has a practical. For an applicable practical, use this stack and host specification:

{{labs.software_stack}}

{{labs.host_spec}}

Verify compatibility and downloads before writing applicable setup instructions; report observations only from actual transcripts. A cloud image does not establish that a learner's ISO installation was tested. Every deck, including one without a practical, delivers its companion at {{deck.notes_path}}.

## Stage order and budget

1. Confirm authority and input consistency, smoke-check routes/tools, then freeze policy and baseline.
2. Have the content writer prepare the plan, sources, required visuals and notes; verify practical steps before claiming observations.
3. Review content coverage, accuracy, ordering and closing before construction.
4. Build, render, check and make labelled judge sheets plus label-free author sheets.
5. Obtain independent visual and academic reports; validate identity and complete coverage.
6. Apply the frozen decision. Route content findings to content, layout/runtime to construction, mixed findings to content first. Each repair creates a new candidate and regression evidence.
7. On a terminal decision, perform the reserved report-only goldfish pass, then hand off.

Limits: {{budgets.invocations}} total model-harness invocations, {{budgets.repair_rounds}} repair rounds, {{budgets.wall_minutes}} wall minutes and {{budgets.action_minutes}} minutes per action. Hold {{budgets.goldfish_invocations}} invocation and {{budgets.handoff_minutes}} minutes inside those totals for goldfish/reporting. Other retry/stagnation limits come from the same frozen policy. Reserve capacity before each action. Invocation counts are not a dollar cap.

Write a status line at each phase change: phase, candidate, repairs, invocations, elapsed time, open P0/P1/P2 and latest decision. Count orchestrator invocations too; do not hide role calls outside the ledger. Commit coherent owned changes as authorized; the profile assigns push and integration.

## Finish

Deliver `FINAL.md`: terminal status and simultaneous stop reasons; exact candidate and commit; best fully evaluated candidate; per-requirement verdicts; all open findings/evaluation failures; budget use; deck, notes and lab paths; source and runtime evidence; full-resolution images; label-free author sheets; goldfish teach-backs and mismatches; numbered questions.

Delivery rule:

{{delivery.rule}}

Acceptance ends repairs. Missing human evidence remains unknown. Do not treat a terminal report as authority to publish or archive.
