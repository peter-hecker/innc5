# Changelog

All notable changes to **innc5** are documented in this file.

## [Unreleased]

### Security
- **Patched `serde_json` & Replaced Yanked `serde`:** Updated `serde` (`1.0.229` → `1.0.230`) and `serde_json` (`1.0.120` → `1.0.157`) to address `RUSTSEC-2026-0650` and `RUSTSEC-2026-0659`.

### Changed
- **MSRV & CI Audit Gate:** Aligned declared MSRV in `Cargo.toml` and CI to Rust `1.91` (matching `notify-types`) and granted `checks: write` to the `cargo-audit` CI job.

## [0.11.0] - 2026-12-19

### Added
- **Project License (`LICENSE`):** Added explicit freeware/source-available `LICENSE` file (free for personal and commercial use; no resale or redistribution of modified versions without permission), referenced via `license-file = "LICENSE"` in `Cargo.toml`, packaged in release tarballs, synced to the public repo, and declared in the Homebrew formula.

### Changed
- **Centralized Input Ownership (`InputOwner`):** Unified keyboard, paste, mouse, notification visibility, and focus-indicator precedence under a single `App::input_owner()` model (`src/app/input.rs`), replacing duplicated overlay boolean chains across input, mouse, notices, and UI rendering.
- **Safer Conflict Resolution Controls:** Removed bare single-letter hotkeys (`r`, `s`, `c`, `q`) from `Dialog::Conflict`; `Enter` continues to default safely to **Skip**, **Replace** requires explicit button selection (`Tab` + `Enter`), and `Esc` cancels.
- **Faster Large-Directory Pane Rendering & Sorting:** Added a reusable batch `datetime::Formatter` (`src/datetime.rs`) and per-directory `TimestampCache` (`src/app/pane.rs`) built on the background listing thread, restricted Full-pane rendering to the visible row window (`src/ui/panes.rs`), skipped obscured pane/menu drawing under full-screen overlays (`src/ui.rs`), and precomputed lowercase sort keys in `src/fs.rs`.
- **Multi-Instance Startup, Config Fallback & Readable CLI Errors:** Launching a second `innc5` instance while another owns the session store now opens cleanly in temporary-session mode (`| temp sessions` header indicator) without modifying the primary store; malformed `appearance.json` falls back to defaults while preserving the original file untouched; CLI startup errors print concise `Display` messages with path context instead of `Debug` structs.
- **Lower Idle & Streaming Session Overhead:** Separate `--attach` windows now track `(screen_revision, prefix, colors)` to eliminate idle screen formatting and JSON serialization (`src/terminal/attach.rs`), and live PTY screen checkpointing is throttled to 3 s while metadata/note edits remain at 500 ms (`src/terminal/lifecycle.rs`).
- **Native Atomic Rename & Metadata-Preserving Copy (`ops`):** Moving/renaming on the same filesystem now uses atomic no-clobber native renames (`renameatx_np` with `RENAME_EXCL` on macOS, `renameat2` with `RENAME_NOREPLACE` on Linux, and TOCTOU-checked `fs::rename` on explicit Replace), preserving inodes, hardlinks, `mtime`, `xattrs`, ACLs, and O(1) directory moves — including case-only renames (`Foo` → `foo`) on case-insensitive APFS — with automatic copy+delete fallback across filesystems. The copy path now preserves file/directory `mtime` and extended attributes (`xattrs`) alongside permissions.

### Security
- **Neutralized Repository Git Filters in Git Inspector & Worktrees:** Before running `git status`, `git diff`, or `git worktree add`, `innc5` inspects configured `filter.<name>.(clean|smudge|process|required)` keys via `git config` (without running filters) and disables each driver via `-c`, refusing inspection if a filter subsection name cannot be overridden safely (such as names containing `=`).

