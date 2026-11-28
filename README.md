# mac-cleaner

A fast, safe CLI tool for reclaiming disk space on macOS.

English | [Polski](docs/README_PL.md) | [Deutsch](docs/README_DE.md) | [Українська](docs/README_UA.md) | [Русский](docs/README_RU.md) | [Français](docs/README_FR.md)

## Features

### System Caches
- **User App Caches** — `~/Library/Caches/` (safe). Cache folders covered by a dedicated flag are not included, so skipping or keeping that item also protects its data: `com.apple.Safari` (`--safari`), `Google/Chrome` (`--chrome`), `Firefox` (`--firefox`), `yarn` (`--yarn`), `Homebrew` (`--homebrew`), `CocoaPods` (`--cocoapods`), `pip` (`--pip`), `Adobe` (`--adobe`), `com.bohemiancoding.sketch3` (`--sketch`), `com.microsoft.teams2` (`--teams`).
- **User Logs** — `~/Library/Logs/` (safe)
- **QuickLook Thumbnails** — per-user QuickLook cache (safe)

### Browser Data
- **Safari Cache** — `~/Library/Caches/com.apple.Safari/` (moderate)
- **Chrome Cache** — `~/Library/Caches/Google/Chrome/` across all profiles (moderate)
- **Firefox Cache** — `~/Library/Caches/Firefox/` (moderate)

### Developer Caches
- **Xcode DerivedData** — `~/Library/Developer/Xcode/DerivedData/` (risky)
- **npm Cache** — `~/.npm/` (moderate)
- **Yarn Cache** — `~/Library/Caches/yarn/` (moderate)
- **Homebrew Cache** — `~/Library/Caches/Homebrew/` (moderate)
- **Docker Reclaimable** — containers, images, build cache, volumes (risky)
- **iOS Simulator Caches** — `~/Library/Developer/CoreSimulator/Caches/` (safe)
- **iOS Simulator Logs** — `~/Library/Logs/CoreSimulator/` (safe)
- **Xcode Device Support** — `~/Library/Developer/Xcode/iOS DeviceSupport/` (moderate)
- **Xcode Archives** — `~/Library/Developer/Xcode/Archives/` (risky)
- **pnpm Store** — `~/Library/pnpm/store/` (moderate)
- **CocoaPods Cache** — `~/Library/Caches/CocoaPods/` (moderate)
- **Gradle Cache** — `~/.gradle/caches/` (moderate)
- **pip Cache** — `~/Library/Caches/pip/` (safe)

### Project Caches
- **node_modules** — `node_modules/` directories in JavaScript/TypeScript projects (safe)
- **.build (Swift)** — `.build/` directories in Swift Package Manager projects (safe)
- **target (Rust)** — `target/` directories in Cargo/Rust projects (safe)
- **venv (Python)** — `venv/` and `.venv/` directories in Python projects (moderate)
- **build (Java/Kotlin)** — `build/` directories next to `build.gradle` or `build.gradle.kts` in Gradle projects (safe). A `build/` beside only a `pom.xml` is not flagged: Maven writes its output to `target/`, so `build/` there usually holds hand-written files.

Project caches are detected by walking your home directory and validating each candidate against its manifest file (e.g., `package.json` for node_modules, `Cargo.toml` for target). This prevents false positives on generic directory names. Projects inactive for 6+ months are flagged with a staleness indicator.

### Home Directory Files
- **Large Files (>100 MB)** — files larger than 100 MB found in your home directory (risky)
- **Old Files (>180 days)** — files older than 180 days and larger than 10 MB found in your home directory (risky)

