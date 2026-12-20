# Secure System Design

## Purpose

Rebuild secure system design with preserved principles, controls and access models, followed by operational IAM that connects identity maintenance and federation to software implementation.

R08–R10, dated 2026-12-20, authority course author; sources BASE-04, BASE-08/p49–p50 (SSO/PAM), NIST-IAM, SAML-CORE, OAUTH2 and OIDC-CORE. R08 supersedes A06's placement. Former unimplemented D04-01/D04-02 move to D06-06/D06-08; their IDs are retired.

Baseline preservation uses content-pack/baseline-inventory.csv at a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e. Shared standards apply to the whole rebuilt deck; R03 includes legacy corrections and a complete slide-order companion. This specification plans a future rebuild from scratch and authorizes no teaching-file edits now. Source slide numbers identify coverage anchors, not fixed final positions.

## ADDED Requirements

### Requirement: Baseline concepts accounted for in the rebuild [D04-03]

The rebuild SHALL use BASE-04, including all 57 source slide identities, as source material under CP-01. Every concept, example, qualification, visual meaning and practical outcome SHALL be kept or have an explicit author-visible disposition. Removals and semantic replacements SHALL have recorded author approval. Approved additions SHALL be integrated into the relevant teaching sequence.

#### Scenario: Compare the rebuilt deck with its source

- **WHEN** the rebuilt deck and companion are compared with BASE-04 and the outline
- **THEN** every source item maps to stable candidate slide/state and companion destinations or a dated author-approved disposition; the coverage map records keeps, moves, corrections, additions and replacements, and missing required meaning blocks acceptance.
- **AND** factual corrections retain source evidence and explain the changed claim; splitting or combining source slides preserves every required concept and its prerequisites.
- **AND** the map includes BASE-08/p49 SSO and p50 PAM with their 04 destinations and explicit removal handoff in the R18 09 coverage map.

### Requirement: Rebuilt deck and complete companion meet shared standards [D04-04]

The deck SHALL be rebuilt from scratch to the shared design, accuracy, visual, runtime and review standards. Its lecture companion SHALL explain every slide in presentation order. The rebuild SHALL resolve editable trust/control diagrams and verified design explanations within the approved scope.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles/kickers, editable visuals, numeric contrast, readable type and recap–End closing satisfy the shared standards, and inherited/new claims agree with sourced speaker and lecture notes.
- **AND** all required candidate scopes have fresh evidence; each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks. Run-close evaluation follows DR-03/DR-04 after the candidate loop.

### Requirement: General design and preserved Secure Access [D04-05]

The deck SHALL teach general secure design with no AI content. Its Secure Access sequence SHALL preserve the reference monitor, security/access models and MFA from BASE-04/p36–p51. The rebuild SHALL correct p49's MFA title and consolidate p50's duplication of p39 with explicit source mappings.

#### Scenario: Inspect the retained access foundations

- **WHEN** the rebuilt plan and companion are compared with the source
- **THEN** the reference monitor, Bell-LaPadula, Biba, Brewer-Nash, HRU, Graham-Denning, access matrix, MAC/DAC/NDAC/RBAC/rule/attribute models and MFA retain their concepts and visual meaning.
- **AND** the MFA title matches its content, both p39 and p50 map to their preserved subject/privilege meaning, and 04 contains no AI examples, diagrams or teaching; those applications belong in 06 under R08.

### Requirement: Identity lifecycle and access recertification [D04-06]

After the access-control models and MFA, the deck SHALL add a short operational IAM part covering joiner/mover/leaver provisioning and deprovisioning, periodic access reviews and recertification. It SHALL connect these operations to approved access and continued business need.

#### Scenario: Review access through a person's lifecycle

- **WHEN** the lifecycle example follows a person joining, changing responsibilities and leaving
- **THEN** the slides and companion explain approved initial access, removal of obsolete privileges during a move, deprovisioning on departure, and periodic review that revalidates or removes access with an accountable reviewer.
- **AND** the explanation cites NIST-IAM AC-2 and AC-6(7), keeps review frequency organization-defined, and appears before evaluation criteria.

### Requirement: SSO, privileged access and conceptual federation [D04-07]

Operational IAM SHALL include SSO and PAM moved from BASE-08/p49–p50 and a conceptual comparison of SAML, OAuth 2.0 and OpenID Connect. It SHALL identify authentication and authorization roles and the meaning of assertions/tokens, with a forward link to 05 JWT.

#### Scenario: Distinguish identity and access assertions

- **WHEN** the comparison of the three federation-related technologies is reviewed
- **THEN** SAML identity-provider/service-provider roles and authentication/attribute/authorization-decision statements are explained; OAuth's authorization server authenticates the resource owner and obtains authorization for limited resource-server access, without defining end-user authentication for the client; OpenID Connect adds end-user authentication and an ID Token.
- **AND** SSO reuses authentication while services still apply access policy; PAM manages privileged access under least privilege; an ID Token is distinguished from an access token, and access tokens are not assumed to be JWTs.
- **AND** the source map retains the moved SSO/PAM identities and R18 09 handoff; the explanation links to 05 JWT without adding a protocol implementation practical.
