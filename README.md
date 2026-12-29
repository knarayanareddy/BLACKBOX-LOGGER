# BLACKBOX-LOGGER

**Design specification for a privacy-first, fully local, always-on "flight recorder" for desktop activity.**

> **Status: design only.** This repository contains one engineering design
> document (`BlackBoxLogger.md`) and no source code, tests, build, or CI.
> The features below are planned, not implemented.

## Problem

Knowledge workers lose context when a crash destroys unsaved work, a bug
appears once, or a terminal command has an unexpected result. Manual screen
recorders keep unencrypted files, need manual start/stop, and are not
searchable. BlackBox Logger is specified as an always-on local ring buffer for
screen frames, window focus, input events, and clipboard changes, with search
and replay.

## Planned architecture

| Area | Plan in the design document |
|---|---|
| Desktop shell | Tauri desktop app with a Rust backend and Svelte dashboard |
| Capture | Multi-monitor screen capture (H.265, 5 FPS, 720p default), window/app tracking, input events, clipboard polling |
| Storage | Rolling encrypted segment files (`.bbv`), encrypted thumbnails (`.bbt`), SQLCipher-encrypted SQLite database |
| Encryption | AES-256-GCM on stored artifacts; Argon2id master-key derivation; OS keychain for key material |
| Search | Local Tesseract OCR every ~5 seconds on changed frames, indexed with SQLite FTS5 |
| Replay | Timeline scrubbing, seek across segments, event overlay, clip export to MP4/MKV |
| Integration | System tray with pause/lock, autostart, configurable skip/redact lists |

The design also covers concurrency limits (bounded channels and frame drops),
resource caps (default 5 GB disk, CPU budget), the `.bbv` format, error
handling, platform support, and a phased rollout plan.

## Security and privacy notes

- The planned capture and storage path has **no network code**. Cloud sync,
  upload, remote viewing, and web access are explicit non-goals.
- The design treats captured screen, OCR text, clipboard, and input data as
  sensitive. Storage is specified as encrypted at rest, with secret material
  wiped from memory when the vault is locked.
- Sensitive contexts (password managers, private browsing, configurable app
  and window-title patterns) are meant to be skipped or redacted by default.
- Input capture is specified to keep aggressive redaction defaults. Treat any
  future implementation as high-risk until redaction, key management, and
  threat boundaries in the design are reviewed and tested.
- When implementing, never put keys or passphrases in source, logs, or config
  files. Keep the capture path free of telemetry and network clients, and make
  the vault lock state fail closed for all write paths.

## Using the design document

Read [`BlackBoxLogger.md`](BlackBoxLogger.md) for the full design: vision,
goals and non-goals, system architecture, module breakdown, data models, Tauri
command and event API, cryptography and key management, `.bbv` format, OCR and
search pipelines, replay, privacy/redaction, threat model, storage, testing,
packaging, performance targets, and milestones.

## Next steps

1. Review the security model and threat boundaries before writing code.
2. Build a minimal capture → encrypt → segment → prune pipeline for one platform
   and prove resource limits and graceful degradation.
3. Add encrypted metadata, OCR/FTS search, timeline UI, and replay incrementally
   with tests for redaction, key handling, and corrupted segment recovery.
4. Add CI and a reproducible packaging path only after code exists.
