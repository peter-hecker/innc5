# innc5

[![Release](https://img.shields.io/github/v/release/peter-hecker/innc5)](https://github.com/peter-hecker/innc5/releases)
[![Docs](https://img.shields.io/badge/docs-English%20%7C%20Deutsch-18a8c6)](https://peter-hecker.github.io/innc5/)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-blue)](https://github.com/peter-hecker/innc5/releases)

**innc5** (*It's Not NC5*) is a fast, single-binary two-pane terminal file manager and interactive CLI/agent session workspace written in Rust, inspired by **Norton Commander 5.0**.

> **Full User Documentation:** [English Docs](https://peter-hecker.github.io/innc5/) · [Deutsche Dokumentation](https://peter-hecker.github.io/innc5/de/) · In-App Shortcuts: `Alt-K` / `F1` · Manual: `man innc5`

![innc5 two-pane file manager in Classic Norton Commander 5.0 theme](docs/screenshots/hero-panes.svg)

---

## Why innc5?

- **Classic two-pane ergonomics, modernized:** Double-line Full and Brief (`Ctrl-B`) panes with visible-window rendering and cached timestamps for large directories, instant `1–9`/`0` digit shortcuts alongside `F1–F10` (no `Fn` key needed), pull-down menus (`F9`), full mouse navigation, live filesystem auto-refresh (`notify`), multi-instance support (automatic temporary-session mode when another window owns session storage), and defensive background file operations with atomic same-filesystem renames, `mtime`/`xattr`-preserving copies, and non-intrusive per-file conflict resolution (queued while working in other views, explicit `Tab` + `Enter` to replace).
- **Interactive Shell & CLI Agent sessions:** Run real PTY shells and native interactive CLIs (`codex`, `claude`, `agy`, `opencode`, or any command) right inside workspace directories — with a docked **Live `Ctrl-A` Which-Key** prefix menu, side-by-side **Session Notes**, scrollback search (`/`), clickable `file:line:col` links (`Ctrl+Click` / `Alt+Click`), notifications (`b`), and macOS separate session windows (`o` / `Alt+Enter`).
- **Fast recursive, fuzzy & content search (`f`):** Filename/wildcard search, `nucleo`-ranked **Fuzzy path** search with match highlighting, and **Content** search (literal text & Regex) automatically accelerated by `ripgrep` (`rg`) with seamless built-in Rust fallback and `.gitignore` filters.
- **Built-in Viewer, UTF-8 Editor & Git/Worktrees:** Syntax-highlighted viewer (`F3`) and safe internal editor (`F4`) with undo/redo and stale-file checks, clean external editor handoff (`Ctrl-E`), plus a live **Git status/diff inspector (`g`)** and isolated **Task Worktree** creation (`n`).
- **Built for local terminals, `tmux`, and SSH:** Automatic TrueColor / 256 / 16 / monochrome color adaptation (including macOS `Terminal.app`), Kitty keyboard protocol with universal fallbacks, native clipboard with automatic **OSC 52** over SSH (drag-to-copy without single-click clobbering), graceful `SIGTERM`/`SIGHUP`/`SIGINT`/`SIGQUIT` shutdown with full terminal restoration, and built-in `--key-report` / `--key-check`.

### Interactive Sessions, Live `Ctrl-A` Which-Key & Git Inspector

![innc5 Shell Sessions with live ANSI output and side-by-side Session Notes](docs/screenshots/sessions-notes.svg)

![innc5 Live Ctrl-A Which-Key command prefix popup](docs/screenshots/which-key-prefix.svg)

![innc5 built-in Git status and unified diff inspector](docs/screenshots/git-inspector.svg)

---

## Installation

### Homebrew (macOS & Linux)

Installs both `innc5` and the `man innc5` manual page:

```bash
brew install peter-hecker/tap/innc5
```

Upgrade later:

```bash
brew upgrade innc5
```

### Prebuilt Binaries

Prebuilt archives with `SHA256SUMS.txt` (including `innc5` and `innc5.1`) are published on the [Releases page](https://github.com/peter-hecker/innc5/releases) for:

- **macOS:** Apple Silicon (`aarch64-apple-darwin`) and Intel (`x86_64-apple-darwin`)
- **Linux:** x86_64 (`x86_64-unknown-linux-gnu`) and ARM64 (`aarch64-unknown-linux-gnu`)

See the [Installation Guide](https://peter-hecker.github.io/innc5/getting-started/installation/) for optional companion tools (`ripgrep`, `git`, external editors, and CLI agent profiles).

---

## Quick Usage

```bash
innc5                             # Open current directory in both panes
innc5 ~/projects/my-app           # Open a specific workspace
innc5 --key-report                # Print terminal shortcut & color compatibility matrix
innc5 --key-check                 # Interactive terminal shortcut tester
man innc5                         # Open local manual page
innc5 --help                      # Show CLI usage
```

---

## Essential Shortcuts

In file panes, the viewer, and Shell Sessions management, unmodified **`1–9`** also invoke **`F1–F9`** and **`0`** invokes **`F10`**.

| Action | Keys | Context |
| :--- | :--- | :--- |
| Switch active pane | `Tab` / `Shift-Tab` | Files |
| Toggle Full / Brief multi-column view | `Ctrl-B` | Files |
| Mark / unmark entry | `Space` / `Insert` | Files |
| View / Internal Editor / External Editor | `F3` (`v`) / `F4` (`e`) / `Ctrl-E` | Files |
| Copy / Move / Mkdir / Delete | `F5` (`c`) / `F6` (`m`) / `F7` (`n`) / `F8` (`d`) | Files |
| Recursive File, Fuzzy & Content Search | `f` (`F2` mode, `F5` filters, `F6` Regex) | Files |
| Quick local filename filter | `/` (or `Ctrl-S`) | Files |
| Interactive Shell & CLI Sessions | `F2` / `a` | Files |
| Live Command Prefix (Which-Key) | `Ctrl-A` (`Ctrl-A Ctrl-A` sends literal) | Focused Shell |
| Clickable `file:line:col` links | `Ctrl+Click` / `Alt+Click` (`+Shift`: Editor) | Terminal |
| Toggle / Collect / Send Session Notes | `Ctrl-A e` / `Ctrl-A c` / `Ctrl-A a` (`F8`) | Sessions |
| Git Status, Diffs & Task Worktrees | `g` (`n` for new worktree) | Files / Sessions |
| Notifications Center | `b` (`Ctrl-A b` in shell) | Global |
| Searchable Keyboard Shortcuts Reference | `Alt-K` (or `F1`, then `/`) | Global |
| Cycle Theme (`Classic` / `Dark` / `Light` / `Terminal`) | `t` (`Alt-T` in viewer/editor) | Files / Viewer |
| Pull-Down Menu Bar / Quit | `F9` / `F10` (`q`) | Global |

---

## Documentation

Browse the complete bilingual user documentation (**English & Deutsch**) with full-text search and auto-generated references:

- **[Installation](https://peter-hecker.github.io/innc5/getting-started/installation/)** · **[Quick Start](https://peter-hecker.github.io/innc5/getting-started/quick-start/)**
- **[Two-Pane File Manager & Operations](https://peter-hecker.github.io/innc5/guides/file-manager/)**
- **[Viewer, Internal Editor & External Editor](https://peter-hecker.github.io/innc5/guides/viewer-and-editor/)**
- **[File, Fuzzy & Content Search](https://peter-hecker.github.io/innc5/guides/search/)**
- **[Interactive Shell & CLI Agent Sessions](https://peter-hecker.github.io/innc5/guides/shell-sessions/)**
- **[Git Inspection & Task Worktrees](https://peter-hecker.github.io/innc5/guides/git-and-worktrees/)**
- **[Themes & Configuration](https://peter-hecker.github.io/innc5/guides/themes-and-configuration/)**
- **[Terminal Compatibility, `tmux` & SSH](https://peter-hecker.github.io/innc5/guides/terminal-compatibility/)**
- **Auto-Generated References:** [Keyboard Shortcuts](https://peter-hecker.github.io/innc5/reference/shortcuts/) · [Ctrl-A Prefix Commands](https://peter-hecker.github.io/innc5/reference/prefix/) · [Configuration](https://peter-hecker.github.io/innc5/reference/configuration/)

---

## License

Free for personal and commercial use; see [LICENSE](LICENSE) for full terms.
