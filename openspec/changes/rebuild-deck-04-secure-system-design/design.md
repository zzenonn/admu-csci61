# Design: Rebuild 04 Secure System Design

## Context

BASE-04 contains 57 source slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. The deck was converted from PowerPoint. See proposal.md for the rebuild decision. Source identities and hashes are confirmed in `content-pack/baseline-verification.md`; they establish preservation inputs, with no inherited acceptance verdict.

## Goals / Non-Goals

Goal: Create a fresh content plan and editable deck that preserves conceptual coverage, integrates the approved examples and ships with a full companion. Shared standards govern the whole result.

This authorization is planning only: one writer, no subagents, construction, rendering, judges, labs or servers. Future production follows an assigned run and budget. Additional subject matter needs a dated author decision.

## Decisions

Use rebuild mode under R03 (2026-12-16, course author). Reconstruct the slide sequence and visual explanations from the source concepts in a fresh design. Source slide numbers below are anchors for coverage. A new slide structure may split or combine material while preserving prerequisites and the approved teaching progression.

Retain principles, integration, defence in depth, availability, controls, zones, access/security models and evaluation criteria. R08 (2026-12-20, authority course author) makes 04 free of AI content. General least privilege, zero trust, approval and trust-zone principles remain; all four AI applications move into 06's retrieval/tool-boundary and layered-defence sections with backward references to these principles. Former planned D04-01/D04-02 are retired without ID reuse; D06-06/D06-08 carry their outcomes.

R09/R10 (2026-12-20, authority course author) add a short operational IAM part after Secure Access models and MFA, before evaluation criteria. Preserve old 36–51: subject/object relationships; reference monitor; Bell-LaPadula; Biba; Brewer-Nash; HRU; Graham-Denning; access matrix; MAC, DAC, NDAC, RBAC, rule-based and attribute-based access; and MFA. Use new slide structure as needed to keep the sequence readable.

Teach a joiner being provisioned with needed access, a mover having old access removed and new access approved, and a leaver being deprovisioned. Periodic access reviews/recertification ask an accountable reviewer to revalidate business need and remove obsolete privileges. Use NIST-IAM AC-2 and AC-6(7), keeping review frequency organization-defined rather than inventing a universal interval.

Move SSO and PAM into this IAM part. Explain SSO as reuse of an authentication session across services while each service still enforces access policy. Explain PAM as management of privileged accounts, approved elevated access and review, grounded in least privilege. Compare SAML, OAuth 2.0 and OpenID Connect through roles and meanings: an identity provider authenticates for SAML; its assertions can convey authentication, attributes or authorization decisions, while the service applies its policy. OAuth's authorization server authenticates the resource owner, obtains authorization and issues limited access tokens; the resource server enforces access. OAuth alone is not an end-user authentication protocol for the client. OpenID Connect adds authentication through an OpenID Provider and an ID Token for the relying party. An ID Token describes authentication/identity claims; an access token authorizes resource access within its scope. Access tokens need not be JWTs. Link forward to 05 for JWT format and validation; no protocol implementation exercise is added.

Use an editable identity-lifecycle diagram and a small federation comparison. Mark who authenticates, who authorises/enforces access and what each assertion or token conveys. Sources are NIST-IAM, SAML-CORE, OAUTH2 and OIDC-CORE. The companion explains each role and the difference between authentication, authorization and token representation.

| Source item | Authorized disposition | Destination and follow-up |
|---|---|---|
| BASE-04/p36–p51 | Keep all distinct access concepts and MFA | Preserved Secure Access sequence before operational IAM |
| BASE-04/p49 | Correct “Classification Levels — Objects” to an assertion about MFA | MFA explanation and matching companion entry; static source text confirms the mismatch |
| BASE-04/p50 and p39 | Consolidate duplicate subject/privilege text, preserving both source IDs | One complete subject/privilege explanation or purposeful recap; no distinct meaning is removed |
| BASE-08/p49, SSO only | Move under R09 | 04 operational IAM; R18’s 09 map records the planned SSO removal |
| BASE-08/p50, PAM only | Move under R09 | 04 operational IAM; R18’s 09 map records the planned PAM removal |

