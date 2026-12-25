# free-storage

Frees regenerable disk space on macOS and Linux: project build outputs, package-manager caches, app and
browser caches, the regenerable part of macOS "System Data", logs, Xcode leftovers, Time Machine local
snapshots, old snap revisions and stale git worktrees. Everything it removes is
rebuilt or re-downloaded when needed.

[![free-storage on macOS: install, preview, clean. Click to watch the 75-second tutorial.](docs/media/free-storage-macos-preview.gif)](https://github.com/mgilangjanuar/free-storage/releases/download/v0.9.0/free-storage-macos.mp4)

▶ [Watch the 75-second macOS tutorial](https://github.com/mgilangjanuar/free-storage/releases/download/v0.9.0/free-storage-macos.mp4): installing, previewing with `--dry-run`, cleaning, and the modes.

Linux support covers Ubuntu (desktop and server, any architecture) and other Debian-based distributions;
the apt and snap steps are skipped where those tools are missing. It needs only bash, coreutils, findutils
and procps.

## Install

Debian, Ubuntu and derivatives (any architecture), with updates through `apt upgrade`:

```sh
curl -fsSL https://raw.githubusercontent.com/mgilangjanuar/free-storage/gh-pages/key.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/free-storage.gpg
echo "deb [signed-by=/usr/share/keyrings/free-storage.gpg] https://raw.githubusercontent.com/mgilangjanuar/free-storage/gh-pages stable main" \
  | sudo tee /etc/apt/sources.list.d/free-storage.list
sudo apt update && sudo apt install free-storage
```

Each [release](https://github.com/mgilangjanuar/free-storage/releases) also has the `.deb`, for
`sudo apt install ./free-storage_<version>_all.deb`.

macOS or Linux with Homebrew:

```sh
brew tap mgilangjanuar/free-storage https://github.com/mgilangjanuar/free-storage
brew trust mgilangjanuar/free-storage
brew install free-storage
```

Any other Linux:

```sh
sudo curl -fsSL https://raw.githubusercontent.com/mgilangjanuar/free-storage/main/bin/free-storage \
  -o /usr/local/bin/free-storage
sudo chmod +x /usr/local/bin/free-storage
```

## Usage

```sh
free-storage --dry-run                     # preview, removes nothing
free-storage                               # low mode, the safe default
free-storage --mode balanced               # also app/browser caches, system data, logs, Xcode or snap, Docker
free-storage --mode aggressive --dry-run   # preview every cleanup, including the destructive ones
free-storage --mode balanced --hf          # options add to a mode
free-storage --root ~/code                 # scan one directory for projects instead of $HOME
```

| Mode | Includes |
|---|---|
| `low` (default) | Project build outputs, clean idle git worktrees, package-manager caches |
| `balanced` | `low` + `--app-caches --system-data --logs --docker`, plus `--xcode` on macOS or `--snap` on Linux |
| `aggressive` | Every option below, same as `--all`. Also deletes named Docker volumes, stale `node_modules`, Hugging Face models, the Trash and Time Machine local snapshots. |

| Option | Removes |
|---|---|
| (low) | Project build outputs: Rust `target` (next to `Cargo.toml`), `.next` / `.turbo` / `playwright-report` / `test-results` (next to `package.json`), `.pytest_cache`, `.mypy_cache`, `.ruff_cache`. Clean linked git worktrees that are idle (see Safety). npm, pnpm, yarn, bun, pip, Homebrew, Go, CocoaPods, Composer, Cargo, Gradle and uv caches. On Linux, downloaded apt packages (`apt-get clean`, needs root). |
| `--app-caches` | macOS: third-party caches in `~/Library/Caches` (browsers such as Chrome, Firefox, Edge, Arc, Brave; Spotify; and so on), Chromium/Electron caches of apps like Slack, VS Code, Discord, Notion. With Full Disk Access: Apple Mail's opened attachments and sandboxed apps' caches. Linux: `~/.cache` (except the Hugging Face, Playwright, uv and Poetry folders), Chromium/Electron caches in `~/.config`, snap app caches (`~/snap/*/common/.cache`) and Flatpak app caches (`~/.var/app/*/cache`). |
| `--system-data` | The regenerable part of what macOS reports as System Data. macOS: third-party app caches in the per-user cache folder under `/var/folders` (GPU and Metal shader caches, clang module cache; Apple's own are kept), files in the per-user temp folder untouched for `TEMP_DAYS` days (default 3, as macOS does at boot), and iPhone/iPad firmware (`.ipsw`) downloaded by Finder. Both OSes: installers Electron apps downloaded for their own updates (`*-updater`), extension packages kept by VS Code and its forks (`CachedExtensionVSIXs`), and the settings, caches and logs of JetBrains IDE and Android Studio versions that a newer version replaced, when unused for `STALE_DAYS` days. Linux: systemd core dumps older than `LOG_DAYS` days (needs root). |
| `--logs` | Logs and crash reports older than `LOG_DAYS` days (default 7). macOS: `~/Library/Logs`, and with root `/Library/Logs/DiagnosticReports` and rotated files in `/var/log`. Linux: rotated and compressed files in `/var/log`, crash reports in `/var/crash`, and the systemd journal (`journalctl --vacuum-time`); needs root. |
| `--xcode` | macOS only. DerivedData, iOS/watchOS/tvOS device support files and device logs, simulator caches, unavailable simulators, simulator runtimes macOS marked unusable |
| `--snapshots` | macOS only. Time Machine local snapshots (`tmutil deletelocalsnapshots`), often the largest part of System Data. Backups on your Time Machine disk are not touched; you lose only the local restore points made while that disk was away. |
| `--snap` | Linux only. Disabled snap revisions, which snapd keeps for rollback; needs root |
| `--docker` | Unused Docker images, build cache and unused anonymous volumes (hash-named leftovers from removed containers). Named volumes are kept. Volume cleanup needs Docker Engine 23+. |
| `--docker-named-volumes` | Everything `--docker` removes, plus unused named volumes (`docker volume prune -a`). A stopped compose stack's database volumes count as unused, so this deletes that local data. |
| `--node-modules` | `node_modules` in projects with no file changed in `STALE_DAYS` days (default 30) |
| `--hf` | The Hugging Face model cache (`$HF_HOME` or `~/.cache/huggingface`) |
| `--trash` | Empties the Trash (`~/.Trash` on macOS, needs Full Disk Access; `~/.local/share/Trash` on Linux) |
| `--force-uv` | Cleans the uv cache even while another uv process holds its lock |
| `--all` | Every option above, same as `--mode aggressive`. Run it with `--dry-run` first. |

Each run ends with a list of large things it never deletes, for you to review: Downloads, the Trash, the
Hugging Face cache and unused named Docker volumes. On macOS it also lists iOS backups, Xcode archives,
simulator data and runtimes, the Docker Desktop disk image, `Install macOS` apps and Time Machine local
snapshots, plus swap and unified logs that macOS manages itself, so you can see what makes up System Data.

## Root

Run free-storage as your own user. The steps that need root (system logs; on Linux also the apt cache,
snap revisions and core dumps) use `sudo` only when it does not ask for a password, so a run never stops
at a prompt and works from cron. To include them, refresh sudo first or run as root:

```sh
sudo -v && free-storage --mode balanced
```

Without root they are skipped with a note. Running the whole tool with `sudo` cleans root's home instead of
yours, and it warns you when you do.

## Safety

- Build outputs are left in place while their project is in use: a program other than a shell runs in the project or
  from the build folder, or the build folder was written in the last 10 minutes. The run says which and why.
- App caches are skipped while their app is running, or when the cache was written in the last 10 minutes.
  Quit an app to include its cache.
- Apple system caches (`com.apple.*`, and folders named after a macOS framework or its daemon) and Playwright's browser downloads are never removed.
- Git worktrees with uncommitted changes are left in place.
- Git worktrees in use are left in place: a process runs inside it, or a file or its git state (HEAD, index,
  reflog) changed in the last `WORKTREE_DAYS` days (default 7).
- When scanning `$HOME` for projects it skips `Library`, `Applications`, `OrbStack`, `Movies`, `Music`,
  `Pictures`, `Public`, `Videos`, `snap`, `.Trash` and top-level dotfolders, and it refuses to scan `/`.
- On macOS, Mail, sandboxed app caches and the Trash need Full Disk Access for your terminal
  (System Settings → Privacy & Security → Full Disk Access). Without it they are skipped, not prompted for.

Set `FREE_STORAGE_ROOT` to change the default project root.

## License

MIT
