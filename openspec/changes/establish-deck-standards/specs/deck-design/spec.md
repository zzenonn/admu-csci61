# Deck design

## Purpose

Make each message readable and purposeful for Undergraduate computer security students. The resolved profile and theme contract define implementation values.

## ADDED Requirements

### Requirement: One message and a connected sequence [DD-01]

Each slide or progressive state SHALL communicate one main message. Visible elements SHALL support that message. Each teaching sequence SHALL establish its purpose, explain prerequisites before dependent ideas, and make transitions explicit. Split dense material while preserving required meaning.

#### Scenario: Follow the message

- **WHEN** a reviewer reads a slide and its surrounding sequence
- **THEN** one takeaway is identifiable, every element supports it, and the transition explains why the next idea follows.

### Requirement: Assertion titles with topic kickers [DD-02]

Each content slide SHALL use a full-sentence takeaway title with the outline's topic label as a smaller kicker above it. Cover, section and End slides SHALL use short titles appropriate to their role.

#### Scenario: Read the titles alone

- **WHEN** content-slide titles are read in order
- **THEN** they form a coherent argument and each kicker preserves the topic identity.

### Requirement: Introduce figures before showing them [DD-03]

The spoken transition on the preceding slide, or an earlier progressive state, SHALL state what a figure shows before revealing it; diagrams SHALL build piece by piece in reading order unless the series decisions exempt them (R20), and no visible “Next figure” caption SHALL be used. Figures SHALL retain only detail needed for the message, use readable labels, and sit beside their explanation. Emphasis SHALL remain understandable without colour.

#### Scenario: Inspect a figure reveal

- **WHEN** a figure first appears
- **THEN** the preceding explanation has already stated what the figure shows, and its labels, caption and emphasis support the stated takeaway.

### Requirement: Readable type hierarchy [DD-04]

Prose SHALL use the profile's sans-serif heading/body families. Literal code may use its designated monospace family:

#### Scenario: Inspect type at presentation scale

- **WHEN** text roles and rendered sizes are checked
- **THEN** each uses the resolved size/family, the three-size rule holds outside named exceptions, and required text meets its floor using the recorded conversion.

The following requirements also apply to every applicable instance of this scenario:

| Binding | Value |
| --- | --- |
| heading | Roboto 500/700; sans-serif fallback |
| body | Roboto Condensed 400/700; sans-serif fallback |
| code | Fira Code 400; monospace fallback; verify literal glyphs |

Text roles SHALL use this size table in slide pixels:

| Role | preferred | minimum |
| --- | --- | --- |
| content_title | 50 | 50 |
| body | 32 | 32 |
| kicker_caption_label | 24 | 24 |
| table | 28 | 28 |
| code | 24 | 24 |
| cover_title | 60 | 60 |
| cover_subtitle_subject | 32 | 32 |
| cover_author_date_institution | 24 | 24 |
| section_title | 58 | 58 |
| section_subtitle | 32 | 32 |
| end_title | 64 | 64 |
| footer_page | 16 | 16 |
| footer_identity | 12 | 12 |

Required teaching text SHALL meet the larger of the role floor and 16 pt equivalent, which SHALL be at least 16 pt. Record the presentation-scale conversion rather than equating pixels and points.

Each slide SHALL use at most three non-exempt text sizes with consistent roles. The only permitted exceptions are listed below; each names its role, size and reason:

| role | size | reason | scope |
| --- | --- | --- | --- |
| table | 28 | Native tabular text; still 21pt at evaluation scale | tables only |
| code | 24 | Literal code; still 18pt at evaluation scale | code panels only |
| footer_page | 16 | Page identity only; carries no teaching content | native footer |
| footer_identity | 12 | Department identity only; carries no teaching content | native footer |

Footer identity exceptions SHALL carry no teaching content. Split or reflow material that does not fit at its allowed size.

Presentation-scale conversion:

At 1280×720 and 96 CSS pixels per inch, points = pixels × 0.75. This is an evaluation convention; classroom projection needs human review.

### Requirement: Numeric contrast and colour-independent meaning [DD-05]

The deck SHALL use this palette:

#### Scenario: Review accessible meaning

- **WHEN** a reviewer checks text, charts and diagrams
- **THEN** recorded ratios meet the applicable thresholds without rounding a failing value upward, and meaning survives removal of colour distinctions.

The following requirements also apply to every applicable instance of this scenario:

| Binding | Value |
| --- | --- |
| background | #FFFFFF |
| ink | #404040 |
| muted | #666666 |
| accent | #0077A3 |
| decorative_accent | #00B0F0 |
| panel | #F5F5F5 |

Title-bar pair:

| Binding | Value |
| --- | --- |
| foreground | #FFFFFF |
| background | #0077A3 |
| ratio | 5.039 |
| minimum | 4.5 |

Actual composited foreground/background pairs SHALL meet WCAG contrast of at least 4.5:1 for normal text and 3:1 for large text and meaningful graphical elements. Large text means at least 18 pt regular or 14 pt bold at the recorded scale. The profile pairs below SHALL include numeric ratios; additional used pairs SHALL be checked too:

