<div align="center">

# 🧹 disk-cleanup

### A Claude Code skill that wins back hundreds of GB on your dev machine, without losing a single line of work.

![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows%20%2B%20WSL-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Confirm first](https://img.shields.io/badge/deletes-only%20after%20you%20say%20yes-2ea44f?style=for-the-badge)

**"Your disk is almost full."**
You type `/disk-cleanup`. Claude hunts down forgotten worktrees, stale `node_modules`,
dead container images, bloated WSL disks, 100 GB of simulators you never open,
and asks before touching anything.

[Install](#-installation) · [What it cleans](#%EF%B8%8F-what-it-cleans) · [Usage](#-usage) · [Docs](docs/README.md)

</div>

---

## ✨ Why this skill

Dev machines fill up in places nobody looks: worktrees from finished branches, `node_modules` in repos untouched for months, container layers, Docker/WSL virtual disks that never shrink, Xcode DerivedData, simulator runtimes, Rust `target/`, `bin/obj`, Node tarballs that version managers keep forever.

`disk-cleanup` knows where all of that lives on **macOS, Linux and Windows**, measures it, and walks you through it **one category at a time**.

| | |
|---|---|
| 🛑 **Always asks first** | Every phase is *scan → table → your "yes" → delete*. Approve all, a subset, or nothing. Dry runs supported. |
| 💾 **Never loses work** | Dirty worktrees are stashed (and the stash is verified) before removal. Branches are never deleted. |
| 🤝 **Plays nice with other agents** | Worktrees in use by another session or editor (open files, recent edits, recent commits) are skipped. |
| 🖥️ **Three OSes, one skill** | macOS, Linux, Windows and WSL, each with its own paths, gotchas and system cleanup. |
| 🐳 **Every container stack** | Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, Lima, Finch, minikube, kind, k3d, including compacting WSL/VHDX disks. |
| 🔐 **No silent sudo** | Steps needing `sudo` or Administrator are listed apart; you run them yourself. |
| 🌍 **Speaks your language** | Written in English, replies in whatever language you use. English by default. |
| 📊 **Honest numbers** | Measures freed space with free-space deltas, not `du`, which overcounts hardlinks and clones. |

## 🗑️ What it cleans

| Phase | What | 🍎 | 🐧 | 🪟 | Cost of deleting |
|---|---|:-:|:-:|:-:|---|
| 1. Git worktrees | Finished worktrees, incl. `.claude/worktrees/` and old scratchpads | ✅ | ✅ | ✅ | None: dirty changes stashed, branches kept |
| 2. Stale dependencies | `node_modules`, `venv`, `.venv` in repos inactive 30+ days | ✅ | ✅ | ✅ | One `npm i` / `pip install` |
| 3. Containers & VMs | Stopped containers, unused images, build cache; volumes, clusters and VMs separately | ✅ | ✅ | ✅ | Re-pull / rebuild |
| 4. Caches & toolchains | npm, pnpm, yarn, bun, pip, uv, NuGet, Gradle, Cargo, Go, Playwright, IDE caches, Xcode DerivedData, old Node versions, Android images | ✅ | ✅ | ✅ | Slower next build |
| 5. OS-level | apt/dnf/pacman caches, journals, snaps, crash dumps, Windows component store, temp | ✅ | ✅ | ✅ | Needs sudo/admin |
| 6. Deep scan *(on demand)* | Simulator runtimes, WSL disks, Rust `target/`, `.next`/`dist`, `bin/obj`, ML caches, games (report only) | ✅ | ✅ | ✅ | Grouped A / B / C by impact |
| 7. Report | GB freed per category, stashes created, worktrees skipped | ✅ | ✅ | ✅ | — |

**Never touched:** SSH/GPG keys, `~/.m2`, keychains and credential stores, browser profiles, `Documents`/`Desktop`/`Pictures`, iCloud/OneDrive, `.env` files, plus anything in your config. Full lists: [macOS](docs/platforms/macos.md#never-delete) · [Linux](docs/platforms/linux.md#never-delete) · [Windows](docs/platforms/windows.md#never-delete).

## 💬 Usage

```
/disk-cleanup
```

Or just talk to Claude Code; the skill triggers on its own:

```
> my disk is full, free up some space
> only clean Docker, I use Docker Desktop and kind
> deep scan, I want 300 GB free, don't delete anything yet
> limpia el disco          # replies in Spanish
```

### What it looks like

```
> /disk-cleanup

Platform: macOS · Baseline: 18.4 GB free

Phase 1 — Git worktrees (12 found, 2 skipped as active)
| Repo | Worktree                   | Branch          | Last activity | Dirty |
|------|----------------------------|-----------------|---------------|-------|
| api  | .claude/worktrees/fix-auth | fix/auth        | 41 days ago   | no    |
| web  | ../web-feat-onboarding     | feat/onboarding | 12 days ago   | yes   |
Remove these 10? Dirty ones are stashed first. (yes / pick / skip)

> yes
✔ 1 stash created · 10 worktrees removed · branches kept
...

| Category            | Items          | GB freed  |
|---------------------|----------------|-----------|
| Worktrees           | 10             | 14.2      |
| Stale dependencies  | 23 repos       | 11.8      |
| Containers          | images + cache | 27.5      |
| Caches & toolchains | 14 dirs        | 38.1      |
| Simulator runtimes  | 3              | 71.0      |
| **Total**           |                | **162.6** |
```
*(Illustrative numbers.)* More in [docs/examples.md](docs/examples.md), including Windows and Linux sessions.

## 📦 Installation

### ⚡ One command (any OS)

```bash
npx skills add justadev-afk/skill-disk-cleanup -g -a claude-code
```

Uses the [`skills`](https://github.com/vercel-labs/skills) CLI (Node.js 22.20+). `-g` installs it for all your projects; drop it to install into the current project only. Update with `npx skills update`, remove with `npx skills remove -g disk-cleanup`.

### Manual (git clone)

The folder must end up as `~/.claude/skills/disk-cleanup` (Windows: `%USERPROFILE%\.claude\skills\disk-cleanup`).

**macOS / Linux / WSL**
```bash
git clone https://github.com/justadev-afk/skill-disk-cleanup.git ~/code/skill-disk-cleanup
mkdir -p ~/.claude/skills && ln -s ~/code/skill-disk-cleanup ~/.claude/skills/disk-cleanup
```

**Windows (PowerShell, no admin needed)**
```powershell
git clone https://github.com/justadev-afk/skill-disk-cleanup.git "$env:USERPROFILE\code\skill-disk-cleanup"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\disk-cleanup" -Target "$env:USERPROFILE\code\skill-disk-cleanup"
```

Start a new Claude Code session and `/disk-cleanup` is there. Update with `git pull`.

Full guide (direct clone, project-level install, update, uninstall): **[docs/installation.md](docs/installation.md)**.

### Configure (optional)
Tell it where your repos are, what to never touch and what to keep:
```bash
mkdir -p ~/.config/disk-cleanup && cp ~/.claude/skills/disk-cleanup/config.example.md ~/.config/disk-cleanup/config.md
```
Without a config, Claude asks for your repo folders on the first run. See **[docs/configuration.md](docs/configuration.md)**.

## 📚 Docs

| | |
|---|---|
| [Installation](docs/installation.md) | All OSes, symlink/junction, project-level, uninstall |
| [Configuration](docs/configuration.md) | Roots, never-delete, keep lists, thresholds |
| [Examples](docs/examples.md) | Prompts, scoped runs, sessions per OS |
| [Safety](docs/safety.md) | Guarantees, impact groups, how to recover anything |
| [Containers](docs/containers.md) | Every engine, Kubernetes tool and VM it understands |
| [Troubleshooting](docs/troubleshooting.md) | Space not coming back, long paths, permissions |
| Platforms | [macOS](docs/platforms/macos.md) · [Linux](docs/platforms/linux.md) · [Windows](docs/platforms/windows.md) |

## 🗂️ Repo layout
```
SKILL.md                 # the workflow Claude follows (cross-platform)
config.example.md        # template for your private config
docs/
  platforms/             # per-OS paths and commands (read by Claude during a run)
  containers.md          # all container engines, k8s tools, VMs
  installation.md  configuration.md  examples.md  safety.md  troubleshooting.md
CHANGELOG.md
```

## 🤝 Contributing

Issues and PRs welcome, especially new cache locations, distro-specific cleanup, and container backends. Keep `SKILL.md` OS-agnostic; OS-specific details go in `docs/platforms/`, container ones in `docs/containers.md`.
