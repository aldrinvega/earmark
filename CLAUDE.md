# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Earmark: a personal, sideloaded iOS 26+ app that plays audiobooks from an Audiobookshelf server and shows the matching EPUB (from "Pocket Book Studio") with the narrated sentence highlighted; tapping a sentence seeks the audio. `SPEC.md` is the approved spec (objective, capability map, boundaries); `tasks/plan.md` is the phased plan, `tasks/todo.md` the per-task checklist with verification evidence, and `tasks/spike-log.md` / `app-log.md` hold on-phone run results. Status: Phases 1-3 done (alignment spike GO; Audiobookshelf sign-in, Library with covers, player with progress sync, design restyle and the server-side cover picker all work on the phone, Checkpoint D 2026-11-25). Next: `ebook-source` (Pocket Book Studio client, `SPEC-ebook-source.md`), then the reader and the read-along pipeline.

## Build and test

There is no Xcode on the owner's Mac (and this Windows PC has no Swift toolchain), so only the Swift package is tested locally; the app is built only on GitHub's `macos-26` runner.

```
ios/test-local.sh                               # on the Mac: swift.org toolchain, EARMARK_NO_SWIFTDATA=1 swift test in ios/EarmarkKit
ios/test-local.sh --filter ReadAlongCoreTests   # one target/suite/test (any swift test args pass through)
swift test --package-path ios/EarmarkKit        # CI: all targets incl. SwiftData Store
gh run list --workflow ios.yml --limit 5        # CI results; gh run download <id> -n Earmark-ipa for the unsigned .ipa
```

- `.github/workflows/ios.yml` (runs only when `ios/**` changes): package tests, a Release-mode aligner performance test (`EARMARK_PERF=1`, `--filter AlignerPerformanceTests`), then XcodeGen → simulator tests on iPhone SE (3rd generation) → unsigned archive → `.ipa`.
- The `.xcodeproj` is never committed; it is generated from `ios/project.yml` by XcodeGen on CI.
- The `Store` (SwiftData) target and `StoreTests` exist in `Package.swift` only when `EARMARK_NO_SWIFTDATA` is unset, because its `@Model` macros need Xcode.
- Package is Swift 6 language mode, iOS/macOS 26. Tests use Swift Testing.

## Architecture

Logic lives in the `ios/EarmarkKit` package so it is testable without Xcode; `ios/Earmark` holds only thin SwiftUI views and on-device speech/audio code. Target dependency chain:

- `Models` – shared value types (e.g. `SentenceID`), Foundation only.
- `ReadAlongCore` – text↔audio alignment on value types (normaliser, aligner, `AlignmentMap`, spoken timing); no Speech/AVFoundation.
- `EPUBCore` – one XHTML chapter → paragraphs → sentences with stable IDs, the aligner's input.
- `ABSClient` – `actor` over an injected `HTTPTransport`: login/refresh (401 → refresh once), libraries, items, covers (plus server cover search/set), play sessions, sync, progress. Wire shapes in `docs/abs-api.md`.
- `PlaybackCore` – pure playback rules: `BookTimeline` (tracks/chapters), `SkipRules`, `SleepTimer`, `SyncPolicy`, newest-position rule.
- `AppFeatures` – `@Observable @MainActor` view models and UI logic/strings (SignIn, Library, CoverPicker, Diagnostics), Foundation + Observation only.
- `Store` – SwiftData library store (CI-only locally); depends on `Models` only.
- `EarmarkTestSupport` – public-domain fixtures (`Fixtures/`: Pride and Prejudice ch. 3 text, audio clip, hand-checked reference sentence starts, run reports). Never shipped in the app logic, but the app bundles the Fixtures folder as a resource for the on-phone Diagnostics "Align test chapter" screen (see `project.yml`).

The app target (`ios/Earmark`) has the SwiftUI screens (`App/`, `Library/`, `Player/`, `Design/` with theme and `CoverStore`, `Listen/` with `PlayerController` and the Keychain store; design-canvas colours and serif live in `Design/Theme.swift`) and contains the real recognizers (`SpeechAnalyzerTranscriber`, `LegacySpeechTranscriber`, chosen by `DeviceTranscriberChooser`) which feed transcripts into `ReadAlongCore`; alignment quality is judged as the share of sentence starts within 0.5 s of the reference starts. Spike runs on the phone are copied from Diagnostics into fixtures/reports and replayed in tests (e.g. `RecordedSpikeRunTests`).

## Conventions

- Commit subjects start with the module id: `read-along: fix spike run 1 — ...`.
- One type per file, no force-unwraps outside tests, `@MainActor` view models, clients are `actor`s or `Sendable` structs, typed error enum per client mapped to user text in `AppFeatures`.
- Layouts are checked at 375×667 (iPhone SE 3rd gen) first. Use system glass (`.glassEffect`), never hand-made blur.
- **The repo is public.** Never commit tokens, passwords, signing material, or anything copyrighted (fixtures are public domain only); scrub recorded server responses.
- Ask before adding a dependency, changing anything on the Mac's services, sending book text/audio to outside services, or changing the SwiftData schema after first install. Don't touch `~/Projects/glasswing` or `aniyomi-retro` (reference only).
- Isolation trap: closures built inside a `@MainActor` type that system frameworks call on background queues (MediaPlayer artwork, remote commands) crash; build them in `nonisolated` statics and hop back with `Task { @MainActor in }` (see `SystemMedia` in `PlayerController`).
- `.crew/` holds agent working notes and `opencode.json` is an unrelated agent config; neither is app code.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for aldrinvega/earmark (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
