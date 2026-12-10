# RMS Desktop: Architecture Decisions and Discussion Log

> Record of the planning discussion for the offline desktop POS (POS, kitchen, cart, reporting) built from the existing Laravel + Inertia + React cloud app.
> Date: 10 December 2026

---

## Summary of decisions

| Topic | Decision |
|---|---|
| Desktop shell | **NativePHP Desktop** (Electron + bundled PHP) |
| Backend on desktop | Same Laravel code, only POS, kitchen, cart and reporting modules |
| Frontend | Existing React + Inertia pages, reused as is |
| Local database | SQLite |
| Cloud | Existing Laravel app, plus a JSON sync API (Sanctum token per device) |
| Code sharing | Shared logic moved into private Composer packages (and npm packages for UI), not copy-paste |
| Business logic | In Action/Service classes, controllers stay thin |
| Fallback | Tauri 2 + PHP sidecar only if hardware testing shows Electron is too heavy |
| Unusual hardware | Optional small Rust helper bundled with the app, if ever needed |

---

## 1. How OpenIDEA (github.com/l0ng-ai/openidea) is built

**Q:** How did they build OpenIDEA, and what stack do I need for a cross-platform (macOS, Linux, Windows) offline POS with barcode scanning and cloud sync?

**A:** OpenIDEA is a **Tauri 2** app: Rust core, web UI rendered in the OS webview.

| Layer | What they use |
|---|---|
| Shell | Tauri v2 (dialog, opener plugins) |
| UI | React 19, Zustand, Immer, TanStack Virtual, Vite |
| Core | Cargo workspace of ~30 small crates, one per feature |
| UI ↔ Rust bridge | Specta (generates TypeScript types from Rust) |
| Async / data | Tokio, sqlx (SQLite, Postgres, MySQL) |
| Tests | Vitest, Playwright |
| Packaging | GitHub Actions building per OS |

Their benchmark reports ~169 MB memory vs ~2 GB for IntelliJ IDEA.

### Offline sync design (applies to any stack)

1. **Write locally, always.** Every sale commits to SQLite; receipt prints immediately. Network is never in the checkout path.
2. **Outbox table.** Each change also writes a `sync_queue` row in the same transaction; a background worker pushes pending rows when online.
3. **IDs generated on the device.** UUIDv7 / ULID, never auto-increment.
4. **Idempotent uploads.** Server ignores records it already received, so retries are safe.
5. **Sales are append-only.** A refund is a new record, not an edit.
6. **Stock as movements, not a number.** Store `-2`, `+10` events and sum them, so offline tills merge correctly.
7. **Pull with a cursor.** Products and prices come down as "changed since X"; last-write-wins from the server is fine for these.

### Hardware basics

- **Barcode scanners** act as keyboards (digits + Enter). No driver needed; detect fast input ending in Enter.
- **Receipt printers** use ESC/POS raw commands over USB/serial/network.
- **Cash drawer** opens via a printer command.
- **Card payments:** never store card numbers; save only the terminal's reference.

---

## 2. Reusing the Laravel cloud app; Laravel Rust

**Q:** Our cloud app is Laravel + Inertia + React with many features. We want a desktop app with only POS, kitchen and reporting, and we can't ship the full cloud source. Plan was to copy React and Laravel files into the desktop app. Laravel also released Laravel Rust.

**A:**
- Reuse the React; copying PHP exposes it on customer machines (PHP is readable).
- **Laravel Rust cannot run PHP files.** It's a separate Rust framework (first release late Nov 2026, beta, already v0.3.0). Using it means porting code, not pasting.
- Keep money logic (pricing, tax, discounts, totals) in its own module, independent of any framework.
- One machine must act as a **local hub** so kitchen screens receive orders without internet.

**Risks:** logic drift between two codebases (keep shared JSON test cases), nothing on a customer machine is fully secret, and the local DB should be encrypted (SQLCipher) and tied to a licence checked at sync.

