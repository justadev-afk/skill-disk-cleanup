# disk-cleanup config

Copy to `~/.config/disk-cleanup/config.md` (Windows: `%USERPROFILE%\.config\disk-cleanup\config.md`),
or point `DISK_CLEANUP_CONFIG` at another path. Plain Markdown, everything optional.
See docs/configuration.md.

## Roots
Folders that contain your git repos (scanned 5 levels deep).
- `~/code`

## Language
Empty = reply in whatever language you write in (English by default).
-

## Never delete
Paths Claude must not delete or even suggest, on top of the built-in list.
- `~/code/my-app/data`

## Keep
- Node: nvm default + 20.x
- Android AVDs:
- iOS simulator runtimes: current + previous major
- WSL distros:
- Apps / games:

## Containers
- Engines: Docker Desktop | OrbStack | Colima | Rancher Desktop | Podman
- Volumes / clusters to keep:

## Thresholds
- Stale repo after: 30 days
- Active worktree window: 3 hours

## History
Claude can append a line here after each run.
- YYYY-MM-DD: X → Y GB free
