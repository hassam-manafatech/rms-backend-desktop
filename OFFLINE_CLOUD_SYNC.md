# Context

I'm building an offline-capable desktop POS for our restaurant/retail management system (RMS). Please read this whole brief before answering.

## Our product
- **Cloud app (existing, large):** Laravel + Inertia.js + React. Databases: **MySQL** (main relational data) and **MongoDB** (some data). Many features beyond POS.
- **Desktop app (this repo):** Laravel + Inertia + React packaged with **NativePHP Desktop** (Electron + bundled PHP). Runs on Windows, macOS and Linux. Contains only these modules: **POS, cart, kitchen (KDS), and a few reports**. The full cloud code is NOT shipped to customers.
- **Products are not managed on the desktop.** The desktop fetches products, prices etc. from the cloud API and stores them locally in **SQLite**.
- Shared business logic should eventually live in **Action/Service classes** in a private Composer package used by both cloud and desktop (not copy-paste).
- One machine in a shop may act as a **local hub** so kitchen screens and other tills on the shop network keep working without internet.

## Sync principles we have already agreed (refine or challenge them)
1. Every sale is written locally first; the network is never in the checkout path.
2. An **outbox table** (`sync_queue`) written in the same DB transaction as each change; a background worker pushes pending rows when online.
3. **IDs generated on the device** (UUIDv7 / ULID, e.g. Laravel `HasUuids`), never auto-increment, so devices can't collide.
4. **Idempotent uploads**: the server ignores records it already received, so retries are safe.
5. **Sales are append-only**: refunds/voids are new records, not edits.
6. **Stock stored as movements** (+/- events), not a single overwritten quantity, so offline devices merge correctly.
7. **Pull with a cursor**: products/prices come down as "changed since X"; server wins for master data.
8. Version the sync API; the cloud keeps accepting older desktop versions for a period; app can say "update required".
9. Each device gets its own revocable token (e.g. Sanctum on the cloud); no shared secrets in shipped code.
10. Record device time and server time on each sale to detect clock tampering.

# My question

How should we design the sync between the offline desktop app and the cloud?

Specific scenarios I need handled:
- Cart entries and order entries exist in the cloud database. A user works offline on the desktop, then sync runs **on a schedule or via a manual "Sync" button**, and the cloud must end up with the same data.
- **How do we avoid primary key duplication** and other conflicts? Our existing cloud tables use auto-increment IDs today.
- Users may switch back and forth: **offline for 1 hour, then online (using the cloud web app), then offline again**. What happens to data created or changed on both sides in between?
- While a desktop is offline, the cloud may **update product prices**, record a **purchase**, or a **purchase return**. How do those reach the desktop, and how do they interact with offline sales (e.g. stock levels, prices on already-rung sales)?
- **Should we use MySQL on the desktop too**, instead of SQLite, since the cloud uses MySQL (and MongoDB)? Pros/cons for a customer laptop.
- **Any other issues** we should plan for (partial sync failures, large backlogs, multiple tills in one shop, deletions, schema changes between versions, data from MongoDB, time zones, order/invoice numbering that must be sequential for tax receipts, etc.).

# What I want from you

1. **First explore this repository** (models, migrations, config, routes, any existing sync or API code) so your answer fits what actually exists. Tell me what you found that matters.
2. Then give me a **sync design proposal**:
   - Which tables sync in which direction (up, down, both) and the conflict rule for each.
   - The primary key / ID strategy, including **how to migrate existing cloud tables that use auto-increment IDs** without breaking the cloud app (e.g. adding a UUID column alongside the existing ID).
   - Human-readable order/invoice numbers that stay unique per device and acceptable for receipts.
   - The sync protocol: endpoints, payload shape, cursors/checkpoints, batching, retries, idempotency.
   - How prices, purchases, purchase returns and stock movements are handled.
   - SQLite vs MySQL on the desktop, with a recommendation.
   - How MongoDB data on the cloud side fits in, if at all.
   - A list of risks and edge cases with how to handle each.
3. **Do not write implementation code yet.** Write the proposal to `docs/SYNC-DESIGN.md` and wait for my review. After I approve, we'll implement in small steps with tests.

Constraint: use only synthetic/test data in examples and tests, never real customer data.
