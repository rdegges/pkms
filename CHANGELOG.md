# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Dates are the GitHub release dates, in UTC.

## [Unreleased]

## [0.7.0] - 2026-09-13

### Added

- `pkms doctor` has a `lint-config` check that fails when the vault's lint
  config cannot run.
- The `index-complete` lint rule enforces every `[[indexes]]` declaration in a
  profile.
- `pkms profile show` includes the `severity` of each index.

### Changed

- **Breaking:** each `[[indexes]]` entry in a custom profile must set `severity`
  to `error` or `warning`. `pkms` 0.6.0 and earlier cannot load a profile that
  has this field.
- `[[indexes]]` declarations are validated when a profile loads.
- Vault overrides of the `root-canonical-only` rule's `files` list now also apply
  to `root-file-name-case`.

### Removed

- **Breaking:** the `resources-cataloged-in-index`,
  `projects-linked-from-master`, and `recipes-index-links-complete` rules.
  `index-complete` replaces them. Delete their config tables and declare the
  indexes in the profile's `[[indexes]]` instead. See the
  [migration notes](https://github.com/rdegges/pkms/releases/tag/v0.7.0).

### Fixed

- Malformed glob patterns, wrong-typed options, invalid severity values, and
  unknown note types or rule names in lint config now stop the run. They were
  silently ignored before.

## [0.6.0] - 2026-08-18

### Changed

- The `rdegges` profile reports schema failures in meeting and person notes as
  warnings.
- The `rdegges` profile allows `Projects.base` in the vault root.
- The archivist agent never overwrites a note when it creates or moves one, and
  it deletes or rewrites one only on an explicit instruction that names the file.
- The librarian agent names the note that holds a credential and never quotes the
  value.

### Fixed

- The `rdegges` profile's junk-file check now catches Obsidian Sync's
  `(Conflicted copy …)` files.

## [0.5.0] - 2026-08-17

### Added

- The `note-valid-text` lint rule and the `note-text` doctor check reject notes
  that contain invalid UTF-8 or control bytes.
- An on-disk cache for the compiled PDF engine, so extractions after the first
  one are much faster.
- `THIRD-PARTY.md`, with license notices for the embedded PDF engine.

### Changed

- PDF text extraction uses PDFium, compiled to WebAssembly. It reads the embedded
  fonts that Word, Google Docs, and LaTeX produce, and adds about 10 MiB to the
  binary.

### Security

- Build with Go 1.26.6, which fixes six standard library vulnerabilities.

## [0.4.0] - 2026-08-15

### Added

- A Claude Code plugin with two agents (`archivist` and `librarian`) and two
  skills (`cli` and `process-inbox`).
- `pkms profile show` prints a profile's folders, note types, schemas, and
  indexes, with `--json` for agents.
- `pkms mcp` runs a read-only MCP server over stdio with `query`, `lint`, and
  `profile_show` tools.
- `scripts/pkms-sandbox.sh` tries the plugin against throwaway vaults in an
  isolated Claude Code config.

## [0.3.0] - 2026-08-10

### Added

- PDF ingest: the text is extracted into a note and the PDF is stored as an
  attachment.
- Audio and video ingest, with optional `probe_cmd` and `transcribe_cmd` hooks
  for metadata and transcripts.
- Attachment storage by size. Files up to 5 MB go in the vault by default. Larger
  downloads go to a store outside it, and larger local files are referenced in
  place.
- Email attachments are stored with their note. They were only listed before.
- `pkms doctor` has an `asset-refs` check for attachments that were moved or
  deleted.

### Changed

- `pkms ingest <path-or-url>` accepts every file type. Types without their own
  handler become a generic asset note.

### Fixed

- The `date-format-iso` lint rule accepts full RFC 3339 timestamps, so it no
  longer flags every ingested note.

## [0.2.2] - 2026-08-04

### Fixed

- A literal `_` or `*` in ingested text no longer turns into formatting, and bare
  URLs become clickable links.

## [0.2.1] - 2026-08-04

### Changed

- The `para` profile's capture folder is now `_Inbox` instead of `Inbox`, so
  Obsidian sorts it first.

### Fixed

- Bare URLs in ingested notes no longer break because of added backslashes.

## [0.2.0] - 2026-08-04

### Added

- `pkms ingest <path-or-url>` saves a web page or text file as a clean Markdown
  note.
- `pkms ingest` pulls from configured RSS, Atom, and JSON feeds and from IMAP
  mailboxes. Records are deduplicated, and ones that fail validation are
  quarantined outside the vault.
- `pkms secret set` and `pkms secret rm` manage credentials in the OS keyring.
- `pkms auth` sets up Gmail OAuth, with a guide in `docs/OAUTH-GMAIL.md`.
- `pkms doctor` checks the ingest state of each source.
- The `para` profile has an `Inbox` folder and a `clip` note type.

### Security

- Fetches refuse private and link-local addresses and cap redirects, size, and
  time.

## [0.1.1] - 2026-08-03

### Added

- Homebrew install: `brew install rdegges/tap/pkms`.

### Changed

- Releases are built with GoReleaser and ship as archives instead of raw
  binaries.

## [0.1.0] - 2026-08-03

### Added

- `pkms init` scaffolds a vault under git, or registers an existing one with
  `--adopt`.
- `pkms doctor` checks the config, vaults, profiles, and Git setup.
- `pkms lint` checks frontmatter, links, naming, structure, and indexes, with
  `--json` output and `--fix` for unambiguous repairs.
- `pkms snapshot`, `pkms history`, and `pkms undo`, with an optional push-only
  remote.
- `pkms query` finds notes by frontmatter field, text, or backlinks.
- `pkms profile list` and `pkms profile eject`, with built-in `para` and
  `rdegges` profiles.
- One config file for many vaults.
- Binaries for macOS and Linux on `arm64` and `amd64`.

[Unreleased]: https://github.com/rdegges/pkms/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/rdegges/pkms/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/rdegges/pkms/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/rdegges/pkms/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/rdegges/pkms/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/rdegges/pkms/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/rdegges/pkms/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/rdegges/pkms/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/rdegges/pkms/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/rdegges/pkms/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/rdegges/pkms/releases/tag/v0.1.0
