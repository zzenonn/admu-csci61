# Theme contract

Keep shared requirements stable when changing themes. For each row below, the series profile selects a value and the project records the implementation, verification method, and unresolved gaps. A gap needs an owner and evidence before the relevant requirement can pass.

This mapping was checked against [discs-bento-template](https://github.com/zzenonn/discs-bento-template) at commit `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39`: `README.md`, `tools/discs.py`, `tools/build_template.py`, the embedded document in `discs-template.bento.html`, `tools/check.py`, the bundled skill, fonts, and asset inventory. Paths below are relative to that template. The README's description of checker failure is less precise than its implementation; use the behaviour recorded here.

## Feature mapping

| Requirement | Template feature | Profile binding or gap |
|---|---|---|
| DD-01, DD-02: one message, assertion title, topic kicker | `slide_default()` supplies `df-title`; `text()` accepts a `role`. | One-message content and assertion wording require review. No content-slide kicker is supplied: add a `text()` element with `role="kicker"` and reposition the title/body to fit. `cv-subject` is a cover kicker, not a content kicker. |
| DD-03: introduce then show | Slides have ordered elements, notes, and transitions. | No automatic teaching sequence or progressive-state coverage. Build a preceding introduction or explicit states; record and render each required state. |
| DD-04: type roles, floors, sans-serif | `text()`, `table()`, `code()`; embedded Roboto 500/700, Roboto Condensed 400/700, Fira Code 400. | Defaults vary by layout; they do not enforce a three-size hierarchy. Select exact sizes and documented code/table/footer exceptions. Prose uses sans-serif; literal code uses the selected monospace exception. |
| DD-05: contrast and redundant meaning | `THEME`, per-element colours, `rect()`, `line()`, table style. | No contrast or colour-vision checker. Measure final composited pairs; label lines, nodes and categories in addition to colour. |
| DD-06: branding and footer | `footer()` adds `ft-rule`, `ft-page`, `ft-logo`, `ft-text` to Default slides. | The logo repeats on every Default slide. Select the explicit theme-footer exception or adapt the deck to show one logo. Do not add a second branding system. |
| DD-07: recap then End | `slide_default()` and `slide_end()`; editor layouts `discs-default` and `discs-end`. | Recap is authored content on Default, not a fifth layout. The template End subtitle is optional; omit it when the profile calls for sign-off only. |
| DD-08: layouts, locale and canvas | Helpers `slide_cover`, `slide_section`, `slide_default`, `slide_end`; layout IDs `discs-cover`, `discs-section`, `discs-default`, `discs-end`; canvas 1280 × 720. | Profile supplies locale, spelling, labels and slide-kind mapping. No locale enforcement. Layout names such as “Recap” or “Two-column” must be identified as compositions, not built-in layouts. |
| VE-01: editable diagrams | `rect()`, `ellipse()`, `line()`, `text()`, native table/code elements. | Diagram semantics remain the builder's responsibility. `line()` uses explicit geometry; do not assume endpoint-bound connectors route correctly. |
| VE-02, VE-03: photos, credits, cultural anchors | `base(..., "image", ..., src=...)`, document assets, editable text captions. | Only the logo is bundled. Supply licensed archival assets, accurate captions and credits; authenticity, licensing and teaching relevance need source review. |
| RT-01: reproducible assets and fonts | `fonts_and_assets()`, `doc()`, `write()`, embedded font files and `assets/discs-logo.png`. | `doc.fonts[].asset` uses a bare key; image `src` uses `asset:<key>`. Record exact theme and tool versions. Font-file presence does not establish actual font use or faithful code glyphs. |
| RT-02: fit and clearance | `code_h()`, `bento.measure()`, `tools/check.py` browser checks. Footer rule begins at y=652. | Code height helper does not check width. Text checks do not prove all shapes/images remain inside canvas or outside footer. Add geometry and rendered review. |
| RT-03: runtime and states | Embedded Bento shell; editor, presenter, speaker view and save UI. | Checker visits editor thumbnails only. Verify required presenter states, navigation and interactions separately; custom interactions are additional project work. |
| DR-01, DR-02: every rendered slide, independent review | Checker saves `s01.png`, `s02.png`, … from the editor stage. | No contact sheets, judges, evidence hashes, report validation or acceptance policy are provided. The project supplies these under the loop contract. |

CA-* and CP-* govern factual accuracy and source preservation. DR-03 and DR-04 govern the run and human handoff. They do not require theme features.

## Values to check in the profile

The template provides these values; a profile can override them in the deck build while leaving the theme repository unchanged.

- **Sizes in slide pixels:** Default title 50; Cover title 60, subtitle 38, author 28, date/institution 26, subject 52; Section title 58 and subtitle 38; End title 64 and subtitle 34. Text helper defaults to 32, table to 28 and code to 24. Footer page number is 16 and department text 12. README ranges are advice, not enforced limits.
- **Palette:** background `#FFFFFF`, ink `#404040`, grey `#666666`, accent `#00B0F0`, panel `#F5F5F5`. Chart and syntax palettes contain additional colours; every pair actually used still needs checking.
- **Title bars:** `cv-bar`, `sec-bar`, `end-bar` use the accent; their paired title elements use white. White on `#00B0F0` is **2.480:1**, below even the 3:1 large-text threshold. A deck-side override to `#0077A3` yields **5.039:1** with white.
- **Other contrast gaps:** the default table header also uses white on `#00B0F0`; `cv-subject` uses that blue on white. Override both when used. Ink on white is **10.368:1**, grey on white **5.742:1**. These numbers do not certify chart, syntax, image-overlay or transparent pairs.
- **Footer:** lower-left `{{page}} / {{pages}}`, rule y=652, logo at (980,660) sized 28 × 39, department text at (1016,662). Those two tokens are Bento runtime tokens, not content-pack placeholders. Keep required content above the footer boundary.
- **Licences:** font licences ship in `fonts/LICENSE-*.txt`; shell notices travel inside the HTML. An asset's presence is not a general grant to reuse institutional branding; record the series' permission.

## What `tools/check.py` establishes

It opens the HTML in Chromium at a 1700 × 1100 browser viewport, waits for the document, prints `bento.validate()` status/counts and non-info findings, and lists loaded font families/weights. For every editor thumbnail it saves a stage screenshot and reports:

- `overflow`: measured text needs more height than its box.
- `offcanvas`: a populated text element's box exceeds the fixed 1280 × 720 canvas.
- `text overlap`: two populated text boxes overlap under its measurement heuristic.
- `drawn past box`: a rendered content range extends below or right of its element.
- `clipped`: a descendant with non-visible overflow has excess scroll height.

It prints checked-slide counts and up to three browser page errors. It does not compare loaded fonts with required fonts, check every element's canvas bounds, check footer clearance, compute contrast, or test presenter navigation. A missing-stage report is not promoted to a failed exit by this script.

Normal completion exits **0 even when findings exist**. Browser failures can raise exceptions. Gate on complete output, expected slide/screenshot counts, required fonts, validator findings, per-slide findings and page errors. Missing output is `UNKNOWN`; an identified artifact defect is `FAIL`. A tool crash without evidence of an artifact defect remains an evaluation failure with unknown artifact status. Keep any reviewed false-positive disposition with its evidence. A wrapper or supervised check supplies the structured verdict; this package supplies no wrapper.

This behaviour was exercised on 2026-12-16. The unmodified six-slide template reported zero per-slide issues and loaded all five font entries. A scratch copy with `df-title` reduced to a 1px-high box reported `text-overflow`, `overflow` and `drawn past box`, counted one affected slide, and still exited 0. Both runs left the template checkout unchanged. The default low-contrast pairs also remained outside the checker's findings, confirming the need for separate contrast checks.

## Switching themes

Replace this checked mapping with one for the selected repository and pinned commit. Retain the requirement IDs. For every profile layout, component, size, colour pair, footer/logo rule and check, name a real feature or mark an adaptation/gap. Record the responsible role and required evidence. Verify representative rendered output before approving the series look; do not infer support from a similarly named theme.
