# disk-cleanup config

Copy this file to `~/.config/disk-cleanup/config.md` (or point `DISK_CLEANUP_CONFIG` at another path) and edit it.
It is plain Markdown: Claude reads it before each cleanup. Everything here is optional.

## Roots
Directories that contain your git repos (scanned up to 5 levels deep).
- `~/code`

## Language
Leave empty to reply in whatever language you write in (English by default).
-

## Never delete / never offer
Paths Claude must not delete or even suggest, on top of the built-in list.
- `~/code/my-app/data` (local datasets)

## Keep
- Node: keep the nvm default plus 20.x
- Android AVDs: keep `Pixel_8_API_35`
- iOS simulator runtimes: keep the current one plus the previous major
- Apps/games I want to keep:

## Docker
- Backend: OrbStack | Docker Desktop | Colima

## History
Claude can append a line here after each run.
- YYYY-MM-DD: X → Y GB free
