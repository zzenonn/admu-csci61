# CSCI 173/273 content-pack example

These filled files show how the 18-module Big Data Processing course supplies content and policy to the shared procedure:

- [deck-series.yaml](deck-series.yaml) records the course profile, selected role routes, lab stack and template adaptations.
- [deck-addendum.md](deck-addendum.md) instantiates Module 6, Hive, data formats and catalogs.

They document the intended profile and Module 6 scope. Before production, reconfirm versions, live environment bindings, evidence and execution authority; no completed Module 6 review is claimed here.

## Basis and precedence

The example draws on the course outline, shared standards, Module 6 change, accepted Module 2 specification, orchestration contract and supervisor's generic/per-module briefs. Later recorded author decisions take precedence over stale text. In particular, the current Module 5 revision teaches Python Hadoop Streaming without the raw Java MapReduce API; earlier briefs still describe both. The course still uses Java 17 as a runtime dependency.

The series decisions include the approved darker title bars, recap–End closing, lecture notes for every deck, restricted old-deck reuse and no production-provenance wording in teaching text. This package also makes template adaptations explicit: cover typography normalization and table-header/cover-subject contrast must be verified in the new candidate. An approved look is not proof that every existing slide already meets every rule.

The 2026-12-16 run-brief rules 6a–6c require clear factual, wording, slide/notes and layout fixes in the loop, with P2s repaired alongside P0/P1s. P1 means teaching a wrong concept or a visibly broken slide; accepted introductory simplifications, rare edge cases and missing hedges are P2. Count each underlying defect once across judges, retaining every affected slide. Correct slides and notes together and check neighbouring claims.

Use `QUESTIONS-mNN.md` for scope or spec changes, version or tool choices, image licensing, contradictions between author rules, or fixes needing evidence the run cannot produce. Follow `final_p2_pass` in the [shared termination policy](../../templates/content-pack/termination-policy.yaml) after acceptance. The profile reserves six invocations and ten minutes inside its totals for that pass; these are package planning values to confirm before launch. The residual P2 limits cover only author decisions or unavailable evidence.

The checked theme is [discs-bento-template](https://github.com/zzenonn/discs-bento-template) at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39`. The [theme contract](../../references/theme-contract.md) maps its real features and limitations. Native layout/element support comes from the template; expanded palettes, kickers, footer sizing and review tools are deck-side work.

## One harness implementation

The course repository's `tools/loop/README.md` documents a working implementation of the [generic loop contract](../../references/loop-and-roles.md): `freeze`, `invoke`, `render`, `sheets`, `judge prepare/run/validate`, `decide`, `goldfish` and `summarize`.

It uses course-specific paths, requirement scopes and role routes. Adopting this instruction package does not install that implementation or make its defaults portable. Verify its repair, residual-finding and final-pass behaviour against the frozen policy before launch. A different project can satisfy the same inputs, outputs and verdict semantics through its own tools or supervised manual checks.

## Limits carried into the example

The profile's course software versions reproduce the supplied author decisions; this documentation task did not execute the labs or revalidate download availability. Hive compatibility remains a preflight decision supported by current release documentation and execution. Required human review and authenticated cloud checks remain separate evidence, even when automated review is clean.
