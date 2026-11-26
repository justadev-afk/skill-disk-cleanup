# Windows

## Shell gotchas
- Claude Code on Windows runs its Bash tool through **Git Bash**. Paths look like `/c/Users/<you>`; Windows-only tools are called via PowerShell:
  ```bash
  powershell.exe -NoProfile -Command "<command>"
  ```
  Native env vars: `$USERPROFILE`, `$LOCALAPPDATA`, `$APPDATA`, `$TEMP` are available in Git Bash too (as Windows paths; convert with `cygpath -u "$LOCALAPPDATA"`).
- In Git Bash, `find` is GNU find. In `cmd.exe`, `find` is a different Windows tool: don't mix them.
- **Long paths:** deep `node_modules` trees can exceed 260 chars and make `rm -rf`/`Remove-Item` fail half-way. Use, in order of preference:
  ```bash
  npx --yes rimraf "<path>"
  cmd //c rd /s /q "<windows\\path>"
  ```
  and verify the folder is gone afterwards.
- **Locked files:** running `node`, IDEs, antivirus or the Windows Search indexer can lock files ("being used by another process"). Report what failed; don't kill processes without asking.
- Commands that need Administrator (DISM, `powercfg`, `C:\Windows\...`, compacting VHDX) cannot elevate from the agent's shell. Give the user the exact command to run in an elevated PowerShell.
- Don't use `du` on `C:\Windows` or `C:\Program Files`: slow and mostly not yours to delete.

## Free space
```bash
powershell.exe -NoProfile -Command "(Get-PSDrive C).Free"          # bytes free on C:
powershell.exe -NoProfile -Command "Get-PSDrive -PSProvider FileSystem | Select Name,Used,Free"
```
Record every drive that holds repos, Docker or WSL data.

## In-use check
Windows has no `lsof`. In order of preference:
- Sysinternals `handle.exe "<path>"` if installed (`winget install Microsoft.Sysinternals.Handle`).
- Process command lines:
  ```bash
  powershell.exe -NoProfile -Command "Get-CimInstance Win32_Process | ? { \$_.CommandLine -like '*<path>*' } | Select ProcessId,Name"
  ```
- Fall back to the mtime and recent-commit checks from SKILL.md (they apply on every OS).
- A rename test also reveals locks: if `mv "$w" "$w.tmp"` fails, something has it open (move it back immediately if it succeeds).

## Docker
All container engines, Kubernetes tools and VMs (Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, Lima, Finch, minikube, kind, k3d, ...) are covered in `../containers.md`, with this OS's disk locations.

## WSL (distros and Docker VHDX)
- List distros and their disks:
  ```bash
  wsl.exe -l -v
  powershell.exe -NoProfile -Command "Get-ChildItem \$env:LOCALAPPDATA\Packages -Recurse -Filter ext4.vhdx -ErrorAction SilentlyContinue | Select FullName,Length"
  ```
  (Distros installed with `wsl --import` keep the VHDX wherever they were imported.)
- Clean **inside** each distro using `linux.md` (run commands with `wsl.exe -d <distro> -- <cmd>`), then compact so Windows gets the space back.
- **Compact** (needs Administrator; give the user these commands):
  ```powershell
  wsl --shutdown
  # Windows Pro/Enterprise (Hyper-V module):
  Optimize-VHD -Path "<path>\ext4.vhdx" -Mode Full
  # Windows Home (no Hyper-V): diskpart
  diskpart
    select vdisk file="<path>\ext4.vhdx"
    attach vdisk readonly
    compact vdisk
    detach vdisk
    exit
  ```
- Recent WSL versions can make a distro disk sparse so it shrinks on its own: `wsl --manage <distro> --set-sparse true` (check `wsl --version`; offer it as an option).
- Unused distros (`wsl --unregister <distro>`) delete **everything** in them → group C, explicit confirmation naming the distro.

