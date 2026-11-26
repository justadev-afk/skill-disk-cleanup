# Configuration

The config is a plain Markdown file. Claude reads it at the start of every cleanup; there's no schema to get wrong. Everything is optional.

## Location
| OS | Default path |
|---|---|
| macOS / Linux / WSL | `~/.config/disk-cleanup/config.md` |
| Windows | `%USERPROFILE%\.config\disk-cleanup\config.md` |

Override with the `DISK_CLEANUP_CONFIG` environment variable.

No config? On the first run Claude asks which folders hold your repos and offers to create one from [`config.example.md`](../config.example.md).

**Keep it out of git.** It describes your machine; the repo's `.gitignore` already ignores `config.md`.

## Sections
| Section | What it does | Example |
|---|---|---|
| **Roots** | Folders scanned for git repos (5 levels deep). | `~/code`, `D:\src` |
| **Language** | Force a reply language. Empty = whatever you write in, English by default. | `Spanish` |
| **Never delete** | Paths Claude must not delete or even suggest, on top of the built-in list. | `~/code/ml/datasets` |
| **Keep** | Versions/devices/apps to keep: Node versions, AVDs, simulator runtimes, WSL distros, games. | `Node 20.x`, `Pixel_8_API_35` |
| **Containers** | Which engines you use and which volumes/clusters matter. | `Docker Desktop + kind cluster "dev" (keep)` |
| **Thresholds** | Override defaults: stale-repo age (30 days), "active worktree" window (3 h). | `stale after 60 days` |
| **History** | Claude can append a dated line after each run, useful to spot what grows back. | `2026-01-10: 18 → 181 GB free` |

## Built-in never-delete list
Always protected, no config needed: SSH/GPG keys, the Maven repository (`~/.m2`), OS keychains/credential stores, browser profiles, `Documents`/`Desktop`/`Pictures`/`Videos`/`Music`, cloud-drive folders (iCloud, OneDrive), any `.env` file, and system folders outside the tools' own cleanup commands. Full per-OS lists are at the end of each file in [platforms/](platforms/).

## Example
```markdown
## Roots
- `~/code`
- `~/work`

## Never delete
- `~/code/ml/datasets`
- Docker volume `postgres_dev_data`

## Keep
- Node: nvm default + 18.x (legacy client)
- iOS runtimes: current + previous major
- Android AVD: `Pixel_8_API_35`
- WSL distro: `Ubuntu-24.04`

## Thresholds
- Stale repo after 45 days
```
