# Integrated baseline verification

Checked 2026-12-16. Authority for baseline selection: course author, R02/Q3.

The selected integrated baseline is `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e` (`a747b8a`), containing merged PRs #4, #5 and #7. The planning branch began at that commit. The former inventory reference was `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`.

All ten deck files were read from both commits with `git show` and compared byte for byte with the working tree. All matched. A path-limited `git diff` between the commits found no differences in `slides/`, `notes/`, `labs/` or `notebooks/`, including historical screenshots.

All 43 inventory records were recomputed from current files. File hashes use SHA-256 of raw bytes. Directory hashes use sorted relative file paths followed by NUL and the raw SHA-256 digest for each file, concatenated into SHA-256. All recorded hashes and 490 baseline slide identities remain valid. Future disposition text changes do not change these source hashes.

These checks establish source identity. They do not establish factual correctness, practical execution, rendering or deck acceptance. Historical source IDs BASE-01–BASE-10 and old slide IDs remain stable; the rebuild coverage map connects them to future slide/state and companion destinations or dated author-approved dispositions.

## 2026-12-20 author change to BASE-07

Commit `b4159d3` on `main`, merged into this branch at `33e0416`, removed the encrypt-and-sign seatwork slide and its notebook cells. Authority: course author, R11/Q24. The deck's Bento JSON was parsed at both commits. The only removed slide identity is `seatwork`; `end` now follows `upgrade`. BASE-07 changes from 66 to 65 slide identities. The baseline inventory keeps the historical `a747b8a` hashes and records the removal in its disposition column. The 08 revision starts from these post-removal identities, recomputed with the same method:

| Path | SHA-256 | Count |
|---|---|---|
| `slides/07_cryptography_hands_on.bento.html` | `fab2b60a2bfabf11d55741f0df36fc4ffe071c717f266c258dea940cc3b18af3` | 65 slides |
| `notebooks/07_cryptography_hands_on.ipynb` | `744ecc448ea19664bd383984814e6084d26819fc07e82d4a1f5e5ed2679379fc` | seatwork cells removed |
| `slides/screenshots/07_cryptography_hands_on` | `bbc337ca11c7430c0b3f6bd5fa43466d8da98482d423b8e49bcb9aa808edceb4` | 65 files |

The removal is a dated author disposition under CP-01, not a coverage gap. No other baseline record changed.

## 2026-12-20 author edit 16f73e2 to BASE-07

Commit `16f73e2` on `main` (“Crypto Hands-On: remove the image exercise and student-directed wording in notes”) is not yet merged into this branch. It was read with `git show` and compared with its parent `33e0416`. It removes the notebook's “Exercise: encrypt an image with ECB and CBC” markdown cell and its `encrypt_image` code cell (zero-based cells 21–22; 68 → 66 cells). In the deck it changes two speaker notes only: `ecb-image` no longer says “The notebook has the same exercise.”, and `openssl` replaces “Run in a terminal (Kali or any Linux/macOS)… Try -showcerts to see the whole chain.” with descriptive wording. Slide identities, visible text and screenshots are unchanged. Authority: course author, consistent with R12/Q25. The 08 revision starts from these identities:

| Path | SHA-256 | Count |
|---|---|---|
| `slides/07_cryptography_hands_on.bento.html` | `b5e55553d991d8dc8fed6a7d2fc3ba9c6327b2d19a9c742f37824649efdeb8b2` | 65 slides |
| `notebooks/07_cryptography_hands_on.ipynb` | `8b9a50c6ec946047f0b59865008bcc6bbc8cb1f963214d87ddd9401fe7ac3782` | 66 cells |
| `slides/screenshots/07_cryptography_hands_on` | `bbc337ca11c7430c0b3f6bd5fa43466d8da98482d423b8e49bcb9aa808edceb4` | 65 files, unchanged |

The `ecb-image` slide keeps its pre-rendered ECB/CBC images as a demonstration. The removed exercise is a dated author disposition under CP-01, not a coverage gap.

## 2026-12-20 R17 restructure of 07/08

R17 (course author) rebuilds both crypto decks from BASE-06, BASE-07 and NOTEBOOK-07. `content-pack/decks/07-08-coverage-map.md` uses the identities above: BASE-06 at `a747b8a` (66 slides) and BASE-07/NOTEBOOK-07 at `16f73e2` (65 slides, 66 cells). On 2026-12-20 the `16f73e2` files were read with `git show` and their SHA-256 values matched this record; this branch's working copies still have the pre-`16f73e2` bytes (deck `fab2b60a…`, notebook `744ecc44…`). No source byte changed in the R17 pass; the ecb-image images are not reused (Q18; regeneration Q28 answered (R19): regenerated).