| role | foreground | background | ratio | minimum |
| --- | --- | --- | --- | --- |
| body | #404040 | #FFFFFF | 10.368 | 4.5 |
| muted_and_footer | #666666 | #FFFFFF | 5.742 | 4.5 |
| cover_subject_and_diagram_labels | #0077A3 | #FFFFFF | 5.039 | 4.5 |
| title_bars_and_table_headers | #FFFFFF | #0077A3 | 5.039 | 4.5 |

Categories, status and relationships SHALL also use labels, shapes, patterns or line styles. A decorative exception SHALL not obscure required information.

### Requirement: Restrained branding and useful footer [DD-06]

The logo SHALL appear once, with only the profile's explicit theme-footer exception permitted. Branding and footer placement SHALL follow the resolved rules below. Additional repeated branding SHALL be absent; footer information SHALL have an audience purpose and use the recorded typography exceptions.

#### Scenario: Inspect all branding

- **WHEN** the full deck is reviewed
- **THEN** logo placement and footer content match the resolved rule and required teaching information remains clear of the footer.

The following requirements also apply to every applicable instance of this scenario:

Logo rule:

Proposed Q12: retain repeated DISCS logo only in the native footer as the explicit theme-footer exception; no additional repeated branding. Permission confirmation remains open.

Footer:

Native ft-rule at y=652; teaching content ends above y=652. Preserve page/total tokens, ft-page at (64,666), DISCS logo at (980,660), and department identity at (1016,662). Identity-only text uses the listed 16px/12px exceptions.

### Requirement: Recap followed by End [DD-07]

The core narrative SHALL end with a recap content slide, then an End slide containing a short sign-off only. The recap SHALL use kicker Closing, an assertion title, 3 takeaways, a Next: bridge and a Revisited later: pointer. For a final or standalone talk, the bridge SHALL name the related material that follows, such as an existing lab, and the pointer a relevant resource; neither SHALL assign students a task (DD-09).

#### Scenario: Close the narrative

- **WHEN** the last two core slides are inspected
- **THEN** the recap consolidates the learning and names what follows, and End adds no new teaching content and no prompt to students.
- **AND** any backup material is separately labelled and follows the same sourcing, accessibility and review rules.

### Requirement: Presented material without student asks [DD-09]

Slides, progressive states, speaker notes and lecture companions SHALL present material: explanations, worked examples, demonstrations with captured output, case studies and the instructor's own discussion of them. This is the current scope, in force until the author specifies deliverables: they SHALL ask nothing of students. Labs and student activities will be planned later by the author; existing labs and their links stay. Authority: R12/Q25 and R15, 2026-12-20, course author.

#### Scenario: Read the deck and notes for student asks

- **WHEN** the content plan, every rendered slide and state, the speaker notes and the lecture companion are read in order
- **THEN** each presents material, and none asks students to answer, predict, compare, choose, judge, discuss, reflect, run, complete or submit anything; a rhetorical question addressed to the audience appears as a statement, while a question that is part of the subject, such as an assessment criterion or an investigator's question, is explained in place.
- **AND** existing labs, the 07 and 08 demonstration notebooks and code demonstrations are named with their paths and what they cover, while their instructions stay in the lab or notebook; recap and End slides assign no audience action.
- **AND** baseline wording that set students a task or question is rewritten as presented material or removed with a dated R12 disposition under CP-01; any remaining ask is a blocking finding.

The following requirements also apply to every applicable instance of this scenario:

Excluded asks: tasks, questions or prompts addressed to students, activities, exercises, seatwork, quizzes, polls, predictions, reflections, discussion prompts, checks for understanding, assessment items and other deliverables. Kept material: existing labs and their links, the 07 and 08 demonstration notebooks (R17) and code demonstrations, worked examples, lecture companions as instructor-facing material, and review and report artifacts. The profile's `presentation_contract` and the baseline inventory in `orchestration/verification-scopes.yaml` resolve this rule for each deck.

### Requirement: Consistent theme and language [DD-08]

Decks SHALL use theme https://github.com/zzenonn/discs-bento-template at 273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39 with this canvas:

#### Scenario: Compare the series

- **WHEN** representative covers, teaching slides, dividers and closings are inspected
- **THEN** their layouts, language and visual vocabulary match the profile, and every named theme feature maps to the pinned implementation or a resolved gap.

The following requirements also apply to every applicable instance of this scenario:

| Binding | Value |
| --- | --- |
| width_px | 1280 |
| height_px | 720 |

Slide kinds SHALL use this layout mapping:

| Binding | Value |
| --- | --- |
| cover | discs-cover / slide_cover |
| section | discs-section / slide_section |
| content | discs-default / slide_default plus authored kicker |
| recap | discs-default / slide_default plus authored recap |
| end | discs-end / slide_end with sign-off only |

The theme contract SHALL distinguish supplied features from deck-side adaptations and gaps. Language SHALL follow locale en-PH and spelling Consistent English; preserve official source titles and product names. Visual forms SHALL serve consistent teaching purposes across the series.
