# Spec: ebook-source — Pocket Book Studio client and Textbook matcher

> Status: **DRAFT** (2026-11-25), awaiting approval. Implements the `ebook-source` row of SPEC.md.
> Server shapes are recorded in `docs/pbs-api.md` (verified on the live server).

## Objective
Find the **Textbook** (the Pocket Book Studio EPUB) that belongs to a **Book** (the audiobook), download it, and keep it
on the phone. No UI beyond what `AppFeatures` models need. New target `EbookSource` (Foundation only, depends on `Models`).

## Surface (first slice)
| Need | How |
|---|---|
| List Textbooks | `GET /api/books` → `[PBSBook]` (`folder`, `title`, `author`, `source?`); entries without `source` dropped |
| Download an EPUB | `GET /source/<source>` → `Data` (whole file, no range, no HEAD) |
| Match to a Book | `EbookMatcher.match(book: title+author, in: [PBSBook]) -> Match` |
| Remember it | `TextbookCache` protocol (`save/load/remove` by `source`); app stores files in Application Support |

Upload (`POST /api/upload`) is out of the first slice.

## Matching
Pure function, no network. Normalise both sides (lowercase, fold diacritics, drop punctuation, drop subtitles after `:`
or ` - `, drop leading "the/a/an", strip "Dr."/"Mr." etc. from authors, split authors on `&`/`and`/`,`).

Result: `.exact(PBSBook)` (title equal and an author overlaps, or title equal and one side's author is empty),
`.likely([PBSBook])` (title equal after dropping subtitle, or one title contains the other with matching author; user
confirms), `.none`. Never auto-link on `.likely`. A manual override (Book id → `source`) is stored by the app and wins.

## Design
- `PBSClient` is an `actor` over the same `HTTPTransport` protocol as `ABSClient` (shared type moves to `Models`,
  or `EbookSource` takes its own tiny copy: decided in implementation; no behaviour change to `ABSClient`).
- Typed `PBSError` (unreachable, notFound, decoding, server(status), notAnEPUB). `notAnEPUB` = body does not start with
  `PK` (zip magic). User text lives in `AppFeatures`.
- Base URL comes from Settings; first guess is the Audiobookshelf host's tailnet name is **not** reused: the owner enters
  the Pocket Book Studio address (kept out of the repo).
- Downloads: whole file in memory (typical < 5 MB), written atomically.

## Testing
Decode a scrubbed recording (synthetic titles); optional `source`; matcher table tests (subtitles, "&" authors,
diacritics, empty author, near-miss titles such as a workbook companion must not be `.exact`); `notAnEPUB`; 404;
cache round-trip with a temp directory. Live check gated by `EARMARK_PBS_URL`. Coverage ≥ 80%.

## Boundaries
- Ask first: new dependencies; anything that changes Pocket Book Studio (upload, new endpoints).
- Never: commit the server address or any book file; send book content anywhere but the owner's Mac.

## Open questions
1. Should Pocket Book Studio also store the Audiobookshelf item id on upload (removes guessing)? Needs a change on the
   Mac side, so **not** done without approval.
2. "The Official Dopamine Nation Workbook" and similar companions: treated as different titles (no auto-match).
