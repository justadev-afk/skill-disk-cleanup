# macOS

## Shell gotchas
- Claude Code's Bash tool often runs **zsh**: `setopt null_glob` before globbing into dirs that may be empty.
- BSD tools: `stat -f %m` (not `stat -c %Y`), `du -sk`, no `du -b`.
- `du` over all of `/Library` or `~/Library/Application Support` can take 10+ minutes. Scope it or run it in the background.
- Some paths are protected by TCC/SIP ("Operation not permitted"). Skip them; don't ask the user to disable SIP.

## Free space
The Data volume is the one that fills, not `/`:
```bash
df -k /System/Volumes/Data | awk 'NR==2{print $4}'    # KB available
```
APFS returns space with a short delay after big deletes; purgeable space can make Finder and `df` disagree.

## In-use check
```bash
lsof +D "$w" 2>/dev/null | head      # precise but slow
lsof 2>/dev/null | grep -F "$w" | head   # faster
```

## Docker
All container engines, Kubernetes tools and VMs (Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, Lima, Finch, minikube, kind, k3d, ...) are covered in `../containers.md`, with this OS's disk locations.

## Caches
Regenerable; the cost is a slower next install or build.
- `~/Library/Developer/Xcode/DerivedData/*`
- `~/Library/Developer/Xcode/iOS DeviceSupport/*`, `~/Library/Developer/Xcode/watchOS DeviceSupport/*`
- `~/Library/Developer/Xcode/Archives` → **group B** (contains dSYMs for shipped builds; ask)
- `~/Library/Caches/CocoaPods`, `~/Library/Caches/Yarn`, `~/Library/Caches/pip`, `~/Library/Caches/Homebrew` (or `brew cleanup -s --prune=all`)
- `~/.npm/_cacache` (`npm cache clean --force`), `~/.bun/install/cache`, `pnpm store prune`
- `~/.gradle/caches`, `~/.cargo/registry/cache`, `go clean -modcache`
- `~/.cache/{uv,pip,puppeteer,ms-playwright,pre-commit}`
- `~/Library/Logs/*`
- Other large `~/Library/Caches/*` entries: list the top ones by size and let the user pick.
- Old Claude Code scratchpads: `/private/tmp/claude-$(id -u)/` (exclude the current session).

## Toolchains
- **nvm**: `~/.nvm/.cache` holds downloaded tarballs (can be tens of GB), always safe. Versions: `~/.nvm/versions/node/*`, keep `nvm alias default` + pinned ones.
- **fnm**: `~/Library/Application Support/fnm/node-versions`. **Volta**: `~/.volta/tools/image/node`.
- **pyenv**: `~/.pyenv/versions/*`. **rbenv**: `~/.rbenv/versions/*`.
- **rustup**: `rustup toolchain list`, remove old nightlies with `rustup toolchain uninstall`.
- **Homebrew**: `brew cleanup -s --prune=all`, `brew autoremove`.

## Mobile SDKs
- **iOS simulator runtimes** — often the single biggest item (100+ GB in `/Library/Developer/CoreSimulator`). List with `xcrun simctl runtime list -j` (IDs and compressed sizes; real usage is ~1.5× because of the dyld cache and device data). Propose keeping the runtime matching `xcodebuild -version` plus the latest previous one. Delete approved ones with `xcrun simctl runtime delete <id>`, then `xcrun simctl delete unavailable`. Devices under `~/Library/Developer/CoreSimulator/Devices` go with their runtime; a single device can be 10+ GB.
- **Android**: SDK in `~/Library/Android/sdk` (`system-images/`, old `build-tools/`, `ndk/` versions), AVDs in `~/.android/avd`.
- **Flutter**: `~/.pub-cache` (`flutter pub cache clean`).

## System cleanup
- Trash: `~/.Trash` → group C, ask.
- Old iOS/iPadOS device backups: `~/Library/Application Support/MobileSync/Backup` → group C.
- Mail downloads: `~/Library/Containers/com.apple.mail/Data/Library/Mail Downloads`.
- APFS local snapshots: `tmutil listlocalsnapshots /`. Time Machine ones can be thinned with `tmutil thinlocalsnapshots / 999999999999 4` (asks for admin). `com.apple.os.update-*` cannot be deleted manually; say so.

## Deep scan extras
- Simulator runtimes and devices (above).
- `/Applications` and `~/Applications` sorted by size; game launchers (Steam: `~/Library/Application Support/Steam/steamapps`, Epic, Riot) → group C.
- Messaging apps (WhatsApp, Telegram, Slack) can hold 10+ GB of media; they are cleaned from inside the app → group C.
- Large files: `find ~ -xdev -type f -size +2G 2>/dev/null` (skip the never-delete list).

## Never delete
`~/.ssh`, `~/.gnupg`, `~/.m2` (Maven repository), `~/Library/Keychains`, browser profiles (`~/Library/Application Support/{Google/Chrome,Firefox,BraveSoftware,Arc,Microsoft Edge}`), `~/Documents`, `~/Desktop`, `~/Pictures`, `~/Movies`, `~/Music`, iCloud Drive (`~/Library/Mobile Documents`), any `.env` file, AVDs in bulk.
