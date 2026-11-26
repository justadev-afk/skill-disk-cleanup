# Examples

## Prompts that trigger the skill
```
/disk-cleanup
my disk is full
free up some space, I need 50 GB for an Xcode update
clean old worktrees and node_modules, nothing else
just clean Docker, I use Docker Desktop and kind
deep scan, I want 300 GB free
limpia el disco                 → replies in Spanish
libère de l'espace disque       → replies in French
```

## Scoping a run
| You say | What happens |
|---|---|
| "only worktrees" | Phase 1 only, then the report |
| "skip Docker" | Every phase except containers |
| "deep scan, don't delete yet" | Scans everything, shows groups A/B/C, deletes nothing |
| "delete group A" | Deletes the approved group A items from the last scan |
| "dry run" | Same as "don't delete yet" |

## macOS session (excerpt)
```
> /disk-cleanup

Platform: macOS · Baseline: 18.4 GB free on /System/Volumes/Data

Phase 1 — Git worktrees (12 found, 2 skipped as active)
| Repo | Worktree                   | Branch          | Last activity | Dirty |
|------|----------------------------|-----------------|---------------|-------|
| api  | .claude/worktrees/fix-auth | fix/auth        | 41 days ago   | no    |
| web  | ../web-feat-onboarding     | feat/onboarding | 12 days ago   | yes   |
Remove these 10? Dirty ones are stashed first. (yes / pick / skip)

> yes
✔ 1 stash created · 10 worktrees removed · branches kept
```

## Windows session (excerpt)
```
> free up space

Platform: Windows · Baseline: 9.8 GB free on C:

Phase 3 — Containers
Found: Docker Desktop (WSL 2), kind (1 cluster: "dev")
| Item                           | Size    |
|--------------------------------|---------|
| Unused images                  | 21.4 GB |
| Build cache                    |  6.2 GB |
| docker_data.vhdx (on disk)     | 64.0 GB |
Prune images + build cache? The VHDX won't shrink until it's compacted;
I'll give you the elevated commands afterwards. (yes / skip)
```

## Linux session (excerpt)
```
Phase 5 — OS-level cleanup (needs sudo, run these yourself)
| Item                      | Size   | Command                                  |
|---------------------------|--------|------------------------------------------|
| apt cache                 | 1.9 GB | ! sudo apt-get clean                     |
| Old kernels + orphans     | 1.2 GB | ! sudo apt-get autoremove --purge        |
| systemd journal (>2 wks)  | 3.4 GB | ! sudo journalctl --vacuum-time=2weeks   |
| Disabled snap revisions   | 2.7 GB | (list of snap remove --revision ...)     |
```

## Final report
```
| Category                 | Items           | GB freed  |
|--------------------------|-----------------|-----------|
| Worktrees                | 10              | 14.2      |
| Stale dependencies       | 23 repos        | 11.8      |
| Containers               | images + cache  | 27.5      |
| Caches & toolchains      | 14 dirs         | 38.1      |
| Simulator runtimes       | 3               | 71.0      |
| **Total**                |                 | **162.6** |

18.4 GB → 181.0 GB free
Stashes: 1 (git stash apply) · Skipped as active: 2 worktrees
Still optional: 9 GB dangling volumes, 2 unused AVDs
```
*(All numbers are illustrative.)*
