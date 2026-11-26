---
name: disk-cleanup
description: Free disk space on a macOS dev machine. Scans and, only after explicit user confirmation, removes stale git worktrees (stashing uncommitted work first and skipping ones in use), node_modules/Python venvs in inactive repos, unused Docker images/containers/build cache, regenerable dev caches, old iOS simulator runtimes, Rust/Next build output, nvm download cache and unused Android system images, then reports a table with GB freed. Use when the user says the disk is full, asks to free up space, "clean my disk", "limpia el disco", "libera espacio", or invokes /disk-cleanup.
---

# Disk cleanup

Free disk space on a macOS developer machine without ever losing work.

## Ground rules (apply to every phase)
1. **Language.** Reply in the language the user writes in. If unclear, use English.
2. **Always ask for confirmation.** Every phase is *scan → show a table → wait for an explicit "yes" → delete*. Never delete anything the user has not approved in this session. Approval of one phase does not carry over to the next. The user may approve a subset; delete only that subset.
3. **Never lose work.** Uncommitted changes are stashed and verified before a worktree is removed. Branches are never deleted.
4. **Respect the never-delete list** (built-in list below plus the user's config). Do not even offer those paths.
5. Keep all temp files in the session scratchpad (`$S` below), never in the repos.

## Config
Read the user's config before starting, if present:
```bash
CFG="${DISK_CLEANUP_CONFIG:-$HOME/.config/disk-cleanup/config.md}"
```
It can define: root dirs to scan for repos, extra never-delete paths, things to keep (Node versions, AVDs, simulator runtimes, apps), the Docker backend, and notes from previous runs. User config overrides the defaults here.

If it does not exist, ask the user which directories hold their repos (suggest `~/Work`, `~/code`, `~/dev`, `~/projects`, whichever exist) and offer to create the config from `config.example.md` in this skill's folder.

**Built-in never-delete list:** `~/.ssh`, `~/.gnupg`, `~/.m2` (Maven repository, slow and costly to rebuild), browser profiles (`~/Library/Application Support/{Google/Chrome,Firefox,BraveSoftware,Arc}`), `~/Library/Keychains`, `~/Documents`, `~/Desktop`, `~/Pictures`, any `.env` file, and Android AVDs (offer them individually only, never in bulk).

## Shell gotchas
- **Claude Code's Bash tool may run zsh.** In zsh a glob that matches nothing aborts the **whole** command, so `rm -rf a b empty/*` deletes nothing. Run `setopt null_glob` first (zsh) or avoid globbing into possibly empty dirs. After every bulk `rm`, verify with `du`/`df` that the space actually came back.
- Claude Code scratchpad dirs start with `-` (`-Users-...`). Use `rm -rf -- "$d"`.
- `du` over all of `/Library` or `~/Library/Application Support` can take 10+ minutes. Scope it or run it in the background.
- `du` on worktrees and pnpm projects heavily overcounts (hardlinks, APFS clones). Measure freed space with `df` deltas instead.

## 0. Baseline
```bash
df -k /System/Volumes/Data | awk 'NR==2{print $4}' > $S/free_before.txt   # the Data volume is the one that fills, not /
docker system df 2>/dev/null
for r in $ROOTS; do find "$r" -maxdepth 5 -name .git -type d -prune 2>/dev/null; done | sed 's|/.git$||' > $S/repos.txt
```
The user may delete things on their own while the cleanup runs. Record `df` before **each** phase so each category's delta can be reported separately.

## 1. Git worktrees
- List them with `git worktree list --porcelain` per repo (skip the first entry, the main checkout). Don't rely only on `.worktrees/` folders: they also live in `<repo>-<suffix>` siblings, `.claude/worktrees/`, and old Claude Code scratchpads under `/private/tmp/claude-$(id -u)/`.
- **Skip worktrees in active use** (another agent or editor session may be working there). Treat a worktree as active if any of these holds:
  - `lsof +D "$w"` (or the faster `lsof | grep "$w"`) shows a process;
  - a file inside it (excluding `node_modules`) was modified in the last 3 hours;
  - its branch has a commit from the last 3 hours.
- Show the table: repo, worktree path, branch, last activity, dirty yes/no. **Wait for confirmation.**
- Run `git status --porcelain` **immediately before** each stash, not from an earlier snapshot.
- For a dirty worktree: `git -C "$w" stash push -u -m "backup-before-worktree-removal <name> <date>"`. A stash on a clean tree still exits 0 ("No local changes to save"), so **check the new entry appears in `git -C <repo> stash list` before removing**. If it doesn't, the changes were probably just committed; confirm with `git log` on the branch.
- Remove with `git -C <repo> worktree remove --force --force "$w"`, then `git worktree prune` on every repo. Branches are kept.
- Removal of many worktrees can take 10+ minutes: run it in the background.
- Some worktrees live inside old scratchpads, so **delete scratchpads only after this phase finishes**.

## 2. Dependencies in stale repos (>30 days)
- Last activity = max(last commit across `--all`, mtime of `.git/logs/HEAD`, mtime of `.git/index`). Stale if older than 30 days.
- In stale repos, `find` with `-prune` for `node_modules`, `venv`, `.venv`, `env`. Count `venv`/`.venv` only if it contains `pyvenv.cfg` or `bin/`, and `env` only if it contains `pyvenv.cfg` (so `.env` config files are never touched).
- Show the table (repo, last activity, size). **Wait for confirmation**, then `rm -rf` the approved ones. Reinstalling is a single `npm i` / `pip install` away; say so.

## 3. Docker
Detect the backend: OrbStack (`~/Library/Group Containers/*.dev.orbstack/data/data.img.raw`), Docker Desktop (`~/Library/Containers/com.docker.docker/Data/vms/0/data/Docker.raw`) or Colima (`~/.colima`). The disk image is sparse: measure it with `du -sk`, not `ls`. `~/OrbStack` is a view of the same data, so don't count it twice.

Show `docker system df`, propose the following and **wait for confirmation**:
```bash
docker container prune -f
docker image prune -a -f      # all images not used by any container (slow, run in background)
docker builder prune -a -f
```
- **Volumes need a separate confirmation.** Offer two groups:
  - anonymous dangling volumes (`docker volume ls -qf dangling=true | grep -E '^[0-9a-f]{64}$'`), almost always leftovers;
  - named volumes of projects that look dead, listing the ones over 1 GB from `docker system df -v`.

  Never run `docker volume prune` blindly: named volumes can hold local databases.
- The disk image shrinks with a delay after a prune; restarting the Docker backend speeds it up.

## 4. Caches and toolchains
Measure sizes with `du -sk`, show a table with size and cost of deleting, **wait for confirmation**, then delete in the background (`setopt null_glob` first).
- Regenerable caches (cost: slower next install/build): `~/Library/Developer/Xcode/DerivedData/*`, `~/Library/Developer/Xcode/iOS DeviceSupport/*`, `~/.bun/install/cache`, `~/.npm/_cacache`, `~/Library/Caches/Yarn`, `~/Library/Caches/CocoaPods`, `~/.gradle/caches`, `go clean -modcache`, `pnpm store prune` (never `rm` the pnpm store), `~/.cache/{uv,pip,puppeteer}`, `~/Library/Caches/pip`, `~/Library/Logs/*`, and other large dirs under `~/Library/Caches/*` (list the top ones by size and let the user pick).
- Old Claude Code scratchpads in `/private/tmp/claude-$(id -u)/`: exclude the current session; dirs still in use refuse to delete ("Directory not empty"), leave those.
- **nvm**: `~/.nvm/.cache` holds downloaded Node tarballs and is safe to delete. Optionally offer to uninstall Node versions other than `nvm alias default`. Before that, list the versions pinned by `.nvmrc` / `.node-version` files under the roots and show them; `nvm install` brings a version back in seconds.
- **Android**: offer only the `~/Library/Android/sdk/system-images/*` that no AVD uses (`grep image.sysdir ~/.android/avd/*.avd/config.ini`). List AVDs with size and last use (mtime of `userdata-qemu.img`) and delete one only if the user names it.

## 5. Deep scan (when the user wants a target, e.g. "get me to 300 GB free")
Validate first, delete nothing until approved. Group findings as **A: no impact on daily work / B: low impact, user decides / C: personal data or apps**, each with GB and the cost of deleting it.
- **iOS simulator runtimes** are often the single biggest item (100+ GB in `/Library/Developer/CoreSimulator`). List with `xcrun simctl runtime list -j` (IDs and compressed sizes; real usage is ~1.5× because of the dyld cache and device data). Propose keeping the runtime matching `xcodebuild -version` plus the latest previous one. Delete approved ones with `xcrun simctl runtime delete <id>`, then `xcrun simctl delete unavailable`.
- **Rust `target/`**: find with `for r in $ROOTS; do find "$r" -maxdepth 4 -name target -type d -prune -exec test -f {}/../Cargo.toml \; -print; done`. Clean with `cargo clean --manifest-path <repo>/Cargo.toml`.
- **Build output**: `.next`, `out`, `dist`, `build`, `*.tsbuildinfo` in repos (only when a `package.json` sits next to them).
- **Personal apps and games** (group C): list large items under `~/Library/Application Support`, `/Applications`, and game launchers. Never delete; just report them and let the user decide.
- APFS local snapshots: `tmutil listlocalsnapshots /`. `com.apple.os.update-*` snapshots cannot be deleted manually; say so.

## 6. Report
Total = free space now minus `free_before.txt`. Give a table: Category | Items | GB freed (worktrees as the df delta, deps by `du` before deletion, Docker from "Total reclaimed space", the rest as the df delta per step). Space comes back with a delay, so per-step deltas can spill into the next step; say so and give the exact total. List the stashes created (with how to restore: `git stash list` / `git stash apply stash@{n}`) and the worktrees skipped as active. Offer whatever is still optional (volumes, group B/C items).

If the user wants, append a dated line with the results to the "History" section of their config.