Home directory scanning excludes `~/Library`, `~/Applications`, `~/.Trash`, `~/Downloads`, and dotfile directories (e.g., `~/.config`). Results are marked as "risky" because these are personal files, not regenerable caches. It also never descends into macOS packages and app libraries (`.photoslibrary`, `.musiclibrary`, `.tvlibrary`, `.imovielibrary`, `.photolibrary`, `.aplibrary`, `.lrlibrary`, `.cocatalog`, `.band`, `.fcpbundle`, `.logicx`, `.app`, `.bundle`, `.framework`, `.sparsebundle`, `.pvm`, `.vmwarevm`, `.utm`), version-control metadata (`.git`, `.hg`, `.svn`, `.jj`, `.bzr`, and bare repositories named `*.git`), installed tools (`~/bin`, `~/go/bin`), or the Music and TV media folders (`~/Music/Music`, `~/Music/iTunes`, `~/Movies/TV/Media.localized`): deleting one file inside them corrupts the whole library, repository or install. The size thresholds are compared against allocated disk space, so a sparse file (such as a VM disk image) that occupies little space is not reported as large.

> **Note:** iCloud Drive placeholder files may report their original size even when evicted from local storage.

### Git Repository Cleanup
- **Git Repositories** — `.git/` directories found via home directory walk (moderate)

Git repository cleanup discovers `.git` directories under your home folder, reports their size and estimated reclaimable space via `git count-objects`, and offers `git gc --aggressive` cleanup. For repositories with Git LFS (detected via `.git/lfs`), `git lfs prune` is run automatically when `git-lfs` is installed. Repositories with active operations (presence of `index.lock`) are safely skipped, and so are repositories with nothing to repack (0 B estimated). Cleanup re-checks each repository before running `git gc` and skips it while `index.lock` or `gc.pid` is present.

> **Note:** Cleanup runs `git gc --aggressive` and `git lfs prune`. It does not delete working-tree files, but `git gc` repacks objects and also prunes unreachable objects older than git's expiry (for example dropped stashes), and `git lfs prune` removes old local LFS copies. The cleanup summary reports the measured shrink of `.git`, not the scan's estimate.

### App Leftovers
- **Orphaned Preferences** — `.plist` files in `~/Library/Preferences/` for uninstalled apps (risky)
- **iOS Device Backups** — `~/Library/Application Support/MobileSync/Backup/` (risky)
- **Old Downloads** — files in `~/Downloads/` older than 90 days (moderate)

Orphaned preferences never include macOS system domains (names without a reverse-DNS dot such as `loginwindow`, dot-files such as `.GlobalPreferences`, anything containing `com.apple.`, `systemgroup.*`, and `org.cups.PrintingPrefs`) or any `.plist` modified in the last 90 days. Installed apps are recognised by their own bundle ID and by the IDs of the helper apps, login items and extensions nested inside them, including apps under `/Library/Application Support`. If the bundle ID of any installed app cannot be read, no orphaned preferences are reported for that run. A folder in `~/Downloads` counts as old only if nothing inside it was modified in the last 90 days; folders too deep or too large to check fully are left alone.

### Creative App Caches
- **Adobe Caches** — `~/Library/Caches/Adobe/` (safe)
- **Adobe Media Cache** — `~/Library/Application Support/Adobe/Common/Media Cache Files/` + `Media Cache/` (moderate)
- **Sketch Cache** — `~/Library/Caches/com.bohemiancoding.sketch3/` (safe)
- **Figma Cache** — `~/Library/Application Support/Figma/` (safe)

### Messaging App Caches
- **Slack Cache** — `~/Library/Application Support/Slack/Cache/` + `Service Worker/CacheStorage/` (safe)
- **Discord Cache** — `~/Library/Application Support/discord/Cache/` + `Code Cache/` (safe)
- **Microsoft Teams Cache** — `~/Library/Application Support/Microsoft/Teams/Cache/` + `~/Library/Caches/com.microsoft.teams2/` (safe)
- **Zoom Cache** — `~/Library/Application Support/zoom.us/data/` (safe)

### Photos & Media Caches
- **Photos App Caches** — `~/Library/Containers/com.apple.Photos/` caches (safe)
- **Photos Analysis Caches** — `~/Library/Containers/com.apple.photoanalysisd/` ML model data (safe)
- **iCloud Photos Sync Cache** — `~/Library/Caches/com.apple.cloudd/` (moderate)
- **Messages Shared Photos** — `~/Library/Messages/Attachments/` synced media (risky)

