---
name: disk-cleanup
description: Free disk space on a developer machine running macOS, Linux or Windows (including WSL). Scans and, only after explicit user confirmation, removes stale git worktrees (stashing uncommitted work first, skipping ones in use), node_modules/Python venvs in inactive repos, unused container images/build cache (Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, ...), regenerable dev caches, build output (Rust target, .next, dist, bin/obj), old SDKs and emulator images, and OS-level junk, then reports a table with GB freed. Use when the user says the disk is full, asks to free up space, "clean my disk", "limpia el disco", "libera espacio", or invokes /disk-cleanup.
---

# Disk cleanup

Free disk space on a developer machine (macOS, Linux, Windows) without ever losing work.

This file holds the cross-platform workflow. All OS-specific paths and commands live in `docs/platforms/<os>.md`, relative to this skill's base directory. **Read the platform file before Phase 0.**

## Ground rules (apply to every phase)
1. **Language.** Reply in the language the user writes in. If unclear, use English.
2. **Always ask for confirmation.** Every phase is *scan → show a table → wait for an explicit "yes" → delete*. Never delete anything the user has not approved in this session. Approval of one phase does not carry over to the next. The user may approve a subset; delete only that subset.
3. **Never lose work.** Uncommitted changes are stashed and verified before a worktree is removed. Branches are never deleted.
4. **Respect the never-delete list** (the platform file's list plus the user's config). Do not even offer those paths.
5. **No silent privilege escalation.** Anything needing `sudo` or an elevated (Administrator) shell is shown as a separate item, marked as such, and only run after confirmation. If it needs a password or a UAC prompt, give the user the exact command to run themselves (in Claude Code they can type `! <command>`).
6. **Honor scope.** If the user asks for some phases only, to skip some, or for a dry run ("don't delete yet"), do exactly that.
7. Keep all temp files in the session scratchpad (`$S` below), never in the repos.

## Detect the platform
```bash
case "$(uname -s)" in
  Darwin) OS=macos ;;
  Linux)  grep -qi microsoft /proc/version 2>/dev/null && OS=wsl || OS=linux ;;
  MINGW*|MSYS*|CYGWIN*) OS=windows ;;
esac; echo $OS
```
If `uname` is unavailable, you are on native Windows (PowerShell): `OS=windows`.

Then read:
- `macos` → `docs/platforms/macos.md`
- `linux` → `docs/platforms/linux.md`
- `wsl` → `docs/platforms/linux.md` **and** the WSL section of `docs/platforms/windows.md` (space freed inside WSL only returns to Windows after the virtual disk is compacted)
- `windows` → `docs/platforms/windows.md`

Containers (all OSes) are in `docs/containers.md`.

Each platform file has the same sections: *Shell gotchas · Free space · In-use check · Docker (pointer) · Caches · Toolchains · Mobile SDKs · System cleanup · Deep scan extras · Never delete*.

## Config
Read the user's config before starting, if present. Default location on every OS: `~/.config/disk-cleanup/config.md` (on Windows `%USERPROFILE%\.config\disk-cleanup\config.md`), overridable with the `DISK_CLEANUP_CONFIG` env var.

It can define: root dirs to scan for repos, thresholds (stale-repo age, default 30 days; active-worktree window, default 3 hours), extra never-delete paths, things to keep (Node versions, AVDs, simulator runtimes, apps), the Docker backend, and notes from previous runs. User config overrides defaults.

If it does not exist, ask which directories hold the user's repos (suggest whichever of `~/Work`, `~/code`, `~/dev`, `~/projects`, `~/src`, `~/source/repos` exist) and offer to create the config from `config.example.md` in this skill's folder.

## Universal gotchas
- **zsh globs:** if the shell is zsh, a glob that matches nothing aborts the **whole** command, so `rm -rf a b empty/*` deletes nothing. Run `setopt null_glob` first, or avoid globbing into possibly empty dirs.
- **Verify every bulk delete** with the platform's free-space command. Deletion can silently fail (globs, locked files, permissions).
- `du` heavily overcounts worktrees and pnpm projects (hardlinks, clones). Measure freed space with free-space deltas instead.
- Claude Code scratchpad dir names can start with `-` (`-Users-...`). Use `rm -rf -- "$d"`.
- `du` over huge system trees can take 10+ minutes. Scope it or run it in the background.

## 0. Baseline
- Record free space (platform file § *Free space*) into `$S/free_before.txt`.
- `docker system df` if Docker is available.
- List repos under the roots:
  ```bash
  for r in $ROOTS; do find "$r" -maxdepth 5 -name .git -type d -prune 2>/dev/null; done | sed 's|/.git$||' > $S/repos.txt
  ```
- The user may delete things on their own while the cleanup runs. Record free space before **each** phase so each category's delta is reported separately.

## 1. Git worktrees
- List with `git worktree list --porcelain` per repo (skip the first entry, the main checkout). Don't rely only on `.worktrees/` folders: they also live in `<repo>-<suffix>` siblings, `.claude/worktrees/`, and old Claude Code scratchpads (see platform file § *Caches*).
- **Skip worktrees in active use** (another agent or editor may be working there). Active if any of these holds:
  - a process has files open inside it (platform file § *In-use check*);
  - a file inside it (excluding `node_modules`) was modified in the last 3 hours;
  - its branch has a commit from the last 3 hours.
