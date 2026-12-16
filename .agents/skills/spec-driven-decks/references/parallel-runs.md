# Parallel deck runs

Use parallel runs when deck scopes and write ownership can be separated. The supervisor sets concurrency from measured worker capacity, model limits and lab requirements. A small coordination host may need a separate worker for browser rendering and multiple agents.

## Prepare a worker

Record the worker's OS/architecture, CPU/RAM/disk, tool versions, authenticated role routes and render dependencies. Use the project's supported identity mechanism; copy only necessary non-secret configuration. The worker needs read access to approved inputs and write access to assigned worktrees/evidence, not the supervisor's publishing credentials.

Check network access to the model provider, package repositories and source sites. An instance that starts successfully may still lack usable egress or remote-management access. Keep operational addresses and resource IDs in the project's private inventory, not reusable briefs.

Load required environment variables through the actual noninteractive launch path. An interactive shell startup file may return early and leave the worker unauthenticated. Transfer inputs first and confirm they arrived; launch in a separate operation. A transfer timeout does not establish whether a later command ran.

Within the authorized preflight allowance, make a trivial call through each selected model route and render a small approved artifact with the pinned theme. Check architecture-specific browser dependencies, fonts and structured findings. Record preflight usage separately. Freeze production runs only after routes and tools work.

## One deck, one worktree

Each active deck has its own branch, worktree, run/evidence directory, status record and question file. Give each render/check invocation its own output directory too. Create the worktree from the supervisor's selected integrated commit and record that commit. Reusing a branch from an aborted run retains its stale changes; a fresh run needs the explicitly selected baseline.

| Owner | Writable scope |
|---|---|
| Deck worker | Its slide sources, assets, notes, lab files and per-deck change |
| Shared planning writer | Assigned outline, structure, standards and unowned changes |
| Supervisor | Integration, shared policy/tooling between runs, questions and delivery |
| Judges | No repository writes; reports captured by the harness |

Choose one verification-map strategy before launch: separate per-deck fragments assembled by the supervisor, or explicit requirement-prefix/row ownership in the shared CSV. Other shared files have one writer. “Both can edit different sections” is not enough when an automated writer may rewrite the whole file.

If the worker cannot pull from the hosting service, the supervisor can synchronize the selected integrated commit to a dedicated base ref. Refresh it after every integration; future worktrees use that ref. Existing runs retain their frozen baseline until a planned revision.

## Labs and shared services

Give each active practical one exclusive lab box or equivalently isolated environment. Isolation includes users, data, ports, daemons and resource limits. Two deck worktrees do not isolate a shared database or service.

A finished deck's environment may be reassigned after its owner stops, evidence is retained and the next owner verifies the inherited state. Record whether the next procedure starts from a clean installation or depends on the earlier setup. See [labs-and-notes.md](labs-and-notes.md).

## Integrate deliberately

Before merging under project authorization, the supervisor checks the branch diff against ownership, the terminal report against candidate hashes, and the selected artifact against the committed files. Preserve partial work as unverified. A useful stopped candidate may be integrated for author review, but integration does not make it accepted.

For verification-map conflicts, start from the integrated file and replace only rows owned by the incoming deck, in their intended position. Preserve unrelated rows, scenario IDs, quoting and line endings. Verify that no row was lost or duplicated. Avoid whole-file “ours/theirs” resolutions.

Run the project's specification checks and affected build/render checks after integration. A changed shared theme value requires every affected built deck to be rendered. Collect the exact report, full-resolution index and label-free author sheets before disposing of the worker.

## Stop a run safely

Record session/process-group ownership at launch. When a run is superseded or timed out:

1. Reuse existing authority to stop that run; seek approval only if the action exceeds it.
2. Stop its owning session or supervisor first, so it cannot respawn children.
3. Stop only the recorded child process group. If process matching is unavoidable, inspect exact commands and restrict matching to the intended executable, user and run.
4. Verify the session and children have exited. Retain their logs and partial artifacts as unverified.
5. Preserve the old evidence directory and branch; create a new run from the selected baseline.

An unanchored command-line match can select the remote shell carrying that same search string and kill the shell instead of the target. Prefer recorded process identifiers and groups. Resource termination is a separate action: check retention and existing authority, identify the exact resources, then verify their stopped/terminated state. Stopping an orchestrator alone does not stop lab costs.
