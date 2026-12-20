# Proposal: 06 AI Security

## Why

Injection, threat modeling and least privilege from 03–05 apply directly to LLM applications. Sourced examples and editable diagrams explain the boundaries and the limits of controls.

## What Changes

- Plan application anatomy, the dated OWASP LLM Top 10, direct/indirect injection, retrieval/tool risks, poisoning, model supply chain and defences.
- Specify editable diagrams, a complete lecture companion and clearly labelled conceptual examples, presented without student asks (DD-09).
- Integrate the four former 04 AI applications into retrieval/tool boundaries and layered defences: agent least privilege, zero trust for model output, human approval before risky actions and untrusted context as a trust zone.
- Preserve the 03/04/05 prerequisites and hand off to new 07 Classical and Symmetric Cryptography (R17).

## Capabilities

### New Capabilities

- `deck-06-ai-security`: 06 AI Security.

### Modified Capabilities

None. The repository has no accepted OpenSpec capabilities. Existing-deck revisions introduce specifications for preserved baseline content plus the approved additions; ADDED requirements do not imply that the old decks are new.

## Impact

Future slides/06_ai_security.bento.html and notes/06_ai_security.md. The new lecture deck follows the 01–03 rebuilds (R05, as superseded by R16); pacing stays Q15b. Nothing is built or executed now.

Authority: A01/R01/R05, 2026-12-16, course author. This change contains planning artifacts only. Implementation tasks remain unchecked; production choices are in `content-pack/questions.md`. Shared standards, the profile, outline, source inventory and verification map apply.

R08, 2026-12-20, authority course author, moves all A06 applications here; 04 teaches general design without AI content. D06-06/D06-08 retain the moved outcomes and refer backward to 04.