- Show the table: repo, worktree path, branch, last activity, dirty yes/no. **Wait for confirmation.**
- Run `git status --porcelain` **immediately before** each stash, not from an earlier snapshot.
- Dirty worktree: `git -C "$w" stash push -u -m "backup-before-worktree-removal <name> <date>"`. A stash on a clean tree still exits 0 ("No local changes to save"), so **check the new entry appears in `git -C <repo> stash list` before removing**. If it doesn't, the changes were probably just committed; confirm with `git log` on the branch.
- Remove with `git -C <repo> worktree remove --force --force "$w"`, then `git worktree prune` on every repo. Branches are kept.
- Many worktrees can take 10+ minutes: run in the background.
- Some worktrees live inside old scratchpads, so **delete scratchpads only after this phase finishes**.

## 2. Dependencies in stale repos (>30 days)
- Last activity = max(last commit across `--all`, mtime of `.git/logs/HEAD`, mtime of `.git/index`). Stale if older than 30 days.
- In stale repos, `find` with `-prune` for `node_modules`, `venv`, `.venv`, `env`. Count `venv`/`.venv` only if it contains `pyvenv.cfg` or a `bin/`/`Scripts/` dir, and `env` only if it contains `pyvenv.cfg` (so `.env` config files are never touched).
- Show the table (repo, last activity, size). **Wait for confirmation**, then delete (platform file § *Shell gotchas* for Windows long paths). Reinstalling is one `npm i` / `pip install` away; say so.

## 3. Containers, Kubernetes and VMs
Read `docs/containers.md`. It covers every engine and backend: Docker Desktop (all OSes), OrbStack, Colima, Rancher Desktop, Podman / Podman Desktop, Lima, Finch, nerdctl, minikube, kind, k3d, and other VMs (Multipass, Vagrant, VirtualBox, UTM, Parallels, Hyper-V, WSL distros).
- Detect **all** installed backends (they can coexist) and measure each one's disk.
- Engine-level prune (containers, unused images, build cache): show usage, **wait for confirmation**, run per engine, report each separately.
- **Volumes need a separate confirmation.** Never `volume prune` blindly: named volumes can hold local databases.
- VM-backed engines keep a sparse or virtual disk that may not shrink without an extra step (restart, `fstrim`, or compacting a VHDX on Windows). Follow `docs/containers.md`.
- Deleting a Kubernetes cluster, a VM or a WSL distro deletes its data: group C, only when the user names it.

## 4. Caches and toolchains
Measure sizes, show a table with size and cost of deleting, **wait for confirmation**, then delete in the background. Locations are in the platform file § *Caches*, § *Toolchains* and § *Mobile SDKs*. Prefer the tool's own command when one exists (`npm cache clean --force`, `pnpm store prune`, `go clean -modcache`, `dotnet nuget locals all --clear`, `uv cache clean`, `pip cache purge`) over `rm`. Never `rm` the pnpm store.
- Old Claude Code scratchpads (exclude the current session; dirs still in use fail to delete, leave those).
- Node version managers: download caches are always safe. Optionally offer to uninstall Node versions other than the default. Before that, list versions pinned by `.nvmrc` / `.node-version` / `package.json#volta` under the roots; reinstalling takes seconds.
- Android: offer only the `system-images/*` that no AVD uses (`grep image.sysdir <avd-dir>/*.avd/config.ini`). List AVDs with size and last use (mtime of `userdata-qemu.img`) and delete one only if the user names it.

## 5. OS-level cleanup
Package-manager caches, logs, crash dumps, trash, old kernels, OS update leftovers (platform file § *System cleanup*). Usually needs `sudo`/Administrator: rule 5 applies.

## 6. Deep scan (when the user wants a target, e.g. "get me to 300 GB free")
Validate first, delete nothing until approved. Group findings as **A: no impact on daily work / B: low impact, user decides / C: personal data or apps**, each with GB and the cost of deleting it.
- **Rust `target/`**: `for r in $ROOTS; do find "$r" -maxdepth 4 -name target -type d -prune -exec test -f {}/../Cargo.toml \; -print; done`. Clean with `cargo clean --manifest-path <repo>/Cargo.toml`.
- **JS build output**: `.next`, `.nuxt`, `.turbo`, `.parcel-cache`, `out`, `dist`, `build`, `*.tsbuildinfo` (only next to a `package.json`).
- **.NET / Java build output**: `bin/` + `obj/` next to a `*.csproj`/`*.fsproj`; `target/` next to `pom.xml`; `build/` + `.gradle/` next to `build.gradle(.kts)`.
- **ML caches** (group B, costly to re-download): Hugging Face, torch, Ollama models, pip wheels.
- Platform extras (simulator runtimes, WSL disks, snaps, hibernation file, ...): platform file § *Deep scan extras*.
- **Personal apps and games** (group C): report large items, never delete them yourself.

## 7. Report
Total = free space now minus `free_before.txt`. Give a table: Category | Items | GB freed (worktrees as the free-space delta, deps by size measured before deletion, Docker from "Total reclaimed space", the rest as the delta per step). Space can come back with a delay (VM disks, APFS, background deletion), so per-step deltas can spill into the next step; say so and give the exact total. List the stashes created (restore with `git stash list` / `git stash apply stash@{n}`) and the worktrees skipped as active. Offer whatever is still optional (volumes, group B/C items, steps needing sudo/admin).

If the user wants, append a dated line with the results to the *History* section of their config.
