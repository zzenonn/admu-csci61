# Labs and lecture companions

Every deck has a lecture companion in presentation order, including accepted pilots and talks without software labs. Speaker notes do not replace it. Use [the README template](../templates/content-pack/lecture-notes/README.md) for explanations, practical steps, verification limits and references.

## Verify the environment before writing results

Bind one exclusive lab environment to each active deck. Record OS/release, architecture and CPU features, CPU/RAM/disk, versions, user privileges, network needs, datasets and inherited state. A cloud machine can verify guest commands but cannot prove a local hypervisor or ISO installer was exercised.

Check the official support matrix for the complete software pair or stack. “Latest” is not a compatibility guarantee, and a newer runtime is not necessarily supported. If a selected version is stale or unsupported, present evidence, alternatives and a recommendation. Apply an author-approved substitution before freeze; keep the software rationale beside the setup steps.

HEAD-check each download URL, following redirects, and record the final location, response and check date. If a host rejects HEAD, use a bounded retrieval or documented official listing to establish availability and state the fallback. Availability does not verify file integrity: check the downloaded file against the official checksum/signature when the procedure calls for it. A link to a checksum file is not a completed checksum comparison.

## Walk the notes literally

Run the numbered learner steps in order, as the documented user and from the documented working directory. A privileged management channel may run as root; explicitly enter the learner context where needed. Capture commands, stdout/stderr, exit status, relevant environment and timestamps.

Prefer configuration files or plainly quoted input over multiple nested shell layers. Review the resulting file and its owner: a command that returns zero can still write malformed configuration or give it to the wrong user.

Run the documented defaults first when investigating a resource failure, under a finite timeout. Record the failure and only the tuning actually verified on the target host. A successful run on a larger machine does not validate the minimum-memory procedure. Confirm required daemons and readiness, not just that a start command returned.

Check outputs as well as exit codes. A failed extraction can leave an empty file that compares equal to another empty file. Verify expected nonempty data and relevant invariants before claiming a successful comparison.

Draft observed output from retained transcripts. Label instructor demonstrations as such, and tell learners where their timings, hostnames or identifiers will differ. Sanitize private identifiers in teaching excerpts while retaining the original evidence in its authorized location. Illustrative numbers may explain a concept if clearly labelled; they cannot stand in for measured results.

## Build a readable companion

For each teaching slide, explain the assertion, visual relationships, example, caveat and transition. Link short cover/divider entries to their narrative purpose. Keep the same terms and source support as the slides.

Practical sections include:

- Prerequisites, exact versions and host requirements, including CPU features.
- Verified downloads, integrity checks and installation steps.
- Literal commands with user, directory and relevant environment.
- Actual output excerpts, what to inspect, and verified failures/fixes.
- Resource usage where claimed, shutdown/cleanup, and unrun branches.

Retain useful factual citations and required asset credits. Keep production lineage and old-deck references in source records or metadata. The academic judge reviews the companion with the deck, lab files and transcripts.

## Bound the claims

Mark a managed-service comparison as conceptual or not run when credentials, budget or the selected environment are unavailable. Explain what public documentation supports and what still requires execution. Do not invent console screenshots, outputs or successful authentication.

A host reused from an earlier deck needs a new state check. If the notes promise a clean installation, verify a clean installation or state that this part remains unverified. Separate public reproduction steps from private operational bindings.

Before saying the notes are complete, compare the slide inventory with notes folders and slide-ID headings. Read the content, not just file existence or word count. Backfill missing pilot notes from approved deck/source/lab evidence, and verify any new command claim before adding it.