### System Data
- **CoreSpotlight Metadata** — `~/Library/Caches/com.apple.Spotlight/` (safe)
- **Mail Database** — `~/Library/Mail/` envelope index and data (risky)
- **Mail Attachment Cache** — `~/Library/Mail Downloads/` (moderate)
- **Messages Attachments** — `~/Library/Messages/` media and attachments (risky)
- **iOS Software Updates** — `~/Library/iTunes/iPhone Software Updates/` (safe)
- **Time Machine Local Snapshots** — local TM snapshot metadata (risky)
- **Parallels VMs** — `~/Parallels/` virtual machine disk images (risky)
- **UTM VMs** — `~/Library/Containers/com.utmapp.UTM/` virtual machines (risky)
- **VMware Fusion VMs** — `~/Virtual Machines.localized/` disk images (risky)

### Unused Applications
- **Unused Apps** — applications in `/Applications` and `~/Applications` not opened in 180+ days, with total disk footprint including `~/Library/` data (risky). Apps that are running, have a launchd job, wrote `~/Library/` data or were installed within that period, or host extensions (Quick Look, Spotlight, Safari and similar) are not listed

For details, see [Unused Applications Detection](docs/unused-apps.md).

## Safety

mac-cleaner is designed to protect your system:

- **SIP-protected paths are blocked** — `/System`, `/usr`, `/bin`, `/sbin` are never touched (`/usr/local` is allowed)
- **Swap/VM protection** — `/private/var/vm` is always blocked to prevent kernel panics
- **Symlink resolution** — all paths are resolved before deletion to prevent escaping intended directories
- **Three-tier risk levels** — every category is classified as **safe**, **moderate**, or **risky** so you know what you're getting into
- **Re-validation before deletion** — safety checks run again at deletion time, not just during scanning
- **Dry-run mode** — preview everything before committing with `--dry-run`
- **Interactive confirmation** — explicit user approval required before anything is deleted (unless `--force` is used)

For a detailed security analysis, see [Security Architecture](docs/SECURITY.md).

## Installation

### Homebrew

```bash
brew install sp3esu/tap/mac-cleaner
```

### Build from source

**Prerequisites:** Go 1.25+, macOS

```bash
git clone https://github.com/sp3esu/mac-cleaner.git
cd mac-cleaner
go build -o mac-cleaner .
./mac-cleaner --help
```

## Shell Completion

Generate shell completion scripts for tab-completing flags and subcommands.

**Bash:**
```bash
# Load in current session:
source <(mac-cleaner completion bash)

# Install permanently:
mac-cleaner completion bash > /usr/local/etc/bash_completion.d/mac-cleaner
```

**Zsh:**
```bash
mac-cleaner completion zsh > "${fpath[1]}/_mac-cleaner"
# Then restart your shell or run: compinit
```

**Fish:**
```bash
mac-cleaner completion fish > ~/.config/fish/completions/mac-cleaner.fish
```

**PowerShell:**
```powershell
mac-cleaner completion powershell | Out-String | Invoke-Expression
```

## Usage

**Interactive mode** (default — walks you through each category):
```bash
./mac-cleaner
```

**Scan everything, preview only:**
```bash
./mac-cleaner --all --dry-run
```

**Clean system caches without confirmation:**
```bash
./mac-cleaner --system-caches --force
```

**Scan everything, JSON output:**
```bash
./mac-cleaner --all --dry-run --json
```

**Scan all but skip Docker and iOS backups:**
```bash
./mac-cleaner --all --skip-docker --skip-ios-backups
```

**Scan project build caches (node_modules, .build, target, venv, build):**
```bash
./mac-cleaner --project-caches --dry-run
```

**Scan for large and old files in home directory:**
```bash
./mac-cleaner --home-files --dry-run
```

