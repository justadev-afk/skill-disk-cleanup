<div align="center">

# 🧹 disk-cleanup

### A Claude Code skill that wins back hundreds of GB on your dev Mac, without losing a single line of work.

![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-only-000000?style=for-the-badge&logo=apple&logoColor=white)
![Confirm first](https://img.shields.io/badge/deletes-only%20after%20you%20say%20yes-2ea44f?style=for-the-badge)

**"Your disk is almost full."**
You type `/disk-cleanup`. Claude hunts down forgotten worktrees, stale `node_modules`,
dead Docker images, 100 GB of iOS simulators you never open, and asks before touching anything.

</div>

---

## ✨ Why this skill

Dev machines fill up in places nobody looks: worktrees from finished branches, `node_modules` in repos untouched for months, Docker layers, Xcode DerivedData, simulator runtimes, Rust `target/` folders, Node tarballs that nvm keeps forever.

`disk-cleanup` knows where all of that lives, measures it, and walks you through it **one category at a time**.

| | |
|---|---|
| 🛑 **Always asks first** | Every phase is *scan → table → your "yes" → delete*. Nothing is removed without your explicit approval, and you can approve just a subset. |
| 💾 **Never loses work** | Dirty worktrees are stashed (and the stash is verified) before removal. Branches are never deleted. |
| 🤝 **Plays nice with other agents** | Worktrees in use by another session or editor (open files, recent edits, recent commits) are skipped. |
| 🌍 **Speaks your language** | The skill is written in English and replies in whatever language you use. English by default. |
| 📊 **Honest numbers** | Measures freed space with `df` deltas, not `du`, which overcounts hardlinks and APFS clones. |
| ⚙️ **Configurable** | Your own roots, never-delete paths and things to keep, in a private local file. |

## 🗑️ What it cleans

| Phase | What | Cost of deleting |
|---|---|---|
| 1. Git worktrees | Worktrees of finished work, including ones in `.claude/worktrees/` and old scratchpads | None: dirty changes are stashed, branches kept |
| 2. Stale dependencies | `node_modules`, `venv`, `.venv` in repos inactive for 30+ days | One `npm i` / `pip install` |
| 3. Docker | Stopped containers, unused images, build cache. Volumes are offered separately | Re-pull / rebuild |
| 4. Caches & toolchains | Xcode DerivedData & DeviceSupport, npm/bun/yarn/pnpm/gradle/go/uv/pip caches, logs, old Claude Code scratchpads, nvm tarballs, unused Android system images | Slower next build |
| 5. Deep scan *(on demand)* | Old iOS simulator runtimes, Rust `target/`, `.next`/`dist` build output, big apps & games (report only) | Grouped as A / B / C by impact |
| 6. Report | Table of GB freed per category, stashes created, worktrees skipped | — |

**Never touched:** `~/.ssh`, `~/.gnupg`, `~/.m2`, keychains, browser profiles, `~/Documents`, `~/Desktop`, `~/Pictures`, `.env` files, plus anything you list in your config.

## 💬 Usage

Invoke it directly:

```
/disk-cleanup
```

Or just talk to Claude Code; the skill triggers on its own:

```
> my disk is full, free up some space
> clean up old worktrees and node_modules
> get me to 200 GB free, do a deep scan
> limpia el disco          # replies in Spanish
> libère de l'espace       # replies in French
```

### What a session looks like

```
> /disk-cleanup

Baseline: 18.4 GB free on /System/Volumes/Data.

Phase 1 — Git worktrees (12 found, 2 skipped as active)
| Repo        | Worktree                         | Branch          | Last activity | Dirty |
|-------------|----------------------------------|-----------------|---------------|-------|
| api         | .claude/worktrees/fix-auth       | fix/auth        | 41 days ago   | no    |
| web         | ../web-feat-onboarding           | feat/onboarding | 12 days ago   | yes   |
| ...         |                                  |                 |               |       |
Remove these 10? Dirty ones will be stashed first. (yes / pick / skip)

> yes

✔ 1 stash created: "backup-before-worktree-removal web-feat-onboarding 2026-01-10"
✔ 10 worktrees removed, branches kept.

Phase 2 — Dependencies in repos inactive for 30+ days ...
```

And at the end:

```
| Category               | Items            | GB freed |
|------------------------|------------------|----------|
| Worktrees              | 10               | 14.2     |
| Stale dependencies     | 23 repos         | 11.8     |
| Docker                 | images + cache   | 27.5     |
| Caches & toolchains    | 14 dirs          | 38.1     |
| iOS simulator runtimes | 3 runtimes       | 71.0     |
| **Total**              |                  | **162.6**|

18.4 GB → 181.0 GB free.
Stashes created: 1 (restore with `git stash apply`).
Still optional: 9 GB of dangling Docker volumes, 2 unused AVDs.
```

*(Numbers are illustrative.)*

## 📦 Installation

### Requirements
- macOS (uses `/System/Volumes/Data`, Xcode and `simctl` paths)
- [Claude Code](https://claude.com/claude-code)
- `git`. Optional, used only if present: `docker` (OrbStack, Docker Desktop or Colima), `xcrun`, `nvm`, `pnpm`, `cargo`, `go`

### Option A: clone and symlink (recommended, easy to update)

```bash
git clone https://github.com/justadev-afk/skill-disk-cleanup.git ~/code/skill-disk-cleanup
mkdir -p ~/.claude/skills
ln -s ~/code/skill-disk-cleanup ~/.claude/skills/disk-cleanup
```

### Option B: clone straight into the skills folder

```bash
git clone https://github.com/justadev-afk/skill-disk-cleanup.git ~/.claude/skills/disk-cleanup
```

### Project-level install (share with a team)

```bash
git clone https://github.com/justadev-afk/skill-disk-cleanup.git .claude/skills/disk-cleanup
```

Restart Claude Code (or start a new session) and check that `/disk-cleanup` appears in the slash-command list.

> The folder under `~/.claude/skills/` **must be named `disk-cleanup`**, matching the skill's `name`.

### Configure (optional, recommended)

```bash
mkdir -p ~/.config/disk-cleanup
cp ~/.claude/skills/disk-cleanup/config.example.md ~/.config/disk-cleanup/config.md
$EDITOR ~/.config/disk-cleanup/config.md
```

Set the directories that hold your repos, paths that must never be deleted, Node versions / AVDs / simulator runtimes to keep, and your Docker backend. If there's no config, Claude asks for your repo roots on the first run and offers to create it.

Use a different location with `export DISK_CLEANUP_CONFIG=/path/to/config.md`.

### Update

```bash
git -C ~/.claude/skills/disk-cleanup pull     # or the path you cloned to
```

### Uninstall

```bash
rm ~/.claude/skills/disk-cleanup              # the symlink (Option A), or the folder (Option B)
rm -rf ~/.config/disk-cleanup                 # optional: your config
```

## 🛡️ Safety notes

- Stashes are named `backup-before-worktree-removal <name> <date>`; recover with `git stash list` and `git stash apply stash@{n}`.
- Docker volumes can hold local databases, so they always get their own separate confirmation and `docker volume prune` is never run blindly.
- AVDs and simulator runtimes are listed with size and last use; only the ones you name are removed.
- Personal apps and games are reported, never deleted.

## 🤝 Contributing

Issues and PRs welcome, especially new cache locations, Linux support, and other Docker backends.
