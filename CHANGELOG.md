# Changelog

All notable changes to **innc5** are documented in this file.

## [Unreleased]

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
