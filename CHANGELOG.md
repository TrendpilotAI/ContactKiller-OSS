# Changelog

All notable project changes will be documented here.

The project intends to follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and semantic versioning once stable public interfaces exist.

## [Unreleased]

### Added

- Beads issue tracking (`.beads/`, `AGENTS.md`, `CLAUDE.md`) with a guarded way to publish ticket data: `scripts/bd-push.sh` scans the whole tracker and its Dolt history before pushing, and the `Beads export scan` workflow re-scans the published data on pull requests, on `main`, and daily. The audit log is append-only and checked in CI.
- `check-public-release.ts` gained a ticket-data scan mode and its own tests, and CI runs the Beads script tests alongside the existing source-tool tests.
- The ActiveGraph replay tests can run against PostgreSQL through `CONTACTKILLER_TEST_POSTGRES_URL`, and CI runs them against PostgreSQL 16 as well as SQLite.
- `packages/activegraph-surrealdb`: an installable SurrealDB backend for ActiveGraph 1.13. It contains:
  - `SurrealEventStore`, an EventStore with run metadata, snapshots and fork;
  - `SurrealGraphStore`, a durable GraphStore projection;
  - a shipped SurrealQL schema with an idempotent `apply_schema()`;
  - `open_surreal_store()` for ws, wss, http, https, `mem://` and `surrealkv://` URLs.

  Appends and truncation compare the run head inside a SurrealQL transaction and raise ActiveGraph's `ConcurrentWriterError` on a stale writer or a commit conflict. The upstream EventStore and GraphStore conformance suites pass unmodified. A new CI job runs them against a real SurrealDB server.
- `.agents/skills/activegraph-surrealdb`: an agent skill for installing, configuring and testing the adapter.

### Changed

- `Beads export scan` (`.github/workflows/beads-export.yml`) is now a non-blocking, manual-only (`workflow_dispatch`, `continue-on-error: true`) advisory workflow with its automated issue-alert job removed so Beads tracker drift never blocks PRs or turns `main` CI red. Public-release, append-only audit log, and secret checks in `.github/workflows/ci.yml` remain required.
- CI cancels superseded runs only for pull requests, not for pushes to `main`.

- The web prototype now persists to SurrealDB. Accounts and sessions use SurrealDB record access, tenant isolation is enforced by owner-scoped table permissions, and provider OAuth tokens are encrypted by the application before storage. Supabase was removed; a `/login` screen was added because the prototype previously relied on an externally established session.
- Replaced the Postgres migrations in `web/supabase/` with SurrealQL migrations in `web/surreal/migrations/` and a local SurrealDB `compose.yaml`.
- Google import now matches only on exact identifiers and never overwrites: it fills empty fields, files conflicts for differences, leaves `is_financial_advisor` and existing Google links alone, and skips ambiguous matches.
- Google sync refreshes expired access tokens from the stored refresh token.
- Sign-up is off by default and enforced by the database (rolling the gate back leaves it closed); every state-changing route checks the request origin, and JSON bodies are size-capped.
- iCloud import follows the Google rules: it matches on the vCard UID, exact email or valid phone, fills empty fields, files conflicts instead of overwriting, imports contacts that share an email separately, and reports every card as created, matched, skipped, or errored. A failed sign-up now gives the same generic message for every cause.
- Phone matching includes the extension, rejects values that are not just a number, and a card whose id points at one contact but whose email or phone point at another is skipped. Cards without a UID no longer store a throwaway link.
- Phone match keys are stored with each phone (`phone_key`, migration 0007) and matching uses only stored keys. Google's `canonicalForm` is trusted only for values that are phones to begin with and whose digits agree with it. Phones that predate the migration have no key and are keyed once the next time an import runs: iCloud and manual rows get the plain US reading, but a bare number (no leading `+`) on a contact that came from Google is stored as not keyable instead, because Google's canonical form for it was not kept and the US reading could be wrong. Acceptable for prototype data; those old Google phones simply stop being match keys. The backfill write is guarded so it never overwrites a row that was keyed or edited after it was read, and rolling back 0007 now clears the stored keys so re-applying recomputes them. A canonical form Google supplies that cannot be validated only falls back to the US reading when its country code is 1; otherwise there is no key. Editing a phone's raw text clears its key so it is recomputed.
- iCloud phone values are no longer reduced to digits before matching (which could turn "867-5309 x201" or "Office: 201-555-0123" into another person's number); the raw value is stored and matched. Phone values already imported by an earlier version were stored in the reduced form and are not migrated, which is acceptable because this repository only holds prototype data.
- UID-less cards that cannot be told apart from an earlier import are skipped and reported instead of duplicated, and never merge into a contact that already has a provider link. Google's `canonicalForm` is preferred when building phone keys.
- The Google OAuth `state` is now signed for the user who started the flow (HMAC over a nonce, issue time and user id, with a ten-minute lifetime), and the callback rejects, before exchanging the code or storing anything, a session belonging to a different user. Previously signing out and in as another account mid-consent stored the first account's Google tokens under the second.
- Contact pagination cursors keep nanosecond precision; a cursor rounded to milliseconds could skip contacts that shared a millisecond.
- A provider identity is unique per user. Google contacts that share an email are imported separately and flagged for review rather than skipped or merged.

### Fixed

- Reopening an ActiveGraph run with `open_runtime` or `replay_runtime` no longer appends a `pack.loaded` event when the log already records the pack at the same version. Each boot used to grow the event log by one event and advance the run head, so on ActiveGraph 1.12 and later a second process opening the same run could fail with `ConcurrentWriterError` before writing anything. A pack missing from the log, or recorded at another version, is still loaded and recorded.
- vCard import now reads property values instead of whole property lines and accepts LF line endings.
- Conflict resolution only applies a fixed set of contact columns, and the conflict view reads the stored source labels.

## [0.1.0] - 2026-08-30

### Added

- Apache License 2.0 and public governance documents.
- Public capability, architecture, integration, privacy, development, and testing guides.
- Synthetic-data contribution boundary and issue templates.
- Open-source product website.

### Changed

- Reframed the project as experimental, evidence-first reconciliation rather than a completed bidirectional-sync platform.
- Separated implemented, experimental, and planned capabilities.

### Removed

- Private operational audit content and competitor research from the public release snapshot.

### Security

- The public release is built from an exact allowlisted snapshot in a new root history; internal refs and private source data are excluded.