R18/Q34 (2026-12-20, course author) supersedes the earlier promise to retain every remaining remote-access topic in 09. Its coverage map now keeps endpoint/firewall/channel meaning, moves SSO/PAM here and cuts the separate remote-access/RDP checklist. `content-pack/decks/09-coverage-map.md` accounts for each p49/p50 item; Q36 records sign-off. 09 also recalls BASE-04 p14–p21 defence in depth. This handoff changes planning only; teaching-file moves remain future work.

Reconstruct trust/control diagrams with editable relationships and clear assertion titles; verify inherited design claims.

Before construction, inventory each baseline concept, example, caveat, visual relationship and practical outcome. The content-preservation map records source deck/slide/item, disposition (keep, move, correct or approved replacement/removal), reason, supporting evidence, author authority where required, and destination slide/state plus companion heading. Every baseline item remains visible to author review. R03 covers clear source-backed factual corrections; scope changes or uncertain semantic removals enter the question register. Missing required material blocks acceptance. Under R12 (2026-12-20, course author), the plan, slides, speaker notes and companion present material and ask nothing of students (DD-09). The lifecycle and federation parts are worked examples the lecture explains; the baseline inventory found no student-directed wording in BASE-04, and p49's “Something you know/have/are” is MFA content.

Create one canonical content plan with stable new IDs, beat, kind, kicker, assertion, teaching text, visual intent, sources, speaker notes, requirements and takeaway. Write the lecture companion in that same order during the rebuild. Keep historical source IDs in the map. The source count is a preservation inventory, not a target slide count.

Use the pinned DISCS theme `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed title-bar contrast is `#FFFFFF` on `#0077A3`, 5.039:1; every actual pair needs evidence. Resolve source editions under Q11 before dependent production. The profile, routes, budgets and asset rule are answered (Q12–Q14, Q18; R16, 2026-12-20); calibration examples are selected at production preflight. Class-time pacing stays Q15b.

## Risks / Trade-offs

Omitted concepts during recomposition → account for every source item before build and check the complete coverage map during each review. Inherited errors → verify original claims and record paired corrections in slides and notes. Embedded assets → Q18 (R16) reuses no old-deck image or embedded asset: redraw each diagram natively as editable Bento shapes, preserving its meaning, and record other images as not used. Dense sections → split into additional slides at the approved type sizes.

## Migration Plan

Schedule this deck after author review of 01–03, which R16 (2026-12-20) released together in place of the 03-only pilot. Deck 06 follows them; the supervisor sets the remaining order.

The supervisor applies the exact source-to-future path map once where numbering changes. This run will own `slides/04_secure_system_design.bento.html`, `notes/04_secure_system_design.md`, its editable plan/assets, fresh screenshots and D04 verification rows. Prior run and selected evaluated candidate: none supplied. The integrated source base is a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e; the future production branch/worktree and evidence directory are assigned before launch under the revision brief. Retain superseded evidence and the source baseline; no teaching-file move occurs in this planning pass.

## Execution and verification

All six shared capabilities and D04 requirements apply. Expand `orchestration/verification-scopes.yaml` from the complete source inventory and planned units to actual slide/state IDs, claims, figures and companion entries. Build and render commands come from the `tools/loop/` harness selected under Q13 and are recorded at production preflight. Planning validation is `openspec validate --all --strict`.

Repair every clear finding within scope, including P2s with P0/P1s. Route semantic/coverage/notes findings to the content writer and layout/runtime findings to the builder, with mixed findings to content first. Correct the plan, slides, speaker notes and companion together and check neighbours for the same claim. Count each underlying defect once across judges and retain all affected IDs. Available missing evidence goes to its assigned verifier before escalation.

Follow `orchestration/termination-policy.yaml` including its single `final_p2_pass` after acceptance. Approved Q14 totals are 48 invocations, five main-loop repair rounds, 90 minutes and a ten-minute action limit, with six invocations/ten minutes reserved for that pass and one invocation/five minutes for goldfish/reporting inside them. Freeze approved values before launch. Retain the accepted candidate unless all final-pass keep conditions pass; record checks, targeted fresh reviews, selected deliverable and unfinished clear fixes with stopping bounds. Goldfish follows the selected deliverable after repairs close and is report-only. Author questions cover only scope/spec changes, versions/tools, licensing, contradictory rules or evidence the run cannot produce.

## Open Questions

Q11 and Q15b remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 affects only the lab index and remains outside this deck’s content work. The author has answered rebuild, notes, cover/title, inherited-correction and overlap scope choices; those are implementation responsibilities rather than new permission requests. Production authorization remains separate from this planning approval.
