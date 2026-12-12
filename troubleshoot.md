# Troubleshooting — Move-UserFolders

Every problem hit while building/running Move-UserFolders, with cause and the fix that shipped (or, where marked OPEN, the known blocker that remains). Read this before debugging — most traps are environment-specific and repeat.

## 1. 1. Setup & environment
### 1.1 `.gitignore.txt` is silently ignored by Git
- **Problem:** The committed ignore rules (for `*.pshistory`, temp files, `.vscode/`, `Thumbs.db`, transcripts) had no effect: filenames other than `.gitignore` are treated as ordinary files, so the rules never applied.
- **Cause:** The file was named `.gitignore.txt` instead of `.gitignore`.
- **Fix:** Renamed to `.gitignore` (`git mv .gitignore.txt .gitignore`); no rules were changed, they simply take effect now.

## 2. 4. Runtime
### 4.1 Hardcoded `C:\Users\$userName` source and `D:` destination
- **Problem:** The script assumed the profile lives on C: and the target drive is always D:, so it would misbehave on machines with a relocated profile or no D: drive.
- **Cause:** Literal drive letters and a hand-built profile path instead of environment values.
- **Fix:** Source root now comes from `$env:USERPROFILE`; destination is a `-DestinationDrive` parameter (default `D`) validated with `Test-Path` before anything is moved.

### 4.2 Script blocked by execution policy (`SecurityError: running scripts is disabled`)
- **Problem:** Fresh Windows installs ship with a restrictive execution policy, so `.\Move-UserFolders.ps1` refuses to start.
- **Cause:** Default `Restricted`/`AllSigned` policy on the machine.
- **Fix:** Run `Set-ExecutionPolicy RemoteSigned -Scope Process` first (this session only), as documented in Quick Start — do not weaken the machine-wide policy.

## 3. 7. Publishing & repo
### 7.1 Blank copyright holder and a badge linking to a missing LICENSE
- **Problem:** `LICENSE.txt` read `Copyright (c) 2025 ` with no holder, and the README badge linked to `LICENSE`, which did not exist (GitHub detected the `.txt` file, the link 404'd).
- **Cause:** Placeholder text was never filled in, and `.txt` suffixes were used for both license and ignore files.
- **Fix:** Replaced with a complete standard MIT `LICENSE` (`Copyright (c) 2026 phuchungbhutia`) and removed the dead workflow-status badge; the new CI badge points at the real `lint.yml`.

### 7.1 Wrong active `gh` account on a multi-account machine
- **Problem:** `gh auth status` showed the owner account `phuchungbhutia` with `Active account: false` (another account was active), so pushes could have gone to the wrong identity or failed with 403.
- **Cause:** This machine has more than one logged-in GitHub account; `gh` only uses the active one.
- **Fix:** `gh auth switch --user phuchungbhutia`, then confirm with `gh auth status` (owner = Active: true) and `gh api user --jq .login` before any push.

---
*Last updated 2026-12-12 alongside the repository audit/fix pass (manifests, license, CI lint, templated README, fresh-clone verification). Add an entry whenever a problem costs more than 15 minutes to diagnose.*
