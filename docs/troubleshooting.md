# Troubleshooting

### `/disk-cleanup` doesn't show up
- The folder must be named exactly `disk-cleanup` and contain `SKILL.md` at its top level.
- Start a **new** Claude Code session after installing.
- Symlink/junction: check it resolves (`ls -la ~/.claude/skills/` or `Get-Item "$env:USERPROFILE\.claude\skills\disk-cleanup"`).

### "Deleted" but free space didn't change
- **zsh glob abort:** one unmatched glob makes zsh skip the whole `rm`. The skill runs `setopt null_glob` first; if you ran commands by hand, check that.
- **APFS (macOS):** space returns with a short delay; purgeable space makes Finder and `df` disagree.
- **Docker/VM disks:** sparse images shrink with a delay; on Windows, WSL/Docker VHDX files **never** shrink until compacted (see [platforms/windows.md](platforms/windows.md#wsl-distros-and-docker-vhdx)).
- **WSL:** space freed inside WSL is not visible to Windows until the distro's `ext4.vhdx` is compacted.
- **Open file handles (Linux):** a deleted file still held open by a process keeps using space. `lsof +L1` lists them; restarting that process frees it.

### Windows: "path too long" or "being used by another process"
- Long paths: the skill falls back to `npx rimraf` or `rd /s /q`. You can also enable long paths: `git config --global core.longpaths true` and the `LongPathsEnabled` registry setting (admin).
- Locks: close the IDE/terminal using that folder, or stop `node`/`dotnet` processes. Antivirus scanning `node_modules` can also lock files for a few seconds; retry.

### Linux: "Permission denied" on `/var/lib/docker` or system caches
Those need `sudo`. Claude shows the command; run it yourself with `! sudo <command>` in Claude Code.

### macOS: "Operation not permitted"
TCC/SIP-protected path. The skill skips it; don't disable SIP for a cleanup. Grant *Full Disk Access* to your terminal only if you understand the trade-off.

### A worktree was skipped as "active" but it isn't
Something touched it in the last 3 hours (a file or a commit) or a process has it open. Close that process or run again later. You can lower the window in your [config](configuration.md) (*Thresholds*).

### The scan is slow
`du` on huge trees is the bottleneck. Narrow the **Roots** in your config; the deep scan runs the expensive parts in the background.