- **CI Hardening, macOS Matrix, MSRV & Dependabot:** Added a macOS runner to CI (covering CoreFoundation FFI, `renameatx_np`, `xattrs`, and `attach_smoke.py`), an MSRV `1.89` compilation gate, `rustsec/audit-check` security audit, PTY smoke suites in the pre-release gate, commit-SHA pinning across all GitHub Actions workflows, and Dependabot `npm` coverage for `docs-site/`.
- **Resilient Lock Acquisition Under Parallel Tests:** Added a brief bounded retry on `try_lock()` in `Storage::open` and `Persistence::open` so transient `fork()`-before-`exec()` descriptor inheritance no longer flakes parallel `cargo test` runs.

### Fixed
- **Async File Conflict & Error Dialog Focus Stealing:** Background file-operation conflict and error dialogs arriving while you are working outside the file panes (e.g., typing in a focused shell, editor, search, Git panel, or another dialog) are now queued with a non-intrusive `File prompt waiting` header indicator and open automatically when returning to Files; cancelling a job also unblocks any queued conflict.
- **Viewer Input Over Focused Terminal Sessions:** Opening the full-screen viewer over a focused shell (such as via `Ctrl+Click` / `Alt+Click` on a `file:line:col` link) now routes all keys (`Esc`, `q`, `0`, arrows, `F1`, `F6`) to the viewer instead of leaking into the hidden terminal.
- **Single-Click Clipboard Overwrite in Terminal Output:** Plain clicks inside a terminal pane no longer select or copy a single cell into the clipboard; actual drag movement is required before copying.
- **Graceful `SIGTERM` / `SIGHUP` Shutdown:** Added Unix signal handling (`TerminationFlag`) in the main TUI loop and `--attach` client so `SIGTERM`/`SIGHUP` cleanly cancel active jobs, save session history/notes, terminate managed PTYs, remove temporary attach sockets, and restore host terminal state.
- **Prompt `ripgrep` Cancellation:** Cancelling a content search (`Esc`) now actively terminates the `rg` child process even while stdout is silent and `read_line` is blocked (`src/search/content.rs`).

## [0.10.0] - 2026-12-17

