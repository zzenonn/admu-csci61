# CSCI 61 theme contract

Checked 2026-12-16 against `/home/hermes/projects/discs-bento-template` at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39`. The checkout is read-only. Evidence is static inspection of `tools/discs.py`, `tools/build_template.py`, the `bento-doc` JSON in `discs-template.bento.html`, `tools/check.py`, the README and bundled font/asset declarations. No rendering or checker execution occurred in this task.

The profile's changes are proposed deck-side adaptations. The CSCI 273 example supplies no implementation evidence for this course. The intact package reference records an earlier checker experiment; that is external background evidence, not a CSCI 61 test result.

## Implementation mapping

| Requirements | Actual pinned feature | Course binding and gap | Owner | Required evidence before acceptance |
|---|---|---|---|---|
| DD-01, DD-02 | `slide_default()` creates `df-title` at 50px; `text()` accepts a role. No content kicker is supplied. | Add a 24px topic kicker, assertion title and one-message content; reposition without shrinking. | Content writer and builder | Content plan, title list, full images and both judges' sequence review |
| DD-03 | Ordered slide elements and transitions exist; the theme supplies no instructional reveal policy. | State what each diagram shows before revealing it; static preceding slides are sufficient. | Content writer | Expected state list, preceding explanation and rendered sequence |
| DD-04 | Roboto 500/700, Roboto Condensed 400/700, Fira Code 400; helper text default 32px, table 28px, code 24px. | Apply the profile's size table and three-size rule. Normalize cover supplementary sizes; retain declared footer identity exceptions. | Builder | Per-element size/family audit, loaded-font comparison, glyph and classroom review |
| DD-05 | `THEME` plus per-element fills/strokes; chart and syntax palettes exist. No contrast measurement exists. | Use the numeric pairs below and redundant labels/shapes/line styles. Check additional actual pairs, including transparency. | Builder and visual judge | Composited-pair worksheet and review without colour distinctions |
| DD-06 | `footer()` adds rule at y=652, page tokens at (64,666), logo at (980,660) and department text at (1016,662). | Native repeated-footer logo exception approved under Q12/Q18 (2026-12-20). No teaching content below y=652. | Builder; author for permission | All-slide branding/geometry audit, recorded permission and author decision |
| DD-07 | `slide_default()` and `slide_end()` exist. No dedicated recap layout. | Author recap with three takeaways, Next and Revisited later; End has sign-off only. | Content writer | Final core slide pair and correct handoff |
| DD-08 | Four layout IDs: `discs-cover`, `discs-section`, `discs-default`, `discs-end`; canvas 1280×720. | Recap and multi-column arrangements are compositions on Default. Locale en-PH; no locale enforcement in theme. | Builder and academic judge | Layout map, language review and pin identity |
| VE-01 | `rect`, `ellipse`, `line`, `text`, native tables and code. `line()` computes explicit rotated geometry. | Use editable trust-boundary diagrams. Do not assume endpoint-bound connectors route in the presenter. | Builder | Editable elements and matching presenter images |
| VE-02, VE-03 | Image elements and captions; only the institutional logo is bundled. | No new documentary photos or cultural artwork are required. Q18 (2026-12-20) reuses no existing embedded asset; diagrams are redrawn natively and other old images are not used. | Content writer | Subject/permission/credit records; applicability reason for optional unused assets |
| RT-01 | `fonts_and_assets()`, `doc()`, `write()`; fonts refer to bare asset keys; images use `asset:<key>`. | Pin Bento 1.3.2 shell, runtime host/browser versions and exact fonts at future freeze. Font presence does not prove actual glyph use. | Builder | Environment manifest, source hashes, font/asset findings and all expected images |
| RT-02 | `code_h()` estimates height; `check.py` checks some text and rendered ranges. | Add width, all-element bounds and footer checks. Normalize checker output into PASS/FAIL/UNKNOWN. | Execution-tool owner selected in Q13 | Structured verdicts, full output, counts, negative-test evidence and geometry audit |
| RT-03 | Bento editor/presenter/speaker/save UI exists. Checker visits editor thumbnails only. | Verify presenter forward/back navigation and every required state separately. No custom interaction is required for the new deck. | Builder | Action trace and presenter frames; no editor-only acceptance |
| DR-01, DR-02 | Checker produces editor-stage PNGs, not contact sheets or review reports. | Supply full images, labelled judge sheets, label-free author sheets, identity manifests and two fresh read-only reviews. | Run owner selected in Q13 | Complete assignments, validated reports and evidence hashes |
| CA-01–CA-04, CP-01–CP-03, DR-03, DR-04 | No theme implementation for sources, preservation, bounded decisions or handoff. | Apply source inventory, source-item mapping, clear-fix repairs and the frozen policy's reserved final P2 pass before report-only goldfish. | Content writer and run owner | Source passages, paired slide/notes repairs, preservation diff, deduplicated findings, decision ledger, final-pass disposition and handoff |

All unresolved mandatory gaps prevent production acceptance. Ownership here describes future responsibility; no actor or tool route is selected.

## Numeric contrast and typography

Ratios use WCAG sRGB relative luminance: `(Llighter + 0.05) / (Ldarker + 0.05)`. Values below are rounded for display; compare unrounded results with thresholds. Colour names alone are never evidence.

| Pair | Ratio | Disposition |
|---|---:|---|
| `#FFFFFF` on template `#00B0F0` | 2.480:1 | Fails 3:1 large text and 4.5:1 normal text; affects `cv-bar`, `sec-bar`, `end-bar` and table headers |
| Template `#00B0F0` on `#FFFFFF` | 2.480:1 | Fails cover-subject text and meaningful diagram strokes |
| Proposed `#FFFFFF` on `#0077A3` | 5.039:1 | Passes 4.5:1; use for title bars and table headers |
| Proposed `#0077A3` on `#FFFFFF` | 5.039:1 | Passes 4.5:1; use for cover subject and labels |
| `#404040` on `#FFFFFF` | 10.368:1 | Passes 4.5:1 |
| `#666666` on `#FFFFFF` | 5.742:1 | Passes 4.5:1 |