---

## 3. Running Laravel PHP locally on the desktop

**Q:** Porting to Rust is too hard to keep in sync. Plan: install a Laravel PHP project on the customer's machine with only POS, kitchen, cart and reporting. Products are fetched from the cloud API and stored in SQLite. When cloud code changes, we release a new desktop version.

**A:** Sound plan. One language and one codebase beats a hand-maintained Rust port. The cost is that these modules' PHP is readable on customer machines.

- **Packaging:** NativePHP Desktop wraps Laravel with a bundled PHP runtime and builds installers for macOS, Windows and Linux.
- **Share code as private Composer packages** (e.g. `yourco/pos-core`) required by both cloud and desktop at tagged versions. Same for React components via a private npm package or monorepo. Do not copy files.

**Problems to plan for:**
1. **Database differences** between cloud DB and SQLite. Run tests against both in CI.
2. **Old versions in the field.** Version the sync API; keep the cloud accepting older desktop versions for a set period.
3. **Updates must not lose sales.** Back up the SQLite file before every migration.
4. **Price sync** should be automatic when online; show "last synced" on screen.
5. **No secrets in shipped code.** Each device gets its own revocable token at login.
6. **Kitchen screen offline** over the shop network via a hub machine. Check how NativePHP exposes the app to other devices.
7. **Queues and scheduler** must survive sleep, restart and crash.

**Limiting exposure:** ship only what the desktop needs, keep server-side what can stay there, consider a PHP encoder (verify compatibility), and tie each install to a licence.

---

## 4. NativePHP vs Tauri 2

**Q:** Is NativePHP perfect? Should I use Tauri 2? What about installing two apps: Tauri 2 as desktop and Laravel as an API?

**How NativePHP works:** installer contains Electron + bundled PHP + Laravel files. Electron starts PHP as a hidden process on a local port and opens it in a Chromium window. It also runs queue workers, scheduler and auto-update.

**How Tauri 2 works:** small Rust program using the OS webview. It knows nothing about PHP; you must bundle PHP as a sidecar and build the start/stop/restart, queue and scheduler handling yourself.

| | NativePHP Desktop | Tauri 2 + PHP sidecar |
|---|---|---|
| Setup work | Low, ready-made | Higher, you build PHP plumbing |
| Size and RAM | Larger (bundles Chromium) | Smaller shell, PHP still included |
| UI rendering | Same Chromium everywhere | Three engines (WebView2, WebKit, WebKitGTK) |
| Local web server | PHP built-in server | Your choice, e.g. FrankenPHP |
| Code protection | PHP readable | Same |
| Maintenance | Depends on their releases | You own everything |

**Two separately installed apps:** avoid. Two installers, two update paths, version mismatches, port conflicts. Ship **one installer** where the shell starts Laravel as a child process.

**Recommendation:** start with NativePHP, keep NativePHP-specific code inside one service provider so the shell stays swappable. Test on the weakest target hardware with two kitchen screens.

---

## 5. Trying NativePHP Desktop (commands)

Requirements: PHP 8.3+, Composer, Node.js + npm.

```bash
# 1. New test app (choose React starter kit and SQLite)
composer global require laravel/installer
laravel new pos-desktop
cd pos-desktop

# 2. Add NativePHP (answer Yes to NPM dependencies)
composer require nativephp/desktop
php artisan native:install

# 3. Run
npm install
npm run build
php artisan native:run

# Development with hot reload
composer native:dev

# 4. Build installer for the current OS
php artisan native:build
```

Builds `.dmg` on macOS, `.exe`/`.msi` on Windows, `.AppImage`/`.deb`/`.rpm` on Linux. Build on each OS or in CI.

**Troubleshooting:**
- If `native:run` fails after install:
  `cd vendor/nativephp/desktop/resources/electron && npm install`
- If PHP binaries are missing: `composer require nativephp/php-bin`

