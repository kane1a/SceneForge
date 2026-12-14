<p align="center">
  <img src="docs/media/cover.png" alt="SceneForge" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/kane1a/SceneForge/releases/latest"><img src="https://img.shields.io/github/v/release/kane1a/SceneForge?style=for-the-badge" alt="Latest release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License: MIT" /></a>
</p>

# SceneForge

[繁體中文](README.md) | English

**A screenwriting app built for Chinese-language writers.** Type with a Zhuyin (注音) IME without formatting jumping around, switch between Taiwanese and Hollywood screenplay layouts at any time, and keep everything a script needs — logline, scene outline, foreshadowing, who-knows-what tracking, character relationships, and timelines — in one place. Free and open source.

## Why SceneForge

Screenwriting software that uses the international (Hollywood) format is designed for English. With a Chinese IME, pressing Enter to confirm a character can trigger unwanted paragraph breaks, and Chinese typesetting often comes out wrong. The traditional Taiwanese layout — a triangle before action lines, character and dialogue squeezed onto one line — is hard to read.

SceneForge fixes this: write Chinese scripts in the clean international format, with Zhuyin-friendly input, correct Chinese typesetting, and PDFs that match the standard Hollywood page. Free and open source.

## Features

### ⌨️ Zhuyin-friendly editor

Composing characters never triggers accidental format changes. Scene headings, action, character, and dialogue format themselves as you type, with autocomplete for scene headings and character names.

<p align="center"><img src="docs/media/sceneforge-demo.gif" width="760" alt="Typing with Zhuyin, formatting forms automatically" /></p>

### 📄 International format, beautiful in Chinese

Write in the Hollywood standard (US Letter, centered character names, indented dialogue) with correct letter spacing and pagination for Chinese text. Switch anytime to the compact Taiwanese layout (A4, scene numbers first, `Character: dialogue`) — content stays the same, page count and runtime recalculate automatically.

### 📥 Import and keep writing

Import Word, PDF, Final Draft (FDX), Fountain, Markdown, and plain text as scripts. Misrecognized elements can be corrected with one click, and corrections are remembered so the next import is more accurate.

### 🧭 See the whole story first

Logline, synopsis, and story core in three columns to lock in direction; scene outline cards you can drag to reorder and color-code.

### 🧵 Foreshadowing and continuity tracking

Record where each setup is planted and where it pays off — unpaid setups are visible at a glance. Continuity details that must stay consistent keep their sources traceable.

### 🕵️ Who-knows-what table

For every secret, track in which scene the audience and each character learn it, automatically flagging suspense (audience knows first) and mystery (character knows first).

### 🕸️ Character relationship graph and mind map

Relationships change as the story progresses and can take effect from a chosen scene. Generate a mind map from the script in one click, then rearrange ideas freely.

### ⏳ Dual-axis timeline

The order the audience sees events versus the order they actually happen, side by side — flashbacks and intercutting at a glance.

### 📤 Professional export

PDF (embedded fonts, professional pagination), Word, Final Draft, Fountain, and plain text, with optional cover page, scene numbers, and anonymous submission mode.

## Download

Get the latest build from [Releases](https://github.com/kane1a/SceneForge/releases/latest):

| File | Description |
|---|---|
| `SceneForge-Setup-<version>.exe` | Windows installer (per-user, no admin rights needed) |
| `SceneForge.exe` | Windows portable build; data lives in `Data` and `Scripts` folders next to the exe |
| `SceneForge-<version>-mac-arm64.dmg` | macOS (Apple Silicon, M1 and later) |

- Builds are currently unsigned. On first launch Windows may show a SmartScreen prompt — choose "More info › Run anyway".
- The Mac build is likewise unsigned: drag SceneForge into Applications, and if blocked on first launch, allow it under System Settings › Privacy & Security. If macOS reports the app as damaged, run `xattr -cr /Applications/SceneForge.app` in Terminal and open it again.
- See [`docs/安裝與資料位置.md`](docs/安裝與資料位置.md) for data locations and uninstall instructions.

## Project structure

| Path | Description |
|---|---|
| [`src/`](src) | Frontend: React + TypeScript + Vite — editor, story tools, graphs |
| [`server/`](server) | Local service: Node built-in SQLite, PDF layout, import/export |
| [`electron/`](electron) | Desktop shell: windows, file access permissions, security settings |
| [`docs/`](docs) | Installation and data-location documentation |

To contribute, please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Support development

If SceneForge helps your writing, you can buy the developer a coffee:

<a href="https://buymeacoffee.com/kane1a"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="50" /></a>

## License

[MIT](LICENSE) © [kane1a](https://github.com/kane1a)

Bundled fonts (Courier Prime, Noto Sans Mono CJK TC, etc.) are under the SIL Open Font License 1.1; see [`public/fonts/OFL.txt`](public/fonts/OFL.txt). Licenses for other open-source packages are listed in the app under About › Third-party licenses.
