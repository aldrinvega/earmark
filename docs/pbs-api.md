# Pocket Book Studio API (as the app uses it)

Recorded 2026-11-25 from the running server (`ui/server.py`, Python `BaseHTTPRequestHandler`). Read-only checks; no host,
titles of the owner's library or file contents are kept here. Reached over the tailnet at
`https://<mac>.ts.net:8765` (HTTPS via `tailscale serve`); no login.

## `GET /api/books`
JSON array, one object per book folder (sorted by folder name):

| Field | Type | Notes |
|---|---|---|
| `folder` | string | `<Title> - <Author> (11.6 x 15.7 cm)`; unique |
| `title` | string | editable on upload |
| `author` | string | **can be empty** (a stray non-book folder shows up with `""`) |
| `pdf`, `pages`, `size_cm`, `spine_mm`, `files`, `screen` | | print-pocket-book data; the app ignores them |
| `source` | string, **optional** | id of the original EPUB; **absent** for entries made without an upload (e.g. a stray folder) |

Entries without `source` have no EPUB to read: skip them.

## `GET /source/<source>`
The original EPUB (repaired, with its cover): `200`, `Content-Type: application/epub+zip`, ~0.3 MB typical.

- **No `HEAD`** (`501`). Use `GET`.
- **No range support**: a `Range` request still returns `200` with the whole file. Download in one piece.
- No ETag/Last-Modified checked; cache by `source` id (it is a content hash-like random id, stable per upload).

## `POST /api/upload`
Multipart upload that runs the pocket-book pipeline. Not used in the first slice; shape to be recorded when needed.

## Unknown / not done
- Whether `source` ids change if a book is re-converted (assume stable; cache keyed by `source` plus the `folder`).
- Nothing records the Audiobookshelf item id (SPEC open question 5): matching is by title and author.