### Added
- **Library Crate & CLI Improvements:** Extracted `its_not_nc5` library crate (`src/lib.rs`) and dedicated CLI parser (`src/cli.rs`) with `-V`/`--version`, structured `-h`/`--help`, `--` literal path separator, explicit exit code `2` on invalid arguments, and an optimized release profile (`lto = "thin"`, `codegen-units = 1`, `strip = true`, `panic = "abort"`).
- **Terminal Color Detection & 256/16/Monochrome Quantization:** Added automatic terminal color capability detection (`ColorMode` / `ColorSupport`) with explicit macOS `Terminal.app` → 256-color fallback, `INNC5_NO_COLOR` opt-out, `NO_COLOR` protection, and RGB quantization across UI palettes, menus, syntax highlighting, embedded VT100 screens, and separate attach windows.
- **Cross-Platform Clipboard Abstraction:** Replaced ad-hoc `pbcopy` / manual Base64 encoding with a testable `Clipboard` trait backed by native `arboard` locally (without spawning subprocesses) and SSH-aware OSC 52 fallback.
- **CI/CD & Release Automation:** Added GitHub Actions CI (rustfmt, Clippy, serial Rust tests, portable Python PTY smoke suites, release build), Dependabot configuration, and a 4-target macOS/Linux release & Homebrew tap workflow.
- **Declarative Command Prefix & Live Which-Key Popup:** Unified all 25 terminal command-prefix actions (`Ctrl-A …`) into a single declarative registry (`src/terminal/prefix.rs`) that drives both key dispatch and a responsive, theme-aware grouped Which-Key popup (`Session`, `Notes`, `Navigate`, `Workspace`) with live enabled/disabled state.
- **Searchable In-App Keyboard Shortcuts Modal:** Added a live-filterable Keyboard Shortcuts reference modal (`src/shortcuts.rs`) covering all file manager, search, viewer/editor, session, Git, and dynamically formatted terminal prefix shortcuts — accessible via `Alt-K`, *Options → Keyboard shortcuts*, or `/` / `Tab` inside `F1` Help.
- **Kitty Keyboard Protocol & Key Diagnostics (`--key-report` / `--key-check`):** Enabled optional Kitty CSI u keyboard enhancement (`DISAMBIGUATE_ESCAPE_CODES | REPORT_ALTERNATE_KEYS`) with atomic cleanup in `TerminalGuard`, the panic hook, and external-tool suspend/resume (without re-probing stdin), plus static (`innc5 --key-report`) and interactive (`innc5 --key-check`) terminal shortcut diagnostics.
- **Clickable Terminal `file:line:col` Links:** Added `Ctrl+Click` / `Alt+Click` link resolution (`src/terminal/links.rs`) for compiler, test, `file://`, parenthesized `(line, col)`, Git diff `a/`/`b/`, and Python traceback paths — including soft-wrapped terminal rows — opening directly at the target line/column in the internal viewer (or internal editor with `+Shift`).
- **Event-Driven Filesystem Watcher (`notify`):** Added debounced filesystem watching (`src/watcher.rs`) for both active file panes (preserving cursor position and marks) and `.git/` metadata when the Git panel is open, keeping views fresh without idle polling.
- **Adaptive Event-Loop Poll Timeout:** Replaced the fixed 50 ms poll interval with dynamic polling (`16 ms` for active visible terminals, `20 ms` during background search/file/syntax/Git work, `150 ms` when idle) for smoother 60 FPS terminal rendering and lower idle CPU usage.
- **Faster Search (`ripgrep` Backend & `nucleo-matcher`):** Added optional `$PATH`-detected `rg --json` streaming for content search with mirrored `.gitignore`, glob, regex, case, and 2 MiB limits plus seamless fallback to the built-in Rust engine, and upgraded fuzzy matching (`src/search/fuzzy.rs`) to `nucleo-matcher` with match highlighting.
- **`LayoutCache` & Broad Mouse Navigation:** Added per-frame `LayoutCache` tracking and overlay-aware mouse routing (`src/app/mouse.rs`) across file panes (focus, click, double-click, scroll in Full and Brief modes), menus, viewer, editor, help, search results, and the F-keybar.
- **Deterministic Documentation Generator (`docgen`) & Manpage:** Added `examples/docgen.rs` to deterministically generate `docs/man/innc5.1`, Markdown reference tables, and OS-independent TrueColor SVG screenshots from live code, verified by `--check` in CI.
- **Bilingual Astro Starlight Docs & Streamlined README:** Added the English/German Starlight documentation site (`docs-site/`), automated GitHub Pages deployment workflow (`.github/workflows/docs.yml`), and a concise product-focused `README.md`.

## [0.9.0] - 2026-12-14

### Added
- **Two-Pane Norton Commander 5.0 File Manager:** Full and Brief pane views, independent sorting, marking, quick search, menus, recursive name/fuzzy/content/regex file search with `.gitignore` and glob filters, safe conflict-checked copy/move/mkdir/delete operations, external app & macOS Quick Look integration, and internal syntax-highlighted viewer & UTF-8 editor with undo/redo and stale-file protection.
- **Interactive Shell & Agent Session Workspace:** Persistent multi-session PTY terminal workspace with profiles, configurable management prefix (`Ctrl-A`), separate attachable terminal windows (`--attach`), session renaming/pinning/recent-use sorting/filtering/duplication, persistent per-session notes with adjustable split/maximize/export/selection-to-input, frozen scrollback output search with case toggle & remembered queries, Git/worktree inspection, and session notifications.
- **Themes & Terminal Emulation:** Four built-in themes (`Classic`, `Dark`, `Light`, `Terminal`), customizable embedded terminal colors, VT100 CSI/OSC query handling, and pending-wrap cursor accuracy.
