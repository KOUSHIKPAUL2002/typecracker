<p align="center">
  <img src="assets/icon.svg" alt="Typecracker icon" width="120">
</p>

<h1 align="center">Typecracker</h1>

<p align="center"><b>A local-first Windows font manager, interactive typography learning studio, and non-destructive vector font editor.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.2.0-blue" alt="Version 0.2.0">
  <img src="https://img.shields.io/badge/status-under%20development-orange" alt="Under development">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-lightgrey" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License MIT">
  <img src="https://img.shields.io/badge/built%20with-Tauri%202%20%2B%20Svelte%205-orange" alt="Tauri 2 and Svelte 5">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/koushik-paul-/">LinkedIn</a> &nbsp;|&nbsp;
  <a href="https://www.instagram.com/koushikpaul_5/">Instagram</a> &nbsp;|&nbsp;
  <a href="https://x.com/STORM12288824">X</a> &nbsp;|&nbsp;
  <a href="https://www.behance.net/koushikpaul5">Behance</a> &nbsp;|&nbsp;
  <a href="https://dribbble.com/STORMKP1234567">Dribbble</a> &nbsp;|&nbsp;
  <a href="https://login2koushik.myportfolio.com/work">Portfolio</a> &nbsp;|&nbsp;
  <a href="https://kpaul8.gumroad.com/">Gumroad</a> &nbsp;|&nbsp;
  <a href="https://beacons.ai/k.paul">All my links</a>
</p>

---

