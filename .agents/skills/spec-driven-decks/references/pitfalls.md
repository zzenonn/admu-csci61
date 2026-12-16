# Rules from observed failures

These are local workflow lessons, not universal claims about every renderer or project. Apply the relevant rule and record the evidence. The [theme contract](theme-contract.md) identifies which findings belong to the checked template.

## Content and evidence

| Rule | Why |
|---|---|
| Classify an upload before using it. | A depth reference does not authorize copying its slides, sequence, wording or pictures. |
| Inspect the originating attachment/message before concluding an input is missing. | Large uploads may be attached to the triggering message rather than a local document cache. Retrieve only through authorized channels. |
| Verify inherited claims and actual photo subjects. | A caption in an old deck is not independent historical evidence. Investigate unidentified equipment; escalate when the needed evidence cannot be produced. |
| Keep film/book artwork subordinate to verified subject matter. | A familiar cultural anchor can otherwise turn into an unrelated slide or masquerade as a real photograph. |
| Keep production provenance in source records. | Wording about the “original deck” distracts from learning and can incorrectly confer authority on an inherited claim. |
| Reconcile the latest decision across specs, briefs, notes and content. | A corrected slide can still be rebuilt from stale builder text, or an older brief can reintroduce a removed topic. |
| Verify download availability, stack compatibility and the literal procedure. | A plausible install guide can contain a removed URL, unsupported runtime or untested output. |
| Compare all deck folders with companion notes. | An accepted early pilot may predate the notes requirement; filename presence alone cannot establish completeness. |

## Layout and rendering

| Rule | Why |
|---|---|
| Read the pinned implementation as well as its README. | A tool described as “failing a slide” may print findings and still exit zero. |
| Review full-resolution images after measured checks. | Text-fit success does not prove sensible grouping, visible connectors or readable figures. |
| Check every element's bounds and footer clearance. | A text-only measurement can miss a shape or code panel outside the canvas. |
| Derive code height from its lines and font metrics, then check width. | A fixed panel can clip the last line; height alone cannot prevent horizontal overflow. |
| Re-render changed titles and table cells. | A few new characters or an inline pill can wrap a line and push text beyond its box. Shortening within the same meaning or changing layout is safer than shrinking below the floor. |
| Check every actual contrast pair, including table headers and cover labels. | Fixing title bars alone leaves the same low-contrast default elsewhere. |
| Calculate actual adjacencies after transparency/compositing. | Comparing colours that never touch produces false findings; sampling only opaque pixels can lose an icon's visible tint. A ratio below threshold never passes by rounding. |
| Preserve native token syntax and distinguish font keys from image references. | In the checked template, font assets use bare keys while images use `asset:` references; wrong forms can trigger silent fallback. |
| Verify literal code glyphs with the selected font. | Contextual ligatures can change the appearance of a code token. If needed, use an approved font variation/subset and retain its licence. |
| Use the template's geometric line helper where documented. | Endpoint-bound connectors may not route correctly in the presenter. Inspect actual rendered lines. |
| Preserve open paths and background geometry when redrawing. | Closing an open polyline adds spikes; removing a dark backing panel can make light content disappear. |
| Treat extracted PDF geometry as coordinates to inspect, not as a new theme. | Old chrome, scaled slide frames and different wrapping can misplace text; map content into the chosen layouts and check the result. |

## Execution and review

| Rule | Why |
|---|---|
| Keep reusable harness work outside a deck's repair scope. | Spending a deck's calls rebuilding shared tooling leaves little budget for teaching quality. Fix shared tools between affected runs. |
| Record the exact CLI argument boundary and working directory. | Variadic image/tool flags can swallow a trailing prompt; module imports can fail outside the repository root. |
| Smoke the actual noninteractive environment. | Interactive authentication and library paths may not exist in the launched worker. |
| Separate transfer and launch, then verify launch status. | A timed-out transfer may prevent a chained launch or leave its status unknown. |
| Partition writes by path and verification-row ownership. | Shared checkouts and whole-file rewrites cause conflicts and lost evidence. |
| Stop recorded sessions/process groups and confirm exit. | A loose command-line kill can match its own remote shell while leaving the target alive. |
| Start a changed baseline in a new worktree/run. | Relaunching the old branch carries stale commits into what appears to be a fresh revision. |
| Give the author sheets without diagnostic captions. | Slide-ID labels under thumbnails can be mistaken for unwanted slide chrome. |
| Name the selected candidate explicitly. | The newest candidate may be unevaluated; the best retained candidate may be an earlier one. |
| Keep raw judge/goldfish reports and mapped corrections. | A reader can misread a correct number; deleting the observation hides the distinction between evidence and interpretation. |
| Repair clear P2s with P0/P1s and follow the policy's final P2 pass after acceptance. | Clear factual, wording and layout defects were handed to the author as review homework. The loop owns these fixes; questions contain only author decisions or evidence it cannot produce. |
| Correct slides and notes together, then check neighbouring claims. | A local correction can leave the same claim wrong in notes or on the next slide. |
| Calibrate severity and count each underlying defect once across judges. | An accepted introductory simplification can be inflated to P1, and duplicate reports can exaggerate the defect count. Mandatory failures still block at every severity. |
| Stop when the frozen policy says stop and name the exhausted bound. | More polishing can regress correct work or consume the handoff reserve. Remaining invocations do not extend the main-loop repair limit; the final P2 pass follows its own frozen allowance. |

## Attribution

The shared message/title, figure-introduction and readability guidance adapts [MIT Communication Lab](https://mitcommlab.mit.edu/eecs/commkit/slideshow/). Numeric text and graphical contrast thresholds come from [WCAG text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).

Topic kickers, recap–End, source/reuse restrictions and the production-provenance boundary reflect the originating author's decisions. Role separation, fixed budgets, evidence identity, independent passes and these operational remedies are local conventions derived from observed runs. The content-pack author selects project values and records any later decision that changes them.
