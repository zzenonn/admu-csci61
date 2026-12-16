# Integrated baseline verification

Checked 2026-12-16. Authority for baseline selection: course author, R02/Q3.

The selected integrated baseline is `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e` (`a747b8a`), containing merged PRs #4, #5 and #7. The planning branch began at that commit. The former inventory reference was `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`.

All ten deck files were read from both commits with `git show` and compared byte for byte with the working tree. All matched. A path-limited `git diff` between the commits found no differences in `slides/`, `notes/`, `labs/` or `notebooks/`, including historical screenshots.

All 43 inventory records were recomputed from current files. File hashes use SHA-256 of raw bytes. Directory hashes use sorted relative file paths followed by NUL and the raw SHA-256 digest for each file, concatenated into SHA-256. All recorded hashes and 490 baseline slide identities remain valid. Future disposition text changes do not change these source hashes.

These checks establish source identity. They do not establish factual correctness, practical execution, rendering or deck acceptance. Historical source IDs BASE-01–BASE-10 and old slide IDs remain stable; the rebuild coverage map connects them to future slide/state and companion destinations or dated author-approved dispositions.