- **Current Version:** `0.2.0`
- **Target Platform:** Windows 10 & Windows 11 (`x64`)
- **Architecture:** Tauri 2 + Rust + Svelte 5 + Vite
- **License:** MIT (built on [tuna-fonts](https://github.com/atunfrito/tuna-fonts) by atunfrito)

> [!NOTE]
> Typecracker keeps system fonts safe, works offline for font management, learning, and UFO font editing, and writes edits into isolated `.ufo` working copies before compiling `.ttf` builds.


> [!IMPORTANT]
> **Typecracker is still under development.** More upgrades are coming soon: a proper font editor, updated lessons, and more games inside the tool so you can practice your typography skills. More new features are on the way. See the [Roadmap](#roadmap).

---

## Highlights

**Fix Font: find and repair alignment and spacing**

Scan a font for misaligned letters and awkward letter pairs, fix them with one click, or adjust spacing letter by letter. Your original font is never changed.

<img src="assets/screenshots/highlight-1-fix-font.png" alt="Fix Font screen: alignment and kerning check, word spacing and kerning editor" width="100%">

**Draw Glyph: edit letter shapes on a vector canvas**

Edit any glyph with pen and shape tools, metric guide lines and a live alignment check. Clean up outlines with Simplify, Merge, Subtract and more, then export a `.ttf` or Save & Install.

<img src="assets/screenshots/highlight-2-draw-glyph.png" alt="Draw Glyph screen: vector glyph canvas with metric guides and inspector tools" width="100%">

**Learn Typography: lessons built into the app**

Hover or click any part of a letter to see its name (stem, bowl, counter and more), then test yourself with the labeling quiz.

<img src="assets/screenshots/highlight-3-lessons.png" alt="Lessons: interactive anatomy of a letter with part labels" width="100%">

_More screens are in [More Screenshots](#more-screenshots) at the bottom._

---

## Built on tuna-fonts, with new tools

Typecracker started from the open-source font manager [tuna-fonts](https://github.com/atunfrito/tuna-fonts) by atunfrito (MIT). It keeps that foundation and adds three things:

- **Learning Center:** a dedicated section where people learn the parts of typography, from the anatomy of a letter to lines, families, spacing, weight and curves.
- **Practice zone:** at the end of the lessons, people practice spacing and kerning and do small fixing exercises with three games (Kern Match, Curve Shaper, Pen Trace).
- **Font Studio:** people edit a font to fit their needs, fixing its alignment and spacing, adjusting kerning, and drawing or editing glyphs, without changing the original font.

---

## Table of Contents

- [Highlights](#highlights)
- [Built on tuna-fonts, with new tools](#built-on-tuna-fonts-with-new-tools)
- [Download & Install](#download--install)
- [Features](#features)
  - [1. Font Library & Manager](#1-font-library--manager)
  - [2. Interactive Learning Center & Game Zone](#2-interactive-learning-center--game-zone)
  - [3. Font Studio (Fix Font, Draw Glyph & Kerning Export)](#3-font-studio-fix-font-draw-glyph--kerning-export)
  - [4. Settings, Shortcuts & Auto-Updater](#4-settings-shortcuts--auto-updater)
- [Keyboard Shortcuts & Canvas Modifiers](#keyboard-shortcuts--canvas-modifiers)
- [Compatibility & Version Matrix](#compatibility--version-matrix)
- [Supported Formats & Update Sources](#supported-formats--update-sources)
- [Release History](#release-history)
- [Roadmap](#roadmap)
- [Building from Source & Running Tests](#building-from-source--running-tests)
- [Project Structure](#project-structure)
- [Third-Party Notices & Credits](#third-party-notices--credits)
- [More Screenshots](#more-screenshots)
- [Contributing & Support](#contributing--support)
- [About](#about)

---

## Download & Install

**[Download the latest Windows installer](https://github.com/KOUSHIKPAUL2002/typecracker/releases/latest)**

1. Open the latest release and download `Typecracker_<version>_x64-setup.exe`.
2. Run it. The installer works per user and needs no admin rights.
3. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**. You can first check the file against the SHA-256 shown in the release notes.
4. Open Typecracker. Later updates arrive from **Settings -> Updates**.

Full guide with troubleshooting: [docs/INSTALL.md](docs/INSTALL.md).

---

## Features

### 1. Font Library & Manager
- **Views & Filtering:** Browse fonts in **List** or **Grid** layouts with **All / Active / Inactive** filters, search (`Ctrl+F`), custom preview text, dynamic specimen sizing (`10–96` slider or `Ctrl + Scroll`), and automatic category grouping (`Sans`, `Serif`, `Script`, `Display`, `Mono`, `Other`).

<!-- IMAGE 01 (hidden slot): add ![Views & Filtering](assets/screenshots/features/01-views-filtering.png) here -->

- **One-Click Activation & Collections:** Toggle individual fonts (`Space`) or multi-select batches (`Ctrl+A`), star **Favorites**, organize custom **Collections** via drag-and-drop, and compare **2–4 font families** side by side.

<!-- IMAGE 02 (hidden slot): add ![One-Click Activation & Collections](assets/screenshots/features/02-activation-collections.png) here -->

- **Drag-and-Drop Installation:** Drop `.ttf`, `.otf`, `.ttc`, or `.otc` files anywhere on the window to install per-user (no admin required) or for all users (via elevated helper).

<!-- IMAGE 03 (hidden slot): add ![Drag-and-Drop Installation](assets/screenshots/features/03-drag-drop-install.png) here -->

- **Watched Folders:** Add folders watched live via OS file notifications; fonts remain available while Typecracker is open (including in system tray mode / `--oculta` on Windows startup).

<!-- IMAGE 04 (hidden slot): add ![Watched Folders](assets/screenshots/features/04-watched-folders.png) here -->

- **Discover Google Fonts:** Browse Google Fonts locally using a 7-day offline cache (`fonts.google.com/metadata/fonts`) and install directly with live download progress.

<!-- IMAGE 05 (hidden slot): add ![Discover Google Fonts](assets/screenshots/features/05-google-fonts.png) here -->

- **System Font Protection:** Protects essential Windows fonts, locks system fonts unless unlocked in Settings, and supports restoring backed-up system font state.

<!-- IMAGE 06 (hidden slot): add ![System Font Protection](assets/screenshots/features/06-system-font-protection.png) here -->

- **Specimen & Glyph Map:** Inspect character sets (click any character to copy), paragraph previews, file paths (**Show in File Explorer**), and jump straight into editing any style in **Font Studio**.


<!-- IMAGE 07 (hidden slot): add ![Specimen & Glyph Map](assets/screenshots/features/07-specimen-glyph-map.png) here -->

### 2. Interactive Learning Center & Game Zone
Includes **7 interactive learning modules** plus a dedicated **Game Zone** with locally saved high scores:

| Module | What It Teaches & Interactive Lab |
| --- | --- |
| **Start here** (`inicio`) | Curriculum walkthrough and typography fundamentals roadmap |
| **Anatomy of a letter** (`anatomia`) | Hover/click vector explorer (`AnatomiaLab`) covering stem, bowl, counter, crossbar, cross stroke, shoulder, apex, vertex, spine, ear, and terminal + interactive labeling quizzes |
| **Lines & proportions** (`lineas`) | Live parametric metric guide sliders (`LineasLab`: ascender, cap height, x-height/midline, baseline, descender) + optical overshoot lab (`H/O`, `z/o`) |
| **Families & styles** (`familias`) | Side-by-side Serif, Sans, Script, Display, and Monospace specimen viewer + drag/click sorting exercise (`FamiliasLab`) |
| **Spacing & kerning** (`espaciado`) | Sidebearings vs tracking vs pair kerning playground (`EspaciadoLab`) + **Kern Match** (`KerningGame`) |
| **Weight, contrast & stroke** (`peso`) | Parametric stroke weight, contrast %, and stress-axis sliders updating `H O n` letterforms + stem:hairline ratio (`PesoLab`) |
| **Pen tool & curves** (`pluma`) | Guided vector trace challenges + free sandbox (`PlumaLab`, `VectorCanvas`) + **Curve Shaper** (`ShapeGame`) |
| **Final review** (`repaso`) | Mixed assessment covering every module |


<!-- IMAGE 08 (hidden slot): add ![Learning Center (7 modules)](assets/screenshots/features/08-learning-center.png) here -->

- **Game Zone Games:**
  - **Kern Match (`KerningGame`):** 10-round optical kerning challenge (`WAVE` through `QUARTZ`) with Space Bands visualizer, mouse/keyboard letter nudging, `Yours / Solution / Compare` toggle, and `0–100` scoring.

<!-- IMAGE 09 (hidden slot): add ![Kern Match](assets/screenshots/features/09-kern-match.png) here -->

  - **Curve Shaper (`ShapeGame`):** 8 compound-filled Bezier letterform sculpting puzzles (`even-odd` counters), Peek target (`Space`), Practice vs Challenge mode, and `0–100` scoring.

<!-- IMAGE 10 (hidden slot): add ![Curve Shaper](assets/screenshots/features/10-curve-shaper.png) here -->

  - **Pen Trace (`PlumaLab`):** 6 par-tracked anchor & Bezier handle tracing exercises with next-node guide rings and free vector sandbox.


<!-- IMAGE 11 (hidden slot): add ![Pen Trace](assets/screenshots/features/11-pen-trace.png) here -->

### 3. Font Studio (Fix Font, Draw Glyph & Kerning Export)
- **Non-Destructive UFO Workflow:** Create blank projects from scratch or open a safe `.ufo` working copy of any installed `.ttf`, `.otf`, or `.ttc` style (stored under `<app_data>/proyectos/*.ufo`). Original Windows/user fonts stay untouched until you export or click **Save & Install**.

<!-- IMAGE 12 (hidden slot): add ![Non-Destructive UFO Workflow](assets/screenshots/features/12-ufo-workflow.png) here -->

- **Language Templates & Printable Guide Sheets (`languageTemplates.js`):**
  - Selectable script packs: **English (Basic Latin)**, **Numbers & Currency**, **Spanish / French / Portuguese**, **German & Central Europe**, **Hindi / Devanagari**, **Cyrillic Starter**, and **Greek Starter** with live `%` completion bars.
  - Faint reference glyph guides in `This font`, `Sans (Archivo)`, `Handwriting (Gochi Hand)`, `Monospace (JetBrains Mono)`, or `Off`.
  - **Guide Sheet Export:** Generates printable A4 template grids containing ruled cap-height, x-height, baseline, and Unicode hex boxes for all characters in selected packs (on Windows desktop, prompts native Save dialog for `.html` and opens it in your browser for Print / Save PDF).

<!-- IMAGE 13 (hidden slot): add ![Language Templates & Printable Guide Sheets](assets/screenshots/features/13-language-templates.png) here -->

- **Guided Font Fixer Overview (`FontFixerOverview`):**
  - Editable **Saved Font Name** & **Style** badge.
  - **1. Font Alignment & Kerning Check:** Scans glyph bounds (`LSB`, `RSB`, baseline, top height, winding), optical kerning pairs, and word space width (`space`) with 1-click alignment, pair kerning, and word-space fixes.
  - **2. Word Spacing & Kerning:** Interactive sample phrase editor with clickable per-letter spacing controls (**Space before**, **Space after**, **Pair gap pills**) and whole-font spacing slider.
  - **3. Common Glyphs & Custom Glyphs:** Present vs missing tiles across Uppercase (`A–Z`), Lowercase (`a–z`), Digits (`0–9`), Punctuation, and active language templates, `+ Add & Draw` custom glyph input, plus batch Font Actions (**Slant / Italicize**, **Change Stroke Weight**, **Round to Grid**, **Auto-Build Missing Accents**).

<!-- IMAGE 14 (hidden slot): add ![Guided Font Fixer Overview](assets/screenshots/features/14-font-fixer.png) here -->

- **Full-Viewport Vector Glyph Studio (`GlyphCanvas`):**
  - Y-up font-coordinate editor centered automatically via `ResizeObserver` with font-unit rulers, horizontal/vertical metric guides, neighbor context ghosts, draggable Advance Width knob, reusable UFO Components (+ `Decompose`), `OVERLAP_SIMPLE` flag, and unlimited backend Undo/Redo.
  - **Right Inspector Vector Tools:** `Add extrema`, `Simplify`, `Round int`, `Reverse contour winding`, Boolean `Merge` (`union`), `Subtract`, `Intersect`, `Skew ±8°`, `Thin -10` / `Bold +10`, Custom H/V Snap Guides, and sidebearing steppers.

<!-- IMAGE 15 (hidden slot): add ![Full-Viewport Vector Glyph Studio](assets/screenshots/features/15-glyph-studio.png) here -->

- **Kerning & TTF Export (`SpacingExportView`, `writer.rs`):**
  - Imports OpenType `GPOS` PairAdjustment (Format 1 & Format 2) and legacy `kern` Format 0 tables; lets you drag/step pair kerning interactively, run pre-export validation, export `.ttf` files (`cubic` Beziers converted cleanly to `quadratic` TrueType splines via `write-fonts` + `kurbo`), verify via `ttf-parser`, or **Save & Install** directly into your Typecracker library.


<!-- IMAGE 16 (hidden slot): add ![Kerning & TTF Export](assets/screenshots/features/16-kerning-export.png) here -->

### 4. Settings, Shortcuts & Auto-Updater
- **Settings (`Ajustes.svelte`):** Light/Dark theme, per-user vs all-users font install default, default startup tab (`Installed` / `Favorites`), close button behavior (`Keep in tray` / `Quit`), **Start with Windows**, System font lock & visibility toggles, System font backup restore, Language (`English` / `Español`), and Default sample text.

<!-- IMAGE 17 (hidden slot): add ![Settings](assets/screenshots/features/17-settings.png) here -->

- **Updates (`Settings -> Updates`):**
  - Displays current installed version (`v0.2.0`), update status, **Check now** button, **Check for updates on startup** toggle, and a chronological **Update History** timeline showing release versions, dates, and feature changelogs.
  - Supports configurable update sources: **GitHub Releases** (`owner/repo` or URL), custom **HTTPS `latest.json` feeds**, **Local release folders**, or direct **`Install .exe...`** NSIS setup file selection (`src-tauri/src/updater.rs`).
  - Validates Windows PE binary signature (`MZ`) and optional SHA-256 checksums, streams download progress (`%`), preserves window reopen state, runs silent NSIS install (`/S`), and relaunches the updated desktop app automatically.

<!-- IMAGE 18 (hidden slot): add ![Updates](assets/screenshots/features/18-updates.png) here -->

- **Shortcuts:** Rebind global library shortcuts directly in **Settings -> Shortcuts**.


<!-- IMAGE 19 (hidden slot): add ![Shortcuts](assets/screenshots/features/19-shortcuts.png) here -->

---

## Keyboard Shortcuts & Canvas Modifiers

### Global & Font Library
| Shortcut | Action |
| --- | --- |
| `Ctrl+F` | Focus library search input *(customizable)* |
| `Ctrl+A` | Select all visible fonts *(customizable)* |
| `Space` | Activate / deactivate selected font(s) *(customizable)* |
| `Ctrl + Wheel` | Adjust specimen preview font size (`10–96`) |
| `Double-click` | Open Font Specimen *(fixed)* |
| `Esc` | Clear selection, blur search, or close modal *(fixed)* |

### Font Studio & Vector Canvas
| Key / Gesture | Tool / Context | Behavior |
| --- | --- | --- |
| `V` | Canvas | Select / Direct Select tool |
| `P` | Canvas | Pen tool |
| `H` / Hold `Space` | Canvas | Pan tool (hold `Shift` while panning to lock X/Y axis) |
| `R` / `O` / `T` | Canvas | Rectangle / Circle / Triangle shape tools *(double-click toolbar icon inserts centered preset)* |
| `Shift` | Pen | Lock straight lines & Bezier handles to `0°`, `45°`, or `90°` cardinals |
| `Shift` | Shapes / Select | Lock 1:1 uniform square/circle/triangle or constrain/multi-select nodes |
| `Alt` | Shapes | Draw shape symmetrically from the drag start point as center |
| `Alt+Shift` | Shapes | Draw 1:1 proportional shape symmetrically from center |
| `Space` *(hold while dragging)* | Shapes | Reposition shape live while drawing |
| `Alt` | Pen / Handles | Break handle symmetry independently into a corner cusp; temporarily bypass grid snap |
| `Ctrl` *(hold)* | Pen / Shapes | Temporarily switch to Direct Select for tweaking nodes/handles |
| Click last anchor | Pen | Flatten outgoing handle cleanly so the next segment enters straight |
| Click start anchor | Pen | Close open contour (`Z`) |
| `Esc` / `Enter` | Pen / Shapes | Finish open contour / cancel active shape drag |
| Double-click anchor | Select | Toggle between `corner` and `smooth` node |
| Click segment | Select | Insert a new node on the segment |
| `Arrow keys` / `Shift+Arrow` | Select | Nudge selected nodes (or all contours) by `1` / `10` font units |
| `Delete` / `Backspace` | Select | Delete selected node(s) |
| `Wheel` / `Shift+Wheel` / `Alt+Wheel` | Font Studio Stage | Zoom around cursor / Slide horizontally (`X`) / Slide vertically (`Y`) |
| `Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z` | Font Studio | Backend Undo / Redo across glyphs, metrics, and kerning |
| `Ctrl+C` / `Ctrl+V` | Glyph Canvas | Copy / Paste outlines between glyphs |

---

## Compatibility & Version Matrix

### Desktop Runtime Requirements
| Component | Requirement / Target |
| --- | --- |
| **Operating System** | Windows 10 / Windows 11 (`x64` / `x86_64`) |
| **WebView Runtime** | Microsoft Edge WebView2 Runtime *(bootstrapped automatically by installer if missing)* |
| **Privileges** | Standard User (`currentUser` NSIS installer; elevation requested only when installing fonts for All Users) |
| **Languages** | English (`en`), Spanish (`es`) |

### Application & Build Toolchain Versions
| Layer | Package / Tool | Version (`0.2.0` Build) | Source Config |
| --- | --- | --- | --- |
| **Application** | `typecracker` | `0.2.0` | `package.json`, `Cargo.toml`, `tauri.conf.json` |
| **Tauri Framework** | `tauri` / `@tauri-apps/cli` / `@tauri-apps/api` | `2.12.5` / `2.12.4` / `2.12.4` | `src-tauri/Cargo.lock`, `package-lock.json` |
| **Tauri Plugins** | `store` / `dialog` / `single-instance` | `2.5.1` / `2.8.4` / `2.5.5` | `src-tauri/Cargo.lock`, `package-lock.json` |
| **Frontend UI** | `svelte` / `@lucide/svelte` | `5.57.3` / `1.72.0` | `package-lock.json` |
| **Build Tooling** | `vite` / `@sveltejs/vite-plugin-svelte` | `8.3.8` / `7.3.1` | `package-lock.json` |
| **Node.js Runtime** | Required `22+` *(verified on `v22.23.2`)* | `v22.23.2` | `.github/workflows/build.yml`, `README.md` |
| **Rust Toolchain** | Stable Edition 2021 *(verified on `rustc 1.100.1`)* | `1.100.1` | `src-tauri/Cargo.toml`, `.github/workflows/build.yml` |
| **Font Backend Crates** | `norad` / `write-fonts` / `kurbo` / `ttf-parser` | `0.19.2` / `0.56.0` / `0.13.1` / `0.25.1` | `src-tauri/Cargo.lock` |
| **Network & System Crates** | `reqwest` (`rustls`) / `winreg` / `notify` / `windows-sys` | `0.13.5` (`0.23.46`) / `0.56.0` / `8.2.2` / `0.61.2` | `src-tauri/Cargo.lock` |

---

## Supported Formats & Update Sources

- **Font Library Input:** `.ttf`, `.otf`, `.ttc`, `.otc`
- **Font Studio Editing & Export:** UFO v3 directory projects (`norad`) compiled to `.ttf` binaries (`write-fonts`) with OpenType `GPOS` kerning; printable guide sheets exported as `.html` (Print / Save as PDF). *Note: CFF `.otf` export is not yet enabled (TrueType `.ttf` output only).*
- **Updater Sources (`Settings -> Updates`):**
  - **GitHub Releases:** `owner/repo` or `https://github.com/owner/repo` (reads `/releases` feed, matches `*-setup.exe` x64 assets, and extracts optional SHA-256 from release notes/metadata).
  - **Custom HTTPS JSON Manifest:** `https://.../latest.json` (`{ version, date, title, notes, url, sha256, history }`).
  - **Local Folder / Manual `.exe`:** Directory path containing `latest.json` or `Typecracker_*_x64-setup.exe`, or direct `.exe` picker.

---

## Release History

| Version | Date | Highlights |
| --- | --- | --- |
| **`0.2.0`** | `2026-12-07` | **Settings -> Updates Category & Desktop Parity:** Added in-app Updates tab with release history, GitHub/manifest/folder update checking, and one-click silent NSIS upgrade + relaunch; added Illustrator-style `Shift`/`Alt`/`Ctrl`/`Space`/Wheel modifiers & Modifier HUD; added native desktop Guide Sheet Save + browser open; fixed Curve Shaper multi-contour paths and Pen subpath auto-save continuity; promoted beta features to main desktop build. |
| **`0.1.3`** | `2026-12-06` | **Language Templates & Repair Studio:** Added 7 language packs + printable A4 guide sheets, same-font fidelity (`GPOS` kerning import + Check Alignment & Kerning audit), accent auto-builder, and FontForge/Glyphr vector tools (`Add extrema`, `Simplify`, `Round int`, Boolean `Merge`/`Subtract`/`Intersect`, `Skew`, `Embolden`, Custom Guides, Raster Mask tracer). |
| **`0.1.2`** | `2026-12-05` | **Font Studio & TrueType Export (M3–M5):** Added non-destructive UFO workspace, Y-up vector `GlyphCanvas`, reusable Components, unlimited backend Undo/Redo, Font Fixer overview, Spacing/Kerning Audit view, and `write-fonts` `.ttf` compiler + library re-install. |
| **`0.1.1`** | `2026-12-05` | **Interactive Learning Center & Game Zone (M1–M2):** Added 7 interactive typography lessons (`Anatomy`, `Lines & Overshoot`, `Families`, `Spacing`, `Weight & Contrast`, `Pen & Curves`, `Final Review`) and **Kern Match**, **Curve Shaper**, and **Pen Trace** games. |
| **`0.1.0`** | `2026-12-04` | **Initial Baseline (M0):** Windows 10/11 font library manager, system font protection, collections, watched folders, Google Fonts browser, specimen/compare views, Light/Dark themes, and EN/ES UI. |

---

## Roadmap

Typecracker is still under development, and more upgrades are coming:

- **A proper font editor:** a fuller, more complete editor for fixing and drawing fonts
- **Updated lessons:** the Learning Center keeps growing with updated lessons
- **More games inside the tool:** so people can try and practice their typography skills
- **More new features:** extra tools are planned as the project grows

Have an idea? [Open an issue](https://github.com/KOUSHIKPAUL2002/typecracker/issues).

---

## Building from Source & Running Tests

### Prerequisites (Windows)
1. **Node.js 22+**
2. **Rust (`rustup` stable)** & **Visual Studio 2022 C++ Build Tools** (`Desktop development with C++`)
3. **WebView2 Runtime** (pre-installed on Windows 11 and modern Windows 10)

### Easiest Build (`build-installer.bat`)
Double-click `build-installer.bat` in the repository root. It checks dependencies (`build-installer.ps1`), runs `npm ci`, compiles the frontend and Rust backend, and produces the NSIS setup installer inside `src-tauri/target/release/bundle/nsis/`.

### Manual CLI Commands
```powershell
# 1. Install frontend dependencies
npm install

# 2. Run JS unit tests (Learning data, Vector engine, Language templates, Updater logic)
npm test

# 3. Run Rust unit & integration tests
cargo test --manifest-path src-tauri\Cargo.toml

# 4. Run frontend dev preview (browser mode at http://localhost:1420)
npm run vite

# 5. Run full Tauri desktop app in dev mode
npm run dev

# 6. Build release executable (no installer bundle)
npm run build

# 7. Build Windows NSIS installer (*-setup.exe)
npm run instalador
```

### Automated GitHub Actions Build
This repository includes `.github/workflows/build.yml` (`build-windows`), which builds `npm run instalador` on `windows-latest` via **Actions -> build-windows -> Run workflow** and uploads `Typecracker-installer` (`*-setup.exe`).

---

## Project Structure

```text
typecracker/
├── src/
│   ├── App.svelte                  # Main shell, library views, drag-drop, startup update check
│   ├── vistas/                     # Ajustes (Settings & Updates), Aprender (Learn), Editor, Especimen, Comparar
│   ├── componentes/
│   │   ├── aprender/               # Interactive labs (AnatomiaLab, LineasLab, FamiliasLab, EspaciadoLab, PesoLab, PlumaLab, KerningGame, ShapeGame, Quiz)
│   │   └── editor/                 # FontFixerOverview, GlyphCanvas, SpacingExportView
│   ├── aprender/                   # Module curriculum & parametric lab datasets
│   ├── lib/                        # Vector engine, UFO editor bridge, languageTemplates, glyphChart, updater store & pure logic
│   └── i18n/                       # Identical parity EN/ES dictionaries
├── src-tauri/
│   ├── src/
│   │   ├── lib.rs                  # Tauri setup, font listing, install/toggle, elevated worker, command registry
│   │   ├── updater.rs              # GitHub / manifest / local-dir update checker, SHA-256 verifier, silent NSIS launcher
│   │   ├── editor/                 # Non-destructive UFO engine (ufo.rs), command API (mod.rs), write-fonts TTF builder (writer.rs)
│   │   ├── fuentes/                # Font discovery, metadata parser, categorization, cache & folder watcher
│   │   ├── google.rs               # Offline-cached Google Fonts catalog client
│   │   ├── bandeja.rs              # System tray integration
│   │   └── inicio.rs               # Windows startup registry & reopen flag
│   └── tests/                      # Font activation integration tests
├── tests/                          # Node test suites (learn.test.mjs, editor.test.mjs)
├── docs/                           # Architecture plan (plan.md)
├── CHANGELOG.md
└── README.md
```

---

## Third-Party Notices & Credits

- **License:** MIT (`LICENSE`) — derived from [tuna-fonts](https://github.com/atunfrito/tuna-fonts) (MIT).
- **Bundled Interface Fonts (SIL OFL 1.1):** `Archivo`, `JetBrains Mono`, `Gochi Hand` (`licenses/OFL-1.1.txt`).
- **Icons:** [Lucide Icons](https://lucide.dev/license) (ISC).
- **Typography Terminology Credit:** Adapted in the Anatomy learning module from Fontsmith's *Typography Terms* guide under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `THIRD-PARTY-NOTICES.md`.

---

## More Screenshots

**Library:** your installed fonts in Grid view, with categories, collections and watched folders in the sidebar.

<img src="assets/screenshots/library-installed.png" alt="Library: installed fonts in grid view" width="100%">

**Specimen:** a font at every size, with edit font, add to favorites and deactivate.

<img src="assets/screenshots/specimen.png" alt="Specimen page for a font" width="100%">

**Discover:** browse and install Google Fonts.

<img src="assets/screenshots/discover-google-fonts.png" alt="Discover tab: Google Fonts catalog" width="100%">

**Lessons:** the Anatomy of a Letter lesson, with the labeling quiz below the interactive letter.

<img src="assets/screenshots/lessons-anatomy-page.png" alt="Lessons page: anatomy of a letter with quiz" width="60%">

---

## Contributing & Support

- Found a bug or have an idea? Open an [issue](https://github.com/KOUSHIKPAUL2002/typecracker/issues) (templates included).
- Want to send code? Read [CONTRIBUTING.md](CONTRIBUTING.md) first. UI text must be added to both the English and Spanish dictionaries.
- Maintainers: release steps are in [docs/RELEASING.md](docs/RELEASING.md).

## About

Built by **KM Studio**, a freelance brand design and motion studio, on top of [tuna-fonts](https://github.com/atunfrito/tuna-fonts) (MIT).

**Find me:** [LinkedIn](https://www.linkedin.com/in/koushik-paul-/) · [Instagram](https://www.instagram.com/koushikpaul_5/) · [X](https://x.com/STORM12288824) · [Behance](https://www.behance.net/koushikpaul5) · [Dribbble](https://dribbble.com/STORMKP1234567) · [Portfolio](https://login2koushik.myportfolio.com/work) · [Gumroad](https://kpaul8.gumroad.com/) · [All my links](https://beacons.ai/k.paul)
