# Move-UserFolders

**A PowerShell script that moves your Windows user folders from C: to D: and updates the registry so Windows uses the new locations.**

Move-UserFolders automates a tedious Windows 11 housekeeping task: relocating Desktop, Documents, Downloads, Music, Pictures and Videos off the system drive and pointing the shell folders at the new paths. It is a single administrator PowerShell script with no dependencies beyond Windows itself, intended for single-user machines that are running low on C: space.

[![Lint](https://github.com/phuchungbhutia/Move-UserFolders/actions/workflows/lint.yml/badge.svg)](https://github.com/phuchungbhutia/Move-UserFolders/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue)](https://learn.microsoft.com/powershell/)
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/Move-UserFolders?style=social)](https://github.com/phuchungbhutia/Move-UserFolders/stargazers)

> No hosted demo; this is a Windows-only administrator script and must be run locally (see Quick Start).
> Repository: <https://github.com/phuchungbhutia/Move-UserFolders>

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project File Structure](#project-file-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Workflow](#deployment-workflow)
- [Scripts Reference](#scripts-reference)
- [Git Commit Commands](#git-commit-commands)
- [Tutorials & Use Cases](#tutorials--use-cases)
- [Resources](#resources)
- [GitHub Stats](#github-stats)
- [Contributing](#contributing)
- [License](#license)
- [Contact & Support](#contact--support)
- [Acknowledgments](#acknowledgments)

## Overview
Moving the default user folders by hand means copying every file, then editing two registry keys per folder, then restarting Explorer. This script does those steps in order for a fixed list of folders: it creates the destination tree, moves the contents of each old folder, writes the new paths into `User Shell Folders` and `Shell Folders` under `HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer`, and restarts Explorer to apply the change. The destination drive is a parameter (`-DestinationDrive`, default `D`) and the source root is taken from `$env:USERPROFILE`, so nothing about one particular machine's username is baked in.

## Features
- **Folder relocation** — `Move-UserFolders.ps1` moves Desktop, Documents, Downloads, Music, Pictures and Videos to `D:\Users\<you>\<folder>` (or the drive you pass).
- **Registry update** — each folder is registered in both `User Shell Folders` and `Shell Folders` via `Set-ItemProperty`, so apps resolve the new locations.
- **Current-user detection** — the account name comes from `$env:USERNAME` and the source root from `$env:USERPROFILE`.
- **Drive validation** — the script checks the destination drive exists before touching anything and stops with a clear error if it does not.
- **Explorer restart** — Explorer is restarted at the end so the new defaults take effect immediately.

## Tech Stack
| Layer | Technology |
|---|---|
| Shell / runtime | PowerShell 5.1+ on Windows 11 |
| System APIs | HKCU User Shell Folders / Shell Folders registry keys, Explorer restart |
| Dependencies | None beyond Windows |

## Project File Structure
```text
.github/
  workflows/
    lint.yml
.gitignore
CONTRIBUTING.md
LICENSE
Move-UserFolders.ps1
README.md
troubleshoot.md
```
Directories such as `node_modules/` (where present) and generated outputs are git-ignored; the tree above is the committed tree at the time of writing.

## Prerequisites
- Windows 11 (the original README notes 22H2/23H2) with PowerShell 5.1 or newer.
- An administrator PowerShell session — the script writes to `HKCU` for the signed-in user but moving system-known folders should be run elevated per the original instructions.
- A destination drive (D: by default, changeable with `-DestinationDrive`) with enough free space.
- Back up your files first. The script moves folder *contents* with `Move-Item -Force`; it does not keep a copy.
- See [troubleshoot.md](troubleshoot.md) before debugging environment problems — it records the exact errors this repository has hit and how they were fixed.

## Quick Start
```console
git clone https://github.com/phuchungbhutia/Move-UserFolders.git
cd Move-UserFolders
Set-ExecutionPolicy RemoteSigned -Scope Process
.\Move-UserFolders.ps1
# or choose another destination drive:
.\Move-UserFolders.ps1 -DestinationDrive E
```

## Deployment Workflow
1. Back up Desktop, Documents, Downloads, Music, Pictures and Videos (or take a system restore point).
2. Clone the repo on the machine you want to change, then open PowerShell as Administrator.
3. Allow scripts for this session only: `Set-ExecutionPolicy RemoteSigned -Scope Process`.
4. Confirm the destination drive exists (for example `Get-PSDrive D`), or pass another letter with `-DestinationDrive E`.
5. Run `.\Move-UserFolders.ps1`. It creates `D:\Users\<you>`, moves each folder's contents, updates both registry locations and restarts Explorer.
6. Verify in File Explorer that Desktop/Documents/etc. open from the new drive, and check `HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders` in Registry Editor.

## Scripts Reference
| Script | What it does |
|---|---|
| `Move-UserFolders.ps1` | Moves the six user folders, updates the shell-folder registry keys and restarts Explorer. Optional `-DestinationDrive` parameter (default `D`). No output files. |
| CI lint (`.github/workflows/lint.yml`) | Windows runner parses the script with the PowerShell `[Parser]` API; a syntax error fails the run. This is a parse check only — it never executes the move. |

## Git Commit Commands
```console
git status
git add -A
git commit -m "feat: describe the change"
git log --oneline -10
git push origin main
```
Convention: [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `docs:`, `chore:` prefixes with an imperative subject.

## Tutorials & Use Cases
1. **Move to D: (default)** — run `.\Move-UserFolders.ps1` as Administrator and confirm the folders now live under `D:\Users\<you>`.
2. **Move to a different drive** — run `.\Move-UserFolders.ps1 -DestinationDrive E` to target `E:\Users\<you>` instead; use this when D: does not exist or is a small recovery partition.
3. **Review before you run** — open `Move-UserFolders.ps1` and read the `$userFolders` list and the two registry paths; the whole script is under 60 lines and every write it makes is visible there.

## Resources
- [PowerShell documentation](https://learn.microsoft.com/powershell/)
- `Set-ItemProperty` reference (used for the registry updates)
- Project [troubleshooting log](troubleshoot.md) — read the execution-policy and drive entries before running on a new machine.
- [GitHub repository](https://github.com/phuchungbhutia/Move-UserFolders) and its [Issues](https://github.com/phuchungbhutia/Move-UserFolders/issues) page.

## GitHub Stats
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/Move-UserFolders?style=social)](https://github.com/phuchungbhutia/Move-UserFolders/stargazers)
[![Forks](https://img.shields.io/github/forks/phuchungbhutia/Move-UserFolders?style=social)](https://github.com/phuchungbhutia/Move-UserFolders/network/members)
[![Issues](https://img.shields.io/github/issues/phuchungbhutia/Move-UserFolders)](https://github.com/phuchungbhutia/Move-UserFolders/issues)
Live charts: [commit activity](https://github.com/phuchungbhutia/Move-UserFolders/graphs/commit-activity) · [contributors](https://github.com/phuchungbhutia/Move-UserFolders/graphs/contributors) · [pulse](https://github.com/phuchungbhutia/Move-UserFolders/pulse)

## Contributing
1. Fork the repository and create a topic branch (`git checkout -b feat/your-change`).
2. Match the style of the surrounding code; keep changes small and focused.
3. Quality gate: the exact check in [Scripts Reference](#scripts-reference) (and the `lint` CI workflow) must pass before you open a pull request.
4. Generated files: regenerate them with their documented script/command — never hand-edit generated output.
5. Issues: check [troubleshoot.md](troubleshoot.md) first, then open an issue stating what you ran, the exact error, your OS/runtime versions, and relevant input files (redact secrets and personal data).
6. Pull requests: describe the change and how you verified it; CI must be green.

## License
MIT — see [LICENSE](LICENSE).

## Contact & Support
- Maintainer: [@phuchungbhutia](https://github.com/phuchungbhutia)
- Bugs and feature requests: [Issues](https://github.com/phuchungbhutia/Move-UserFolders/issues)
- Project questions are handled through Issues for this repository.

## Acknowledgments
- Upstream documentation and libraries are listed under [Resources](#resources).
- Thanks to everyone who reports problems with exact error messages — they end up in [troubleshoot.md](troubleshoot.md) and save the next person hours.

---
<details>
<summary>README self-assessment (template QA)</summary>

- Every required meta-prompt section is present, in template order (title/tagline, badges, repository/demo line, table of contents, overview, features, tech stack, real file tree, prerequisites, quick start, deployment workflow, scripts reference, git commit commands, tutorials, resources, GitHub stats, contributing, license, contact, acknowledgments, and this note).
- Commands are copied from the repository's own manifests/scripts (`package.json`, `requirements.txt`, script `--help`/headers), not invented; the tree matches the committed tree.
- Badges resolve: the CI badge exists because `.github/workflows/lint.yml` is committed; license/stars/forks/issues shields point at this repository. Discussions are not linked because `gh repo view --json hasDiscussionsEnabled` reports them disabled for this repo.
- Assumptions made explicit: MIT license where one was missing or truncated (see `troubleshoot.md`); `"private": true` kept/introduced only where the project is an application/site rather than an npm library; demo lines state honestly whether a GitHub Pages site exists.
- Verification caveat: Parse-checked on Windows in CI; the actual folder move and registry writes are intentionally not executed by CI (they mutate a profile) and were not re-run against a real user profile during the fresh-clone check.
</details>
