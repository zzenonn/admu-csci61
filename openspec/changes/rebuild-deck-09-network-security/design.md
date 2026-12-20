# Design: Rebuild 09 Network Security

## Context

See proposal.md for the change in teaching purpose. BASE-08 has 65 source slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`; its SHA-256 still matches the inventory. R18/Q34 (2026-12-20, course author) supersedes the old all-content sequence. The approved brief authorizes one writer's planning and small local commits, with no subagents, deck/notes/lab edits, construction, rendering, judges or servers.

## Goals / Non-Goals

Use the prior networking course as a prerequisite and organise the security explanations around trust and enforcement boundaries. `content-pack/decks/09-network-security.md` defines 40 stable planned units, eight parts and eleven editable diagram contracts. `09-coverage-map.md` records all 65 source dispositions and the 23 whole-slide cuts for author sign-off.

The deck contains no AI, software demo, student ask, separate remote-access section, cloud section or new incident story. Existing labs remain linked resources. No content is silently removed merely to reach a slide count.

## Decisions

1. **Security story with a single recap.** Reusing the old slide order would repeat the networking prerequisite and conflict with R18. Use U02 for controls by layer, U03–U08 for local trust and the endpoint payoff, U09–U13 for channels, U14–U15 for their system limits, U16–U21 for layered controls, U22–U24 for zero trust, U25–U34 for edge threats then solutions, and U35–U39 for the retailer case and recap. Cover and End bring the total to 40. Do not insert divider slides or a product catalogue without updating the budget.
2. **Protection endpoints are visible.** F01–F06 distinguish a path, an address, a peer identity and a protected channel. DNSSEC and DoH/DoT occupy different brackets. HSTS is browser policy, with first-contact limits. TLS 1.3 uses a certificate-authenticated example linked to 08; do not reuse old p16's HTTP/transported-session-key cartoon. IPsec, WireGuard and Wi-Fi terminate at their labelled peers. This comparison preserves the purpose of p20–p22/p26/p53 without repeating encapsulation instruction.
3. **Controls follow channel limitations.** 04's BASE-04 p14–p21 supplies defence in depth. F07 combines DMZ, network and workload policies with device admission; F08 separates decisions from enforcement. Cloud is a workload placement example. SSO/PAM stays in 04 under R09; vendor risk management stays in 03 under R13.
4. **Edge problems precede the controls.** Separate reflection/amplification from direct distributed requests. Explain upstream capacity and application abuse over TLS before showing rate limits, provider controls, scrubbing, anycast, CDN and WAF placement. F09/F10 show direction, bottlenecks and termination without configuration recipes. Omit the unsourced “most DDoS” assertion pending Q35; CISA supports “often”, not a population-wide majority.
5. **Retain the selected case with attribution.** Consolidate p54–p64 into U35–U38. The 2014 Senate report relies on contemporary reporting and explicitly qualifies parts of the sequence. Replace “vendor default passwords” with reported stolen credentials; do not invent a verified BMS route. Mark F11 as an illustrative control model. Attribute warnings and compliance claims rather than treating them as direct forensic observations. End this case before the three-takeaway recap.
6. **Claim and source identity are separate from acceptance.** NET-01–NET-31 record exact passages and limits in `source-verification.md`; external response hashes and source occurrences identify what was read. D09 scenarios and CA-01 rows specify how future claims, diagrams and notes are checked. HTTP 200 alone is insufficient; empty/generic pages are failed evidence. NET-18 remains UNKNOWN pending an authoritative VLAN-hopping source; it cannot disappear from the production scope.
7. **Native editable explanations.** Q18/R16 forbids reusing old embedded assets. Original shapes, arrows and text replace retained diagram meanings, with source citations but no copied artwork. Every Uxx receives a matching companion heading at production. No companion is authored in this planning pass.

## Risks / Trade-offs

- Forty slides reduce repetition but may still need classroom pacing → leave Q15b open; preserve requirements if readable content needs a documented split.
- Simplified channel diagrams may imply unlimited protection → mark each endpoint, identity basis and plaintext boundary, and pair the diagram with its stated limit.
- The source case overstates certainty → use NET-29–31's attributed facts and an illustrative topology; never restore unverified defaults/BMS claims from the old artwork.
- Incidental off-outline cuts may surprise the author → Q36 exposes every whole-slide and partial-topic removal, including PGP/S/MIME and voice material, with the approved-outline rationale.
- Missing factual evidence → Q35 tracks VLAN detail and DDoS prevalence; production obtains evidence or returns the affected wording/scope decision to the author. Required VLAN content stays blocking until supported.

## Migration Plan

This pass changes specifications only and retains BASE-08 bytes. No path rename is performed. The future supervisor applies `content-pack/restructure-map.md` once and assigns `slides/09_network_security.bento.html`, `notes/09_network_security.md`, the canonical plan and evidence paths. The 04 handoff is now recorded as planned removal from 09, superseding its earlier promise to preserve all other remote-access material. 08-to-09 and 09-to-10 handoffs are reconciled in the outline and verification rows.

Production remains scheduled after author review of 01–03 under R16, with its own go, evidence directory, freeze and environment. All shared standards apply. Use the pinned theme and approved profile, 48 invocations/five main-loop repairs/90 minutes/ten-minute actions, including final-P2 and goldfish reserves. Repair clear findings at every severity with paired slide/notes and neighbouring-claim checks. Run the reserved final P2 pass under the frozen policy and report-only goldfish after repair closure. No current production candidate or acceptance exists.

## Open Questions

Q35: obtain the missing VLAN source and resolve the brief's unsourced DDoS majority assertion. Q36: itemised author sign-off on cut/rewrite/move dispositions; outline approval already exists as Q34. Q15b: pacing. Q10: existing Lab 01 index link. Q26 concerns historical End wording elsewhere; 09 plans a sign-off with no audience question. Shared source/version and runtime bindings are rechecked at production freeze; no additional production permission is inferred from this planning work.

Planning verification: `openspec validate --all --strict`, complete source-row and unit counts, YAML/CSV parsing, scenario/verification-map correspondence and allowed-path diff inspection. These checks establish planning coherence only.