The default panel is `#F5F5F5`. Syntax tokens, chart colours, translucent table rows, overlays and their actual adjacencies need their own calculations when used. The decorative `#00B0F0` footer rule may remain only where it conveys no necessary distinction.

The evaluation conversion is 0.75pt per slide pixel at 96 CSS pixels/inch. Required text has a floor of 16pt; the smallest selected teaching role is 24px = 18pt. Footer page 16px and department identity 12px are explicit identity-only exceptions. Covers use 60/32/24px; section slides use 58/32px; content uses 50/32/24px with declared table/code exceptions; End uses 64px. These are profile choices, not enforced theme defaults. Native cover sizes otherwise range across 60, 38, 28, 26 and 52px.

## What the checker actually reports and how it exits

`tools/check.py` opens Chromium at 1700×1100 with device scale 1, visits the HTML through a file URL, waits for `window.bento.doc.slides`, and prints the title, slide count, `bento.validate()` status/counts and non-info findings. It prints loaded family/weight pairs without comparing them with the required list.

For each `.ed-thumb`, it clicks the thumbnail, captures the editor stage as `s01.png`, `s02.png`, and so on, and reports:

- `overflow` from `bento.measure()` for populated text elements.
- `offcanvas` for populated text boxes outside 1280×720.
- `text overlap` from its text-box heuristic.
- `drawn past box` when a DOM content range extends below or right of its element.
- `clipped` for descendants with non-visible overflow and excess scroll height.

It prints checked slides, slides with issues, and at most three page errors. The `bad` counter only increments for per-slide issues. Validator findings and page errors do not set a failure exit. There is no `sys.exit(1)` or equivalent failure return on findings. Normal completion therefore exits 0 even with defects. Browser or other exceptions can fail the process. A `no stage` result is not itself counted as an issue; the subsequent screenshot may fail.

The checker does not establish all-element canvas bounds, footer clearance, contrast, actual font selection, full horizontal clipping coverage, complete page-error collection or presenter navigation. It produces PNG evidence, while this repository publishes JPG screenshots. A future delivery conversion must preserve count/order and bind both forms to the exact candidate; a renamed old JPG is not fresh evidence.

No wrapper is implemented here. Q13 assigns a future adapter or supervised process that checks expected counts, full findings, required fonts and supplemental evidence. Artifact defects mean FAIL. Missing or crashed evaluation without a demonstrated artifact defect means UNKNOWN. The adapter must return nonzero on FAIL or incomplete execution. Verify that behavior with a deliberate defect during separately authorized preflight.

## Evidence still needed

Q12 approved the profile values (2026-12-20); calibration examples are selected at production preflight. Q13 binds the Hermes host and `tools/loop/` harness; exact renderer, adapter and runtime versions are recorded at preflight. Q18 keeps only the footer logo and reuses no old-deck asset. The builder then proves the changed colours, kickers, cover sizes, footer clearance, fonts and presenter behavior on the exact candidate. Source inspection in this planning task is not a runtime pass.
