# Linux (and WSL)

## Shell gotchas
- If the shell is zsh, `setopt null_glob` before globbing into dirs that may be empty.
- GNU tools: `stat -c %Y`, `du -sb` available.
- `sudo` may prompt for a password the agent cannot type. Show the command and let the user run it (`! sudo ...` in Claude Code).
- Use `-xdev` with `find`/`du` on `/` so you don't descend into other mounts (`/proc`, `/mnt/c` on WSL, network shares).
- **WSL:** never scan `/mnt/c` etc. from inside WSL (slow and the wrong filesystem). Windows-side cleanup belongs to `windows.md`.

## Free space
```bash
df -k --output=avail "$HOME" | tail -1     # KB available on the filesystem holding $HOME
df -h -x tmpfs -x devtmpfs                 # overview of all real filesystems
```
If `/`, `/home` and `/var` are separate filesystems, record each one.

## In-use check
```bash
lsof +D "$w" 2>/dev/null | head
fuser -vm "$w" 2>&1 | head     # alternative
```

## Docker
All container engines, Kubernetes tools and VMs (Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, Lima, Finch, minikube, kind, k3d, ...) are covered in `../containers.md`, with this OS's disk locations.

## Caches
Regenerable; the cost is a slower next install or build.
- `~/.cache/*` — list the top entries by size: commonly `pip`, `uv`, `yarn`, `pnpm`, `go-build`, `ms-playwright`, `puppeteer`, `pre-commit`, `JetBrains`, `mesa_shader_cache`, `thumbnails`, `electron`, `node-gyp`.
- `~/.npm/_cacache` (`npm cache clean --force`), `~/.bun/install/cache`, pnpm store at `~/.local/share/pnpm/store` (`pnpm store prune`, never `rm`).
- `~/.gradle/caches`, `~/.cargo/registry/cache`, `go clean -modcache`.
- `~/.cache/huggingface`, `~/.cache/torch`, `~/.ollama/models` → **group B** (large, slow to re-download).
- IDEs: old version dirs under `~/.cache/JetBrains/*` and `~/.local/share/JetBrains/*` (keep the newest per product); VS Code `~/.config/Code/{Cache,CachedData,CachedExtensionVSIXs}`.
- Old Claude Code scratchpads: `/tmp/claude-$(id -u)/` (exclude the current session).

## Toolchains
- **nvm**: `~/.nvm/.cache` always safe; versions in `~/.nvm/versions/node/*`.
- **fnm**: `~/.local/share/fnm/node-versions`. **Volta**: `~/.volta/tools/image/node`. **asdf / mise**: `~/.asdf/installs/*`, `~/.local/share/mise/installs/*`.
- **pyenv**: `~/.pyenv/versions/*`. **conda**: `conda clean --all` (envs themselves are group B).
- **rustup**: remove old toolchains with `rustup toolchain uninstall`.
- **SDKMAN!**: `~/.sdkman/candidates/*/` old versions; `sdk flush` clears its caches.
- **Linuxbrew**: `brew cleanup -s --prune=all`.

## Mobile SDKs
- **Android**: SDK in `~/Android/Sdk` (`system-images/`, old `build-tools/`, `ndk/`), AVDs in `~/.android/avd`.
- **Flutter**: `~/.pub-cache` (`flutter pub cache clean`).

## System cleanup
All of these need `sudo` → separate confirmation (ground rule 5).
- **Package caches**: Debian/Ubuntu `sudo apt-get clean` + `sudo apt-get autoremove --purge` (also removes old kernels; show what it will remove first with `apt-get -s autoremove`); Fedora/RHEL `sudo dnf clean all`, `sudo dnf autoremove`; Arch `sudo paccache -rk2` and `sudo pacman -Rns $(pacman -Qtdq)`; openSUSE `sudo zypper clean -a`.
- **Snap**: old disabled revisions — `snap list --all | awk '/disabled/{print $1, $3}'` then `sudo snap remove <name> --revision=<rev>`; `sudo snap set system refresh.retain=2`.
- **Flatpak**: `flatpak uninstall --unused`.
- **systemd journal**: `journalctl --disk-usage`, then `sudo journalctl --vacuum-time=2weeks` (or `--vacuum-size=500M`).
- **Core dumps**: `/var/lib/systemd/coredump/*` (`coredumpctl list` to show them).
- **Old logs**: `/var/log/*.gz`, `/var/log/*.[0-9]`.
- **Trash**: `~/.local/share/Trash` → group C, ask.
- **Thumbnails**: `~/.cache/thumbnails`.

## Deep scan extras
- Largest dirs under `$HOME`: `du -xh --max-depth=2 ~ 2>/dev/null | sort -rh | head -30`.
- Large files: `find ~ -xdev -type f -size +2G 2>/dev/null`.
- Steam: `~/.local/share/Steam/steamapps` (or `~/.steam/steam/steamapps`) → group C.
- Old VM images: `~/.local/share/libvirt/images`, `/var/lib/libvirt/images`, `~/VirtualBox VMs`, `~/.vagrant.d/boxes` → group C.
- **WSL**: after cleaning inside WSL, the space only returns to Windows when the distro's `ext4.vhdx` is compacted. Tell the user and point to the WSL section of `windows.md`.

## Never delete
`~/.ssh`, `~/.gnupg`, `~/.m2` (Maven repository), `~/.local/share/keyrings`, `~/.password-store`, browser profiles (`~/.mozilla`, `~/.config/google-chrome`, `~/.config/chromium`, `~/.config/BraveSoftware`, `~/.config/microsoft-edge`, `~/snap/firefox`), `~/Documents`, `~/Desktop`, `~/Pictures`, `~/Videos`, `~/Music`, `/etc`, `/boot` (except via the package manager), any `.env` file, AVDs in bulk, Docker volumes in bulk.