**What to check:** window settings in `app/Providers/NativeAppServiceProvider.php`; which PHP files are visible in the installed app; RAM use on weakest hardware; barcode scanner typing into a text field.

---

## 6. Electron, Chromium and "native"

**Q:** VS Code is Electron and works on all three OSes, right? Is NativePHP really native, or just Chrome?

**A:**
- Yes, VS Code (and Slack, Discord, Figma desktop) are Electron. Electron is proven; the trade-off is weight, not reliability.
- **Electron is Chromium.** VS Code ships a full copy of Chromium. NativePHP renders the same way.
- **Tauri also uses a browser engine:** WebView2 on Windows (Edge, Chromium-based), WebKit on macOS, WebKitGTK on Linux. It shares the OS copy instead of shipping one, so it's lighter, not more native-looking.
- PhpStorm is Java, not C++. A truly native UI means Qt/C++ or .NET and a full rewrite, which isn't worth it.
- A POS feels native through speed: local SQLite reads/writes, raw printer commands with no dialog, keyboard-driven screens always ready for a scan.

---

## 7. Choosing NativePHP

**Q:** So NativePHP instead of Tauri 2, because it supports React, Inertia and Laravel like the cloud?

**A:** Yes. NativePHP runs a real Laravel app in a Chromium window, so anything working in Chrome works there. Work that still differs from the cloud: SQLite differences, sync code, and hardware (printing, cash drawer). Tauri remains a fallback if Electron proves too heavy; the Laravel code carries over either way.

---

## 8. Cost of the Tauri 2 route

**Estimate:** about **3 to 5 weeks** for one experienced developer to make the Tauri + PHP plumbing production-ready (a demo takes 2 to 3 days), vs a day or two with NativePHP.

| Task | Estimate |
|---|---|
| PHP binaries per OS/chip with needed extensions | 2–4 days |
| Rust process management (port, health check, shutdown, crash restart) | 3–5 days |
| First-run setup (storage, `.env`, app key, SQLite location, migrations) | 2–3 days |
| Queue worker and scheduler processes | 1–2 days |
| Auto-update of shell + PHP files with DB backup | 3–5 days |
| UI testing on three webview engines | ~1 week, then ongoing |
| Antivirus/firewall prompts, orphan processes, Windows paths | open-ended |

Plus permanent upkeep of your own PHP binaries and security updates.

**Notes:**
- "Laravel as API" would force a frontend rewrite. Keep Inertia and load the local Laravel address in the window instead.
- Separate installs mean background services on three OSes. One installer is simpler.

---

## 9. Hardware support

| Device | Connection | NativePHP | Tauri 2 |
|---|---|---|---|
| Barcode scanner | Keyboard input + Enter | Works, no code | Works, no code |
| Receipt printer | ESC/POS over USB/network | `mike42/escpos-php` | Rust ESC/POS crate |
| A4 printer | OS print driver | Built-in print API | Webview print or plugin |
| Cash drawer | Via receipt printer | Same PHP library | Same Rust crate |
| Kitchen printer | Network ESC/POS | Same PHP library | Same Rust crate |
| Scale / customer display | Serial port | Weak in PHP | Strong in Rust |
| Card terminal | Vendor API/SDK | From PHP | From Rust |

For unusual serial/USB hardware, bundle a small helper program (Rust or Go) and call it from Laravel.

---

## 10. Controllers: Inertia + JSON

**Q:** Plan: Tauri 2 with Laravel inside; controllers return JSON when the request is `/api/v1`, else Inertia. Want high scalability.

**A:**
- If the window loads the local Laravel URL, Inertia pages work unchanged; no JSON layer needed for screens.
- A JSON API is still needed for **desktop ↔ cloud sync**. Build it as separate endpoints.
- Don't add `if` checks in every controller. Instead:
  1. Put logic in **Action/Service classes** (`CreateSale`, `ApplyDiscount`, `CalculateTotals`) with no HTTP knowledge.
  2. Keep controllers thin: web controller returns Inertia, API controller returns a JSON API Resource, both calling the same action.
  3. Share actions via a private Composer package.

