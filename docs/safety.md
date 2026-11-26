# Safety model

`disk-cleanup` is built around one promise: **nothing is deleted unless you said yes to it, and no work is ever lost.**

## Guarantees
1. **Confirmation per phase.** Every phase is *scan → table → your explicit "yes" → delete*. Approving one phase does not approve the next. You can approve a subset ("only the first three").
2. **Uncommitted work is stashed and verified.** Before removing a dirty worktree, Claude runs `git stash push -u` and checks the stash actually appears in `git stash list`. If it doesn't, it stops and investigates.
3. **Branches are never deleted.** Removing a worktree keeps its branch, so committed and unpushed work stays.
4. **Active worktrees are skipped.** A worktree is left alone if a process has files open in it, a file changed in the last 3 hours, or its branch got a commit in the last 3 hours. This protects other Claude sessions, agents and editors working in parallel.
5. **Never-delete list.** Keys, credentials, browser profiles, personal folders, `.env` files, the Maven repo and your config's list are never offered.
6. **Volumes, clusters, VMs and WSL distros** always get their own confirmation, one by one, because they can hold data that doesn't come back.
7. **No silent sudo/admin.** Steps that need elevation are listed separately; when a password or UAC prompt is needed, you run the command yourself.
8. **Personal stuff is reported, not deleted.** Games, apps, trash, downloads, device backups: Claude shows sizes; you decide and act.

## Impact groups (deep scan)
| Group | Meaning | Examples |
|---|---|---|
| **A** | No impact on daily work | Download caches, old simulator runtimes, unused system images |
| **B** | Low impact, your call | Node versions you might need, ML model caches, hibernation file |
| **C** | Personal data or apps | Games, VMs, WSL distros, trash, device backups |

## Recovering
| What | How |
|---|---|
| Stashed changes | `git -C <repo> stash list` → `git -C <repo> stash apply stash@{n}` (or `git stash branch <name> stash@{n}`) |
| Removed worktree | `git -C <repo> worktree add <path> <branch>`: the branch is still there |
| `node_modules` / venv | `npm i` / `pnpm i` / `pip install -r requirements.txt` |
| Docker images | `docker pull` / rebuild |
| Node versions | `nvm install <v>` (or fnm/volta) |
| Simulator runtimes | Xcode → Settings → Platforms, or `xcodebuild -downloadPlatform iOS` |
| Android system images | Android Studio → SDK Manager, or `sdkmanager "system-images;..."` |

What **can't** be recovered: Docker volumes, Kubernetes clusters, VMs, WSL distros and trash. That's why they're never deleted without you naming them.