## Caches
Regenerable; the cost is a slower next install or build. `%VAR%` paths are Windows env vars.
- npm: `%LOCALAPPDATA%\npm-cache` (`npm cache clean --force`)
- Yarn: `%LOCALAPPDATA%\Yarn\Cache` (`yarn cache clean`)
- pnpm: `%LOCALAPPDATA%\pnpm\store` (`pnpm store prune`, never `rm`)
- Bun: `%USERPROFILE%\.bun\install\cache`
- pip: `%LOCALAPPDATA%\pip\Cache` (`pip cache purge`); uv: `%LOCALAPPDATA%\uv\cache` (`uv cache clean`)
- NuGet: `%USERPROFILE%\.nuget\packages` + `%LOCALAPPDATA%\NuGet\v3-cache` (`dotnet nuget locals all --clear`) → slower next restore
- Gradle: `%USERPROFILE%\.gradle\caches`; Cargo: `%USERPROFILE%\.cargo\registry\cache`; Go: `go clean -modcache`
- Playwright: `%LOCALAPPDATA%\ms-playwright`; Puppeteer: `%USERPROFILE%\.cache\puppeteer`
- Visual Studio: `%LOCALAPPDATA%\Microsoft\VisualStudio\*\ComponentModelCache`, `.vs\` folders inside repos; old VS versions' dirs
- VS Code: `%APPDATA%\Code\{Cache,CachedData,CachedExtensionVSIXs}`; old duplicate extension versions in `%USERPROFILE%\.vscode\extensions`
- JetBrains: old version dirs in `%LOCALAPPDATA%\JetBrains\*` (keep the newest per product)
- Temp: `%TEMP%\*` older than 7 days (locked files will fail; that's fine). Old Claude Code scratchpads live under the temp dir too: find them from the current session's scratchpad path and exclude the current session.
- Crash dumps: `%LOCALAPPDATA%\CrashDumps`

## Toolchains
- **nvm-windows**: versions in `%APPDATA%\nvm\v*` (or `%NVM_HOME%`); `nvm list`, `nvm uninstall <v>`. Keep the active + pinned ones.
- **fnm**: `%APPDATA%\fnm\node-versions`. **Volta**: `%LOCALAPPDATA%\Volta\tools\image\node`.
- **pyenv-win**: `%USERPROFILE%\.pyenv\pyenv-win\versions`.
- **rustup**: `rustup toolchain uninstall <old>`.
- **.NET SDKs**: `dotnet --list-sdks`; remove old ones via *Settings → Apps* or the `dotnet-core-uninstall` tool (admin) → group B.
- **Chocolatey**: `%ChocolateyInstall%\lib-bad`, `%TEMP%\chocolatey`. **Scoop**: `scoop cleanup *` and `scoop cache rm *`. **winget**: `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_*\LocalState\DiagOutputDir`.

## Mobile SDKs
- **Android**: SDK in `%LOCALAPPDATA%\Android\Sdk` (`system-images\`, old `build-tools\`, `ndk\`), AVDs in `%USERPROFILE%\.android\avd`.
- **Flutter**: `%LOCALAPPDATA%\Pub\Cache` (`flutter pub cache clean`).

## System cleanup
Most of this needs Administrator → separate confirmation, user runs it in an elevated PowerShell.
- **Recycle Bin**: `Clear-RecycleBin -Force` → group C, ask.
- **Windows Update component store**: `DISM /Online /Cleanup-Image /AnalyzeComponentStore`, then `DISM /Online /Cleanup-Image /StartComponentCleanup` (admin; add `/ResetBase` only if the user accepts losing the ability to uninstall installed updates).
- **Disk Cleanup / Storage Sense**: `cleanmgr /sageset:1` then `cleanmgr /sagerun:1`, or *Settings → System → Storage → Temporary files* (Delivery Optimization files, Windows upgrade logs, previous Windows installation).
- `C:\Windows\Temp\*`, `C:\Windows\Minidump\*`, `C:\Windows\MEMORY.DMP` (admin).
- **Hibernation file** `C:\hiberfil.sys` (size of RAM): `powercfg /h off` (admin) → group B, disables hibernate and Fast Startup.
- Restore points: `vssadmin list shadowstorage` → group B; resize via *System Protection*, don't delete blindly.

## Deep scan extras
- WSL distro disks and Docker VHDX (above) — often the biggest win after a prune.
- Largest folders in the profile:
  ```bash
  powershell.exe -NoProfile -Command "Get-ChildItem \$env:USERPROFILE -Directory -Force -ErrorAction SilentlyContinue | % { [pscustomobject]@{Name=\$_.FullName; GB=[math]::Round(((Get-ChildItem \$_.FullName -Recurse -Force -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum/1GB),2)} } | Sort GB -Desc | Select -First 20"
  ```
  (Slow on big profiles: run in the background. If the user has WizTree/WinDirStat, their export is faster.)
- `bin\` + `obj\` next to `*.csproj` (see SKILL.md § Deep scan).
- Games: Steam `C:\Program Files (x86)\Steam\steamapps`, Epic, Riot, Xbox `C:\XboxGames` → group C; uninstall from the launcher.
- Installers left in `%USERPROFILE%\Downloads` (`*.exe`, `*.msi`, `*.iso`, `*.zip` > 500 MB) → group C.

## Never delete
`%USERPROFILE%\.ssh`, `%USERPROFILE%\.gnupg`, `%USERPROFILE%\.m2` (Maven repository), `%APPDATA%\Microsoft\Credentials`, `%APPDATA%\Microsoft\Protect`, browser profiles (`%LOCALAPPDATA%\Google\Chrome\User Data`, `%LOCALAPPDATA%\Microsoft\Edge\User Data`, `%LOCALAPPDATA%\BraveSoftware`, `%APPDATA%\Mozilla`), `Documents`, `Desktop`, `Pictures`, `Videos`, `Music`, OneDrive folders, anything in `C:\Windows` or `C:\Program Files` except through the tools above, `pagefile.sys`/`swapfile.sys`, any `.env` file, AVDs in bulk, WSL distros in bulk.
