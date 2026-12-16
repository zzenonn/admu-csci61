# Deck design

## Purpose

Make each message readable and purposeful for {{series.audience}}. The resolved profile and theme contract define implementation values.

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

A preceding slide or earlier progressive state SHALL introduce a figure's question, data and comparison before revealing it. Figures SHALL retain only detail needed for the message, use readable labels, and sit beside their explanation. Emphasis SHALL remain understandable without colour.

#### Scenario: Inspect a figure reveal

- **WHEN** a figure first appears
- **THEN** the audience has already been told what to inspect and its labels, caption and emphasis support the stated takeaway.

### Requirement: Readable type hierarchy [DD-04]

Prose SHALL use the profile's sans-serif heading/body families. Literal code may use its designated monospace family:

{{typography.families}}

Text roles SHALL use this size table in {{typography.unit}}:

{{typography.size_table}}

Required teaching text SHALL meet the larger of the role floor and {{typography.minimum_pt}} pt equivalent, which SHALL be at least 16 pt. Record the presentation-scale conversion rather than equating pixels and points.

Each slide SHALL use at most three non-exempt text sizes with consistent roles. The only permitted exceptions are listed below; each names its role, size and reason:

{{typography.exceptions}}

Footer identity exceptions SHALL carry no teaching content. Split or reflow material that does not fit at its allowed size.

Presentation-scale conversion:

{{typography.scale_basis}}

#### Scenario: Inspect type at presentation scale

- **WHEN** text roles and rendered sizes are checked
- **THEN** each uses the resolved size/family, the three-size rule holds outside named exceptions, and required text meets its floor using the recorded conversion.

### Requirement: Numeric contrast and colour-independent meaning [DD-05]

The deck SHALL use this palette:

{{theme.palette}}

Title-bar pair:

{{theme.title_bar}}

Actual composited foreground/background pairs SHALL meet WCAG contrast of at least 4.5:1 for normal text and 3:1 for large text and meaningful graphical elements. Large text means at least 18 pt regular or 14 pt bold at the recorded scale. The profile pairs below SHALL include numeric ratios; additional used pairs SHALL be checked too:

{{theme.contrast_pairs}}

Categories, status and relationships SHALL also use labels, shapes, patterns or line styles. A decorative exception SHALL not obscure required information.

#### Scenario: Review accessible meaning

- **WHEN** a reviewer checks text, charts and diagrams
- **THEN** recorded ratios meet the applicable thresholds without rounding a failing value upward, and meaning survives removal of colour distinctions.

### Requirement: Restrained branding and useful footer [DD-06]

The logo SHALL appear once, with only the profile's explicit theme-footer exception permitted. Branding and footer placement SHALL follow the resolved rules below. Additional repeated branding SHALL be absent; footer information SHALL have an audience purpose and use the recorded typography exceptions.

Logo rule:

{{theme.logo_rule}}

Footer:

{{theme.footer}}

#### Scenario: Inspect all branding

- **WHEN** the full deck is reviewed
- **THEN** logo placement and footer content match the resolved rule and required teaching information remains clear of the footer.

### Requirement: Recap followed by End [DD-07]

The core narrative SHALL end with a recap content slide, then an End slide containing a short sign-off only. The recap SHALL use kicker {{closing.kicker}}, an assertion title, {{closing.takeaway_count}} takeaways, a {{closing.bridge_label}} bridge and a {{closing.revisit_label}} pointer. For a final or standalone talk, the bridge SHALL name an audience action and the pointer a relevant resource.

#### Scenario: Close the narrative

- **WHEN** the last two core slides are inspected
- **THEN** the recap consolidates the learning and provides the next step, and End adds no new teaching content.
- **AND** any backup material is separately labelled and follows the same sourcing, accessibility and review rules.

### Requirement: Consistent theme and language [DD-08]

Decks SHALL use theme {{theme.repository}} at {{theme.commit}} with this canvas:

{{theme.canvas}}

Slide kinds SHALL use this layout mapping:

{{theme.layouts}}

The theme contract SHALL distinguish supplied features from deck-side adaptations and gaps. Language SHALL follow locale {{series.locale}} and spelling {{series.spelling}}. Visual forms SHALL serve consistent teaching purposes across the series.

#### Scenario: Compare the series

- **WHEN** representative covers, teaching slides, dividers and closings are inspected
- **THEN** their layouts, language and visual vocabulary match the profile, and every named theme feature maps to the pinned implementation or a resolved gap.
