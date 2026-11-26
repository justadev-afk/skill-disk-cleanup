# Containers, Kubernetes and VMs

Phase 3 of SKILL.md. Applies to every OS; OS-specific disk locations are in the tables below.

## 1. Detect what's installed
Check each, they can coexist (e.g. OrbStack + Docker Desktop, or Docker Desktop + Podman):
```bash
for c in docker podman nerdctl finch colima limactl orb rdctl minikube kind k3d multipass vagrant VBoxManage; do
  command -v $c >/dev/null 2>&1 && echo "found: $c"
done
docker context ls 2>/dev/null     # which engine the docker CLI actually talks to
```
On Windows also check `wsl.exe -l -v` (Docker Desktop, Rancher Desktop and Podman each create WSL distros).

Measure each backend's disk **before** proposing anything (sparse/virtual disks: use `du -sk`/real size, never `ls` logical size).

## 2. Engine-level prune (same commands for all Docker-compatible engines)
Show the engine's usage and **wait for confirmation**:
| Engine | Usage | Prune (after confirmation) |
|---|---|---|
| Docker (any backend) | `docker system df` / `-v` | `docker container prune -f` · `docker image prune -a -f` · `docker builder prune -a -f` |
| Podman | `podman system df` | `podman container prune -f` · `podman image prune -a -f` · `podman builder prune -a -f`* |
| nerdctl (containerd, Rancher Desktop, Lima) | `nerdctl system df`* | `nerdctl system prune -a -f` (no `--volumes`) |
| Finch | `finch system df` | `finch system prune -a -f` |

\* availability depends on the version; if a subcommand doesn't exist, fall back to `image prune` / `container prune`.

If several engines/contexts exist, run the prune **per engine** and report each separately.

**Volumes always need a separate confirmation**, per engine: anonymous dangling ones (`docker volume ls -qf dangling=true | grep -E '^[0-9a-f]{64}$'`) and named volumes over 1 GB of projects that look dead. Never `volume prune` blindly: named volumes can hold local databases.

## 3. Backend disk locations and how space comes back

### Docker Desktop
| OS | Disk | Reclaim |
|---|---|---|
| macOS | `~/Library/Containers/com.docker.docker/Data/vms/0/data/Docker.raw` | Sparse; returns after prune, sometimes only after restarting Docker Desktop. |
| Windows (WSL 2) | `%LOCALAPPDATA%\Docker\wsl\disk\docker_data.vhdx` (newer) / `%LOCALAPPDATA%\Docker\wsl\data\ext4.vhdx` (older) | **Does not shrink by itself.** Prune, quit Docker Desktop, `wsl --shutdown`, then compact (windows.md § WSL). |
| Windows (Hyper-V) | `C:\ProgramData\DockerDesktop\vm-data\DockerDesktop.vhdx` | Compact with `Optimize-VHD` (admin). |
| Linux | `~/.docker/desktop/vms/0/data/Docker.raw` | Sparse; returns after prune. |

Custom location: *Settings → Resources → Advanced → Disk image location*. Docker Desktop also offers *Troubleshoot → Clean / Purge data* — that wipes **everything including volumes** → group C, only if the user explicitly asks.

### OrbStack (macOS)
`~/Library/Group Containers/*.dev.orbstack/data/data.img.raw` (sparse). `~/OrbStack` is a view of the same data, don't count it twice. Shrinks with a delay; restarting OrbStack speeds it up. OrbStack Linux machines (`orb list`) live in the same image; `orb delete <machine>` → group C.

### Colima (macOS, Linux)
`~/.colima/_lima/<profile>/diffdisk`. After prune: `colima ssh -- sudo fstrim -a` to return space. Unused profiles (`colima list`): `colima delete <profile>` → group C.

### Rancher Desktop
| OS | Disk |
|---|---|
| macOS | `~/Library/Application Support/rancher-desktop/lima/0/diffdisk` |
| Windows | `%LOCALAPPDATA%\rancher-desktop\distro-data\ext4.vhdx` (compact like WSL) |
| Linux | `~/.local/share/rancher-desktop/lima/0/diffdisk` |

It can run `moby` (use `docker`) or `containerd` (use `nerdctl --namespace k8s.io` for Kubernetes images). Check `rdctl list-settings` for the engine.

### Podman / Podman Desktop
- Linux native: `~/.local/share/containers/storage` (rootless) or `/var/lib/containers/storage` (rootful, sudo).
- macOS/Windows machine: `podman machine list`; disk under `~/.local/share/containers/podman/machine/` (macOS) or WSL distro `podman-machine-default` (Windows, compact like WSL). `podman machine ssh -- sudo fstrim -a` after prune. Unused machines: `podman machine rm <name>` → group C.

### Lima / Finch
- Lima: `~/.lima/<instance>/diffdisk`; `limactl list`; unused instances `limactl delete <name>` → group C.
- Finch: `~/.finch` (macOS); `finch vm` manages the VM.

## 4. Local Kubernetes
Clusters hold images and persistent volumes; deleting a cluster deletes its data → group B/C, ask per cluster.
| Tool | List | Size | Remove |
|---|---|---|---|
| minikube | `minikube profile list` | `~/.minikube` (also `~/.minikube/cache` — safe to clear) | `minikube delete -p <profile>`; `minikube delete --all --purge` only on explicit request |
| kind | `kind get clusters` | runs as Docker containers + their volumes | `kind delete cluster --name <name>` |
| k3d | `k3d cluster list` | Docker containers + volumes | `k3d cluster delete <name>` |
| Docker Desktop K8s | *Settings → Kubernetes* | inside the Docker Desktop disk | *Reset Kubernetes cluster* (UI) |
| Rancher Desktop K8s | `rdctl` | inside its disk | *Troubleshooting → Reset Kubernetes* (UI) |

Images pulled for Kubernetes under containerd: `nerdctl --namespace k8s.io image prune -a`.

## 5. Other VMs (deep scan, group C)
Never delete a VM without the user naming it. List with size and last use:
- **Multipass**: `multipass list`; `multipass delete <name> && multipass purge`.
- **Vagrant**: `vagrant global-status --prune`; boxes in `~/.vagrant.d/boxes` (`vagrant box prune` removes outdated box versions → group A/B).
- **VirtualBox**: `VBoxManage list vms`, disks in `~/VirtualBox VMs`.
- **UTM / Parallels / VMware** (macOS): `~/Library/Containers/com.utmapp.UTM`, `~/Parallels`, `~/Virtual Machines.localized`.
- **Hyper-V** (Windows): `Get-VM | Select Name,State` (admin).
- **WSL distros**: windows.md § WSL.
