# Desktop Apps by Framework: Electron, NativePHP Desktop, Tauri 2

A reference list of real-world desktop apps built on each framework.

> Apps change their tech stack over time (e.g. Microsoft Teams moved from Electron to WebView2).
> Check an app's current repository or release notes before quoting it as an example.
> Last reviewed: 2026-12-10.

## Quick comparison

| | Electron | NativePHP Desktop | Tauri 2 |
|---|---|---|---|
| License | MIT | MIT | MIT / Apache-2.0 |
| Backend language | Node.js (JavaScript/TypeScript) | PHP (Laravel) | Rust |
| Rendering engine | Bundled Chromium | Bundled Chromium (runs on Electron) | OS webview (WebView2, WebKit, WebKitGTK) |
| Typical app size | ~100–200 MB | ~120–160 MB (Electron + bundled PHP) | Often < 10 MB |
| Mobile support | No | Separate product (NativePHP Mobile) | Yes (iOS / Android) |
| Source protection | JS is packed in `app.asar`, easy to extract | Readable unless using the paid Bifrost secure bundle | Rust is compiled to a native binary |

## Electron

Electron bundles Chromium and Node.js into every app. It is the most widely used of the three.

| App | Category |
|---|---|
| Visual Studio Code | Code editor |
| Cursor | AI code editor (VS Code fork) |
| Windsurf | AI code editor (VS Code fork) |
| Slack | Team chat |
| Discord | Voice and chat |
| Figma (desktop) | Design |
| Notion | Notes and docs |
| Obsidian | Notes / knowledge base |
| Claude (desktop) | AI assistant |
| Signal Desktop | Encrypted messaging |
| Element | Matrix chat client |
| Mattermost Desktop | Team chat |
| 1Password 8 | Password manager |
| Bitwarden Desktop | Password manager |
| Postman | API client |
| Insomnia | API client |
| GitHub Desktop | Git client |
| Docker Desktop | Container management (dashboard UI) |
| MongoDB Compass | Database GUI |
| Beekeeper Studio | SQL database GUI |
| balenaEtcher | USB/SD image flasher |
| Joplin | Notes |
| Logseq | Notes / outliner |
| Typora | Markdown editor |
| Loom (desktop) | Screen recording |
| Trello (desktop) | Project boards |

Formerly Electron: **Microsoft Teams** (the new Teams uses WebView2), **Atom** (discontinued 2022), and **Skype** (retired 2025).

## NativePHP Desktop

NativePHP Desktop runs Laravel apps inside **Electron**, with a PHP binary bundled into the app. Its ecosystem is much younger and smaller, so most apps here are indie or community projects.

| App | Category |
|---|---|
| Orbit | Video editor and screen recorder |
| TubeArchiver | Video archiving |
| Bucket Buddy | Storage bucket utility |
| LaraPass | Password manager |
| Phost | Developer tool |
| Psy REPL | PHP REPL / developer tool |
| LeevSync | rsync GUI |
| WatchDog | Website uptime monitor (open source, uses Spatie Laravel Uptime Monitor) |
| Kitchen Sink | Official NativePHP demo of framework features |

For the current list, see the official showcase and the community "Awesome NativePHP" list under Sources.

## Tauri 2

Tauri uses the operating system's own webview and a Rust backend, which makes apps much smaller. Tauri 2 also targets iOS and Android. Some apps below started on Tauri 1, so check each repository for the version it uses now.

| App | Category |
|---|---|
| GitButler | Git client (virtual branches) |
| Spacedrive | Cross-platform file manager |
| Cap | Screen recorder (open-source Loom alternative) |
| Yaak | API client |
| Hoppscotch Desktop | API client |
| Jan | Local / offline AI chat |
| Clash Verge Rev | Proxy client |
| Pot | Translation and OCR tool |
| Handy | Speech-to-text |
| Flow | Teleprompter |
| Pointless | Canvas / drawing |
| CodexMonitor | Desktop UI for Codex agents |
| Voktty | Terminal (Tauri 2, React 19, xterm.js WebGL) |

## What this means for this project (POS desktop)

- **NativePHP Desktop** lets us reuse the existing Laravel + Inertia + React code as is. The cost is large installers and source that stays readable unless we pay for Bifrost.
- **Tauri 2** gives small, fast installers and native-binary protection. But Tauri can't run Laravel by itself: we would have to rewrite the backend in Rust, or bundle and manage a PHP process ourselves.
- **Electron (plain)** offers nothing over NativePHP for this project. NativePHP already is Electron, plus the Laravel integration.

## Sources

- [NativePHP desktop showcase](https://nativephp.com/showcase/desktop)
- [NativePHP showcase (all)](https://nativephp.com/showcase)
- [Awesome NativePHP](https://docsearch.algolia.com/mcp/docs/repo/nativephp/awesome-nativephp)
- [NativePHP Kitchen Sink showcase](https://kitchensink.nativephp.com/showcase/desktop)
- [nativephp/desktop on Packagist](https://packagist.org/packages/NativePHP/desktop)
- [awesome-tauri](https://github.com/tauri-apps/awesome-tauri)
- [GitHub topic: tauri2](https://github.com/topics/tauri2)
- [OpenAlternative: Tauri collection](https://openalternative.co/collections/tauri)
- [AlternativeTo: apps tagged Tauri](https://alternativeto.net/browse/all/?tag=tauri)