**Scan git repositories for reclaimable cache space:**
```bash
./mac-cleaner --git-repos --dry-run
```

**Scan only node_modules directories:**
```bash
./mac-cleaner scan --node-modules --dry-run
```

**Targeted scan — specific items only (via `scan` subcommand):**
```bash
./mac-cleaner scan --npm --safari --dry-run
```

**Targeted scan — full group plus individual items:**
```bash
./mac-cleaner scan --dev-caches --safari
```

**Targeted scan — group minus specific items:**
```bash
./mac-cleaner scan --dev-caches --skip-docker
```

**Structured help for AI agents:**
```bash
./mac-cleaner --help-json
```

## CLI Flags

### Scan Categories

| Flag | Description |
|------|-------------|
| `--all` | Scan all categories |
| `--system-caches` | Scan user app caches, logs, and QuickLook thumbnails |
| `--browser-data` | Scan Safari, Chrome, and Firefox caches |
| `--dev-caches` | Scan Xcode, npm/yarn, Homebrew, and Docker caches |
| `--project-caches` | Scan project build caches (node_modules, .build, target, venv, build) |
| `--home-files` | Scan for large and old files in home directory |
| `--git-repos` | Scan for git repository caches |
| `--app-leftovers` | Scan orphaned preferences, iOS backups, and old Downloads |
| `--creative-caches` | Scan Adobe, Sketch, and Figma caches |
| `--messaging-caches` | Scan Slack, Discord, Teams, and Zoom caches |
| `--unused-apps` | Scan applications not opened in 180+ days |
| `--photos` | Scan Photos app caches and media analysis data |
| `--system-data` | Scan Spotlight, Mail, Messages, iOS updates, Time Machine, and VMs |

### Output & Behavior

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview what would be removed without deleting |
| `--json` | Output results as JSON |
| `--verbose` | Show detailed file listing |
| `--force` | Bypass confirmation prompt |
| `--help-json` | Output structured help as JSON for AI agents |

### Totals and Cleanup Summary

Every `Total: X reclaimable` line shows what cleanup actually deletes, with each path counted once. When that differs from everything the scan counted, the counted total follows, for example `Total: 0 B reclaimable (76.8 GB counted, see --verbose)`. Bytes that are counted but not deleted include unused apps in `/Applications` (blocked by the safety check) and their `~/Library` data, Docker and Time Machine entries, git repositories (cleanup runs `git gc` instead of deleting files), and paths listed by more than one category. The Dry-Run Summary shows, per category, the bytes cleanup deletes, sorted by that size.

