# Releasing a new version (maintainer checklist)

1. Bump the version in `package.json`, `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`.
2. Update `CHANGELOG.md`, and the **Current Version** and **Release History** in `README.md`.
3. Run the tests: `npm test` and `cargo test --manifest-path src-tauri\Cargo.toml`.
4. Build the installer with `build-installer.bat` (or `npm run instalador`). Output: `src-tauri/target/release/bundle/nsis/`.
5. Check the file is named `Typecracker_<version>_x64-setup.exe`. The in-app updater matches `*-setup.exe` x64 assets.
6. Get the checksum in PowerShell: `Get-FileHash .\Typecracker_<version>_x64-setup.exe -Algorithm SHA256`
7. On GitHub go to **Releases -> Draft a new release**. Tag it `v<version>`, paste the notes below with the checksum, and attach the installer. Keep it as a draft until you are ready, then publish.

> The in-app updater reads the repository's public releases feed, so it cannot see drafts or a private repo. Before the first public release, check how `src-tauri/src/updater.rs` extracts the SHA-256 from release notes, and write the checksum line in that format.

## Release notes (ready to paste for 0.2.0)

```markdown
## Typecracker 0.2.0

Windows 10 / 11 (x64). Installs per user, no admin rights needed.

### What's new
- In-app **Settings -> Updates** with release history, update checks from GitHub Releases, a JSON manifest or a local folder, and one-click silent upgrade with automatic relaunch
- Illustrator-style Shift / Alt / Ctrl / Space / Wheel modifiers in Font Studio, with a Modifier HUD
- Guide Sheet export now opens a native Save dialog, then the sheet in your browser
- Fixed Curve Shaper multi-contour paths and Pen subpath auto-save continuity
- Beta features promoted into the main desktop build

### Install
Download `Typecracker_0.2.0_x64-setup.exe` below and run it. If Windows shows "Windows protected your PC", click **More info -> Run anyway**.

### Checksum (SHA-256)
`<PASTE SHA-256 OF Typecracker_0.2.0_x64-setup.exe>`

Full guide: docs/INSTALL.md
```
