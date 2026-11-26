# Changelog

## 2.0.0
- Cross-platform: macOS, Linux, Windows and WSL, with per-OS reference files in `docs/platforms/`.
- New `docs/containers.md`: Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, Lima, Finch, nerdctl, minikube, kind, k3d and other VMs, including WSL/VHDX compaction on Windows.
- New OS-level cleanup phase (package caches, journals, crash dumps, Windows component store), always with separate confirmation for sudo/admin steps.
- New docs: installation, configuration, examples, safety, troubleshooting.
- Config: `Containers` and `Thresholds` sections.
- One-command install: `npx skills add justadev-afk/skill-disk-cleanup -g -a claude-code`.

## 1.0.0
- Initial release for macOS: worktrees, stale dependencies, Docker, caches, deep scan, report.
