# Installation

The skill is a folder that Claude Code loads from its skills directory. The folder **must be named `disk-cleanup`** (it matches the skill's `name`).

| | Personal skills folder | Project skills folder |
|---|---|---|
| macOS / Linux / WSL | `~/.claude/skills/disk-cleanup` | `<project>/.claude/skills/disk-cleanup` |
| Windows | `%USERPROFILE%\.claude\skills\disk-cleanup` | `<project>\.claude\skills\disk-cleanup` |

## Requirements
- [Claude Code](https://claude.com/claude-code) (CLI, desktop app or IDE extension)
- `git`
- **Windows:** Git for Windows (Claude Code uses its Git Bash) and PowerShell 5.1+ (built in)
- Optional, used only if present: Docker Desktop / OrbStack / Colima / Rancher Desktop / Podman, `xcrun`, `nvm` / `fnm` / `volta`, `pnpm`, `cargo`, `go`, `dotnet`, WSL

---

## Quick install with npx (macOS, Linux, WSL, Windows)
Uses the [`skills`](https://github.com/vercel-labs/skills) CLI. Requires Node.js 22.20 or later.

```bash
# for all your projects (user-level, ~/.claude/skills)
npx skills add justadev-afk/skill-disk-cleanup -g -a claude-code

# only for the current project (.claude/skills)
npx skills add justadev-afk/skill-disk-cleanup -a claude-code
```
Drop `-a claude-code` to pick other agents interactively. Add `-y` to skip prompts.

```bash
npx skills list                          # installed skills
npx skills update                        # update
npx skills remove -g disk-cleanup        # uninstall (drop -g for a project install)
```

---

## macOS / Linux / WSL

### Option A: clone + symlink (recommended)
Keeps the repo wherever you like, `git pull` updates the skill instantly.
```bash
git clone https://github.com/justadev-afk/skill-disk-cleanup.git ~/code/skill-disk-cleanup
mkdir -p ~/.claude/skills
ln -s ~/code/skill-disk-cleanup ~/.claude/skills/disk-cleanup
```

### Option B: clone straight into the skills folder
```bash
git clone https://github.com/justadev-afk/skill-disk-cleanup.git ~/.claude/skills/disk-cleanup
```

> **WSL:** install it inside WSL if you run Claude Code inside WSL, or on the Windows side if you run Claude Code on Windows. Each install only sees its own `~/.claude`.

---

## Windows (PowerShell)

### Option A: clone + junction (recommended, no admin needed)
```powershell
git clone https://github.com/justadev-afk/skill-disk-cleanup.git "$env:USERPROFILE\code\skill-disk-cleanup"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\disk-cleanup" -Target "$env:USERPROFILE\code\skill-disk-cleanup"
```
`cmd.exe` equivalent: `mklink /J "%USERPROFILE%\.claude\skills\disk-cleanup" "%USERPROFILE%\code\skill-disk-cleanup"`

### Option B: clone straight into the skills folder
```powershell
git clone https://github.com/justadev-afk/skill-disk-cleanup.git "$env:USERPROFILE\.claude\skills\disk-cleanup"
```

---

## Project-level install (share with a team)
```bash
git submodule add https://github.com/justadev-afk/skill-disk-cleanup.git .claude/skills/disk-cleanup
# or a plain clone if you don't want a submodule
```

## Verify
Start a new Claude Code session and type `/`. `disk-cleanup` should appear in the list. Or ask: *"what skills do you have?"*

## Configure (optional, recommended)
```bash
mkdir -p ~/.config/disk-cleanup
cp ~/.claude/skills/disk-cleanup/config.example.md ~/.config/disk-cleanup/config.md
```
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\disk-cleanup" | Out-Null
Copy-Item "$env:USERPROFILE\.claude\skills\disk-cleanup\config.example.md" "$env:USERPROFILE\.config\disk-cleanup\config.md"
```
See [configuration.md](configuration.md).

## Update
```bash
git -C ~/.claude/skills/disk-cleanup pull          # follows the symlink/junction
```

## Uninstall
```bash
rm ~/.claude/skills/disk-cleanup                    # symlink (Option A)
rm -rf ~/.claude/skills/disk-cleanup                # folder (Option B)
rm -rf ~/.config/disk-cleanup                       # optional: your config
```
```powershell
Remove-Item "$env:USERPROFILE\.claude\skills\disk-cleanup"              # junction: removes only the link
Remove-Item -Recurse -Force "$env:USERPROFILE\.config\disk-cleanup"     # optional
```