Before deleting, the confirmation prompt lists what will be permanently deleted (with the bytes removed), the repositories `git gc` will repack (with the estimate), and what is listed but not deleted (Docker and Time Machine entries, blocked bundles, and data left in place such as an unused app's `~/Library` data). Its total is what will be deleted.

After cleanup, `Cleanup complete: N items removed, X freed` reports the bytes actually freed: each removed path counted once, plus the measured shrink of each `.git` directory. Items with nothing to delete (Docker and Time Machine entries, paths already removed or missing, busy git repositories) are reported as skipped, separately from failures.

With `--json`, the output keeps `total_size` (everything counted) and adds `unique_size` (counted, each path once) and `removable_size` (what cleanup deletes); each category also gets `removable_size`. Combine `--json` with `--dry-run` for scan-only output. Without `--dry-run`, `--json` continues to cleanup, and the confirmation prompt and cleanup summary go to stderr so stdout stays a single JSON document.

### Verbose Size Breakdown

With `--verbose`, every entry shows its path. When an entry's size is made up of more than that path, or cleanup would not delete it, the entry also lists every counted path with its size (largest first). Paths cleanup does not remove are marked `(counted, not removed by cleanup)`, and a `cleanup removes X of Y counted` line appears when the two differ. Examples: unused apps (bundle plus `~/Library` data), Docker (estimate from `docker system df`), git repos (estimate from `git count-objects`; cleanup runs `git gc`), and Time Machine snapshots (size unavailable).

At the end of a verbose run, a `Counted More Than Once` section lists every path counted by more than one entry: the same file in Large and Old Files, or a path nested inside another category's path (for example the Chrome cache inside `~/Library/Caches/Google`, which User App Caches also counts). It shows which categories count it, the total with every byte counted once, and how much cleanup would remove with each path counted once. The section appears only when such paths exist among the scanned (and not skipped) categories.

```
      Docker (last used Dec 2024)  [risky]    71.4 GB
        /Applications/Docker.app
            68.8 GB  ~/Library/Containers/com.docker.docker  (counted, not removed by cleanup)  - app data in ~/Library
             2.6 GB  /Applications/Docker.app  (counted, not removed by cleanup)  - app bundle; cleanup is blocked by safety check: outside home directory
          cleanup removes 0 B of 71.4 GB counted
```

Sizes are disk space allocated on disk (as `du` reports), with hard-linked files counted once, in SI units (1 GB = 10^9 bytes, as in Finder). `du -h` uses 1024-based units, so its numbers differ slightly. APFS clones are still counted at full size. Docker and git sizes are estimates. In `--json` output the same breakdown is available as an optional `components` array on each entry.

### Category Skip Flags

| Flag | Description |
|------|-------------|
| `--skip-system-caches` | Skip system cache scanning |
| `--skip-browser-data` | Skip browser data scanning |
| `--skip-dev-caches` | Skip developer cache scanning |
| `--skip-project-caches` | Skip project cache scanning |
| `--skip-home-files` | Skip home directory file scanning |
| `--skip-git-repos` | Skip git repository scanning |
| `--skip-app-leftovers` | Skip app leftover scanning |
| `--skip-creative-caches` | Skip creative app cache scanning |
| `--skip-messaging-caches` | Skip messaging app cache scanning |
| `--skip-unused-apps` | Skip unused applications scanning |
| `--skip-photos` | Skip Photos cache scanning |
| `--skip-system-data` | Skip system data scanning |

### Item Skip Flags

| Flag | Description |
|------|-------------|
| `--skip-derived-data` | Skip Xcode DerivedData |
| `--skip-npm` | Skip npm cache |
| `--skip-yarn` | Skip Yarn cache |
| `--skip-homebrew` | Skip Homebrew cache |
| `--skip-docker` | Skip Docker reclaimable space |
| `--skip-safari` | Skip Safari cache |
| `--skip-chrome` | Skip Chrome cache |
| `--skip-firefox` | Skip Firefox cache |
| `--skip-quicklook` | Skip QuickLook thumbnails |
| `--skip-orphaned-prefs` | Skip orphaned preferences |
| `--skip-ios-backups` | Skip iOS device backups |
| `--skip-old-downloads` | Skip old Downloads files |
| `--skip-simulator-caches` | Skip iOS Simulator caches |
| `--skip-simulator-logs` | Skip iOS Simulator logs |
| `--skip-xcode-device-support` | Skip Xcode Device Support files |
| `--skip-xcode-archives` | Skip Xcode Archives |
| `--skip-pnpm` | Skip pnpm store |
| `--skip-cocoapods` | Skip CocoaPods cache |
| `--skip-gradle` | Skip Gradle cache |
| `--skip-pip` | Skip pip cache |
| `--skip-node-modules` | Skip node_modules directories |
| `--skip-swift-build` | Skip .build (Swift) directories |
| `--skip-rust-target` | Skip target (Rust) directories |
| `--skip-python-venv` | Skip venv (Python) directories |
| `--skip-java-build` | Skip build (Java/Kotlin) directories |
| `--skip-large-files` | Skip large files in home directory |
| `--skip-old-files` | Skip old files in home directory |
| `--skip-adobe` | Skip Adobe caches |
| `--skip-adobe-media` | Skip Adobe media caches |
| `--skip-sketch` | Skip Sketch cache |
| `--skip-figma` | Skip Figma cache |
| `--skip-slack` | Skip Slack cache |
| `--skip-discord` | Skip Discord cache |
| `--skip-teams` | Skip Microsoft Teams cache |
| `--skip-zoom` | Skip Zoom cache |
| `--skip-photos-caches` | Skip Photos app caches |
| `--skip-photos-analysis` | Skip Photos analysis caches |
| `--skip-photos-icloud-cache` | Skip iCloud Photos sync cache |
| `--skip-photos-syndication` | Skip Messages shared photos |
| `--skip-spotlight` | Skip CoreSpotlight metadata |
| `--skip-mail` | Skip Mail database |
| `--skip-mail-downloads` | Skip Mail attachment cache |
| `--skip-messages` | Skip Messages attachments |
| `--skip-ios-updates` | Skip iOS software updates |
| `--skip-timemachine` | Skip Time Machine local snapshots |
| `--skip-vm-parallels` | Skip Parallels VMs |
| `--skip-vm-utm` | Skip UTM VMs |
| `--skip-vm-vmware` | Skip VMware Fusion VMs |

### Scan Subcommand

The `scan` subcommand provides targeted item-level scanning. Unlike the root command (which enters interactive mode by default), `scan` requires explicit flags and supports targeting individual items.

```bash
# Scan only npm and yarn caches
mac-cleaner scan --npm --yarn --dry-run

# Scan all developer caches plus Safari
mac-cleaner scan --dev-caches --safari

# Scan everything except Docker
mac-cleaner scan --all --skip-docker

# Output as JSON for automation
mac-cleaner scan --npm --json --dry-run
```

Run `mac-cleaner scan --help` for the full list of targeted flags grouped by category.

## Scheduled Cleanup

`mac-cleaner schedule` installs a per-user launchd agent (`~/Library/LaunchAgents/com.mac-cleaner.plist`) that cleans developer caches automatically — by default Xcode DerivedData, every night at 03:00. It runs as your user, so no `sudo` is needed.

```bash
# Clean Xcode DerivedData daily at 03:00
mac-cleaner schedule install

# Also clean iOS Simulator caches, at 22:30 on Mondays and Fridays
mac-cleaner schedule install --at 22:30 --weekdays mon,fri --simulator-caches

# Preview without installing
mac-cleaner schedule install --dry-run

mac-cleaner schedule status      # schedule, next run, last exit code, log path
mac-cleaner schedule run         # run the job now
mac-cleaner schedule uninstall   # remove the agent
```

| Flag | Description |
|------|-------------|
| `--at HH:MM` | Time of day to run, 24-hour (default `03:00`) |
| `--weekdays` | Comma-separated days, e.g. `mon,wed,fri` (default every day) |
| `--targets` | Cache items to clean, using `scan` flag names (default `derived-data`). Risky and user-data items are refused (see below) |
| `--simulator-caches` | Also clean iOS Simulator caches |
| `--even-if-running` | Clean even while Xcode is running (by default the run is skipped) |

Notes:
- If the Mac is asleep at the scheduled time, the job runs on wake; if it is powered off, that run is skipped.
- Output is appended to `~/Library/Logs/mac-cleaner/scheduled.log`.
- Running `install` again replaces the existing schedule. When installed via Homebrew, the stable `/opt/homebrew/bin/mac-cleaner` path is used so upgrades keep working.
- Because scheduled runs delete without asking, `install` refuses targets that are risky or hold user data, such as `large-files`, `old-files`, `orphaned-prefs`, `old-downloads`, `ios-backups`, `mail`, `messages`, `xcode-archives`, `docker` and the VM targets. `derived-data` is the one risky-rated exception, since Xcode regenerates it. A schedule installed by an older version that still lists such targets skips them at run time and says so in the log; run `install` again to update it.

## License

MIT

## Built With

This project was built using [Claude Code](https://claude.com/product/claude-code) and the [Get Shit Done](https://github.com/gsd-build/get-shit-done) plugin.