This lets the same logic power web, desktop, future mobile and integrations.

---

## 11. How Slack, Figma and others handle offline

| App | Shell | Offline | Sync |
|---|---|---|---|
| Slack | Electron | Read recent messages, drafts | Outgoing queue; server is source of truth |
| Figma | Electron | Edit already-open files | Queue on reconnect; server decides; last write wins per property |
| Notion | Electron | Pages marked for offline | Merge on reconnect |
| Linear | Electron | Nearly everything | Full local DB (IndexedDB), background sync |

**Shared patterns:** local data copy, outbox queue, server has final say, "changes since last sync", business rules stay on the server.

**For POS:** follow Linear's local-first approach. Sales complete locally without server confirmation; products/prices flow down, sales/stock movements flow up.

---

## 12. Packages for rms-backend-desktop

> ⚠️ **The repository `hassam-manafatech/rms-backend-desktop` was public.** Make it private (Settings → General → Danger Zone → Change visibility). If any `.env`, keys or tokens were committed, rotate them.

Existing frontend already includes Inertia 3, React 19, Tailwind 4 and Radix/shadcn components.

### Composer

```bash
# Required
composer require nativephp/php-bin        # bundled PHP for offline builds
composer require mike42/escpos-php        # receipt/kitchen printers, cash drawer
composer require brick/money              # exact money maths

# Recommended
composer require spatie/laravel-activitylog       # audit trail (voids, refunds, discounts)
composer require picqer/php-barcode-generator     # barcode labels

# Development
composer require --dev pestphp/pest pestphp/pest-plugin-laravel
composer require --dev larastan/larastan laravel/pint
```

No package needed for: device-generated IDs (`HasUuids`), cloud calls (`Http` client), sync jobs (database queue driver). Add `laravel/sanctum` on the **cloud** app for per-device tokens.

### npm

```bash
npm install react-hotkeys-hook        # keyboard shortcuts
npm install @tanstack/react-virtual   # large product lists
npm install zustand                   # cart state
npm install zod                       # validate sync data
```

Barcode scanning: write a small `useBarcodeScanner` hook (fast keystrokes ending in Enter, ignored when a text field is focused) rather than a package.

### Avoid

- Extra UI kits on top of shadcn.
- Anything needing Redis, Meilisearch or other services on the customer machine.
- Anything loaded from the internet at runtime (CDN fonts, icons).

---

## 13. When Tauri 2 is the right fit

**Strong fit:**
- New apps with no existing server code (logic in TS/Rust).
- Small utilities: menu bar apps, launchers, converters (installers of a few MB).
- Weak or old hardware, kiosks, long-running background apps.
- Hardware and system work: serial, USB, scales, heavy data processing.
- Security-sensitive apps (explicit permission system, compiled core).
- Desktop + mobile from one codebase.
- Performance-heavy apps with a web UI (editors, DB clients, log viewers).

**Weaker fit:** apps built around an existing PHP/Python/Ruby backend, apps needing identical rendering everywhere, teams needing deep native features without Rust experience.

**For this product:** a possible future use is a small Rust hardware helper bundled with the NativePHP app for scales, serial displays or unusual printers.

---

## Next steps

1. Make the repository private and rotate any exposed secrets.
2. Build a NativePHP proof of concept: scan → cart → pay → receipt → kitchen ticket.
3. Test RAM use on the weakest target machine with two kitchen screens connected.
4. Write the SQLite schema and sync protocol spec; keep it in `CLAUDE.md` / `AGENTS.md`.
5. Extract POS logic into Action classes in a private Composer package shared with the cloud.
6. Add the cloud sync API with Sanctum device tokens.
7. Set up CI building installers for Windows, macOS and Linux.
