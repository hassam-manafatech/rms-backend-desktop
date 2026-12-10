# Desktop ↔ Cloud Sync Design (Proposal)

> **Status:** Draft for review. Nothing in this document is implemented yet.
> **Date:** 2026-12-10
> **Scope:** Offline desktop POS (this repo, NativePHP Desktop + Laravel + Inertia + React + SQLite) syncing with the existing cloud RMS (Laravel + MySQL + MongoDB).
> **Data rule:** Every example in this document uses synthetic data. Tests and fixtures must do the same.

This is decision support for the engineering team. Sections that touch tax invoicing (§6, §13) need review by the compliance/tax function before we rely on them.

---

## 0. What exists in this repository today

I read the whole repository. It is a **fresh Laravel 13 React starter kit plus NativePHP**, with no POS domain yet. These findings shape the design:

| Finding | Where | Why it matters |
|---|---|---|
| No domain models, migrations, API routes or sync code yet. Only `User` + Fortify/passkeys. | `app/Models`, `database/migrations`, `routes/` | Clean slate: every synced POS table can use Snowflake IDs from day one (§4). Nothing to migrate on the desktop side. |
| Existing tables (`users`, `jobs`, `passkeys`) use auto-increment `id()`. | `database/migrations/*` | Fine for local-only tables. Desktop `users` will become a pulled copy of cloud staff (see §3). |
| NativePHP **replaces the DB connection** at runtime with its own SQLite file (`nativephp.sqlite`), turns on WAL and `busy_timeout=5000`, and points the queue tables at it. | `vendor/nativephp/desktop/src/NativeServiceProvider.php` (`rewriteDatabase`) | The outbox, queue jobs and business data share one SQLite file, so "write sale + outbox row in one transaction" is a normal DB transaction. |
| Queue is `database` driver; NativePHP auto-starts a `default` queue worker. | `config/queue.php`, `config/nativephp.php` (`queue_workers`) | Sync can run as a queued job with no extra infrastructure. |
| Electron calls `php artisan schedule:run` periodically. | `nativephp/electron/electron-plugin/src/server/php.ts` | A scheduled "sync every N minutes" works out of the box; the Sync button can dispatch the same job. |
| The PHP server binds to **`127.0.0.1` only** and is PHP's built-in single-threaded server (`php -S`). | `php.ts` lines ~106, ~510 | The **local hub** (other tills/KDS on the shop LAN) cannot work as-is. It needs a separate LAN-facing server. Needs a spike (§9). |
| `.env` keys matching `*_SECRET`, `AWS_*` etc. are stripped from builds. | `config/nativephp.php` (`cleanup_env_keys`) | Good, but the device token must not live in `.env` anyway; store it encrypted (Electron `safeStorage`). |
| `app.timezone` is `UTC`. | `config/app.php` | Keep it. Store all timestamps in UTC; branch timezone comes from the cloud (§10). |
| Already installed: `brick/money`, `mike42/escpos-php`, `spatie/laravel-activitylog`; JS: `zustand`, `zod`. **Not installed:** `laravel/sanctum` (belongs on the cloud, not here). | `composer.json`, `package.json` | No new desktop packages needed for sync (the Snowflake generator is a small in-house class, §4.4). |
| `ARCHITECTURE.md` records the agreed decisions (NativePHP, SQLite, shared Composer package, Sanctum device tokens). | repo root | This document builds on it and does not change those decisions. |

**The cloud codebase is not in this repo.** Table names below (`orders`, `order_items`, `carts`, `products`, …) are my assumptions. Before implementation we need the real cloud schema for the tables involved (see Open questions, §15).

---

## 1. Goals and non-goals

**Goals**
- Checkout never waits for the network. A till keeps selling for days without internet.
- The cloud ends up with exactly the same sales, payments, refunds and stock movements the desktop recorded: no loss, no duplicates.
- Master data (products, prices, taxes, staff, settings) flows down automatically.
- A user can move between desktop-offline, cloud web app and desktop-offline again without corrupting data.
- Retrying anything is always safe.

**Non-goals (for v1)**
- Real-time collaborative editing of the same open order on two devices at once.
- Managing products on the desktop.
- Running the full cloud feature set offline.

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Tenant** | One customer company in the cloud. |
| **Branch** | One shop/restaurant location. |
| **Device** | One installed copy of the desktop app, registered with the cloud. Has its own ID, token and invoice series. |
| **Hub** | The device in a branch that other tills/KDS on the LAN talk to (§9). |
| **Channel** | Where a record was created: `desktop`, `cloud_web`, `online_ordering`, … |
| **Aggregate** | A group of rows that must sync together, e.g. an order with its lines, payments and stock movements. |
| **Outbox** | Local table `sync_outbox` of changes waiting to go up. |
| **Change log** | Cloud table `sync_changes` of changes waiting to go down. |

---

## 3. Which data goes which way

Three directions, each with one fixed conflict rule. **No table is edited on both sides with "last write wins" on the same field.** That is the main way we avoid conflicts.

### 3.1 Down only (cloud → desktop). Rule: **cloud wins, always**

The desktop treats these as a read-only cache. Local edits are not possible in the UI.

| Data | Notes |
|---|---|
| Branch, tenant settings, receipt header/footer, branch timezone, currency | |
| Staff users, roles, permissions, POS PINs (hashed) | Deactivating a user takes effect at the next pull. Accepted risk while offline (§13). |
| Categories, products, variants, modifiers, combos, barcodes | Products are archived, never hard-deleted (§7.4). |
| Price lists and prices (with `effective_from` / `effective_to`) | Lets the cloud send tomorrow's prices today. |
| Taxes, discounts, promotions | With validity windows. |
| Payment methods, tables/floor plan, printer and KDS station config | |
| **Stock movements created in the cloud**: purchases, purchase returns, transfers, adjustments, stocktakes | Pulled as movement rows, never as a quantity (§7). |
| Customers (read copy, minimal fields) | Personal data. Pull only what checkout needs (§12). |

### 3.2 Up only (desktop → cloud). Rule: **append-only, the device that created it owns it**

These are created on the desktop and are **never edited after they are final**. A correction is a new record. So there is nothing to conflict with.

| Data | Notes |
|---|---|
| Orders (completed), order lines, order line modifiers | Lines store price, tax and name **snapshots** (§7.2). |
| Payments | Card payments store only the terminal reference, never card data. |
| Refunds, voids, cancellations | New records referencing the original order by ID. |
| Stock movements caused by sales/refunds/wastage on the desktop | |
| Cash sessions (shift open/close), cash in/out, Z-report totals | |
| Audit log (activitylog entries for voids, discounts, price overrides, drawer opens) | |
| Customers created at the till | See 3.3. |
| Device health (app version, last sync, clock offset, pending counts) | Small heartbeat. |

### 3.3 Both ways, with ownership rules

| Data | Rule |
|---|---|
| **Customers** | Either side can create (Snowflake ID made where created, so no clash). Edits: **cloud wins per field**. Desktop edits are sent as a "change request" the cloud applies, then the result comes back down. Possible duplicates (same synthetic phone `+000 555 0100` created on two tills) are merged in the cloud by staff, not automatically. |
| **Open orders (dine-in tabs, held/parked orders)** | **Single owner.** An open order belongs to one device (or to the cloud). Only the owner can add lines, take payment or close it. Others see a read-only copy. Moving it needs a "transfer ownership" call, which needs both sides online. See §5.2. |
| **Kitchen tickets** | Created on the hub from local orders. Remote orders (cloud web, online ordering) come down so the kitchen sees them. KDS status changes (preparing/ready/served) are local and uploaded as events for reporting. |

### 3.4 Not synced

| Data | Why |
|---|---|
| **Carts** (in-progress, unpaid baskets) | A cart is a scratchpad. It becomes an order when it is completed or parked; only then is it synced. Syncing every cart edit creates constant conflicts for no business value. If the cloud's `carts` table must show desktop activity, sync **parked orders** instead (3.3). |
| Sessions, cache, queue jobs, local UI preferences | Local only. |
| `sync_outbox` itself | Local bookkeeping. |

---

## 4. IDs: how we avoid primary-key duplication

> **Decision (2026-12-10):** Snowflake-style 64-bit integer IDs, in a **JavaScript-safe 53-bit layout**. Not UUID or ULID.

### 4.1 Why Snowflake fits this product

| | UUIDv7 / ULID | Snowflake (this design) |
|---|---|---|
| Size | 16 bytes as binary, 36 bytes as `CHAR(36)` | **8 bytes (`BIGINT`)** |
| Same type as existing cloud keys | No: needs a second column and a UUID→ID resolver | **Yes: cloud `id` columns are already `BIGINT`** |
| Index locality | Good: both are time-ordered, so no random page splits (unlike UUIDv4) | Good: time-ordered |
| Generated offline without coordination | Yes, fully random part | Yes, **once the device has a node ID** (given at registration, which already needs the cloud) |
| Clock dependence | Low | **Must be handled** (§4.4) |
| Safe as a JSON number in React | n/a (string) | **Only if ≤ 2^53**, hence the layout below |

To be fair to UUIDv7 and ULID: being time-ordered, they don't fragment indexes the way UUIDv4 does. Their real costs are size (2–4.5× a `BIGINT`, repeated in every secondary index and foreign key) and not matching the cloud's existing `BIGINT` keys. That second point is what makes Snowflake the better choice here: **cloud foreign keys keep their type, and there's no second ID column or resolver.**

### 4.2 Bit layout (53 bits, JavaScript-safe)

Standard Snowflake uses 63 bits, which exceeds JavaScript's `Number.MAX_SAFE_INTEGER` (2^53 − 1). Large IDs would be **silently corrupted** in Inertia props, JSON and React state. The existing cloud React app passes IDs as numbers, so we use a 53-bit layout instead:

```text
 52                          22 21               7 6      0
┌──────────────────────────────┬──────────────────┬────────┐
│ seconds since epoch (31 bit) │  node ID (15 bit)│ seq (7)│
└──────────────────────────────┴──────────────────┴────────┘
epoch = 2026-01-01T00:00:00Z
```

| Part | Bits | Range | Notes |
|---|---|---|---|
| Timestamp | 31 | ~68 years (until ~2094) | Seconds, not milliseconds, to stay under 2^53. |
| Node ID | 15 | 32,768 nodes | One per device, for the lifetime of the product. Node IDs are **never reused**. `0–255` reserved for the cloud. |
| Sequence | 7 | 128 IDs per second per node | Plenty for a till. If exhausted, the generator moves to the next logical second instead of waiting (§4.4). |

- Example (synthetic): node `1042`, 2026-12-10 09:00:00 UTC, seq 5 → `(29667600 << 22) | (1042 << 7) | 5` = `124434933483781`.
- IDs are roughly time-ordered across devices (to the second) and strictly increasing per node.
- **Capacity check needed:** 32,768 lifetime devices across all tenants. If we expect more (counting reinstalls), take bits from the timestamp or sequence and rerun the numbers before implementing. See §15.

### 4.3 Where IDs come from

| Data | ID source |
|---|---|
| **Down-only master data** (products, prices, taxes, staff, settings) | The cloud's **existing** `id` (today's auto-increment values). The desktop stores it as its local primary key. **No cloud change needed** for these tables. |
| **Up / both-way data** (orders, lines, payments, refunds, stock movements, cash sessions, customers, audit) | **Snowflake**, generated where the row is born: on the device offline, or in the cloud for web/cloud-created rows. |
| **Local-only tables** (outbox, jobs, cache, sessions) | Plain auto-increment. These values never leave the device. |

The sync API carries these IDs as JSON numbers. They are always ≤ 2^53, so JavaScript handles them correctly.

### 4.4 Generator rules

**Desktop**
- Node ID comes from device registration (§8.1). It's stored locally with the device identity.
- **Several PHP processes generate IDs** (web server, queue worker, scheduler). PHP has no shared memory, so generator state lives in a SQLite row `id_generator(node_id, last_second, last_seq)`. It is updated inside the same write transaction as the insert. SQLite's single writer makes this race-free.
- To keep it cheap, an aggregate **reserves a block** of IDs in one update (an order with 20 lines takes 25 IDs at once).
- **Logical clock:** `second = max(now, last_second)`. If the device clock goes backwards (NTP fix, user change), IDs keep increasing from `last_second`. Uniqueness never depends on the clock being right. If the sequence is exhausted, `second = last_second + 1` (borrow ahead).
- A large backwards jump (e.g. more than 1 minute) is logged and reported in the heartbeat as a tamper signal (§10).
- **Hub mode:** each till keeps its own node ID, even when its rows are written on the hub (one `id_generator` row per node).

**Cloud**
- The cloud runs many PHP-FPM processes and queue workers. Options: an atomic counter per `(node, second)` in Redis (`INCR` with a short TTL), or each process leasing a node ID from the reserved range at boot. **Pick one with the cloud team.**
- Implementation in Laravel: a small `HasSnowflakeIds` trait built on `HasUniqueIds` (`$incrementing = false`, `$keyType = 'int'`, `newUniqueId()` calls the generator). Shared package code, used by both apps. No external package needed.

### 4.5 Migrating cloud tables that use auto-increment IDs

Only tables that **receive rows from devices** change. Down-only tables keep auto-increment untouched.

**Why we can't just insert desktop IDs into an auto-increment column:** MySQL moves the `AUTO_INCREMENT` counter past any larger value inserted explicitly. After one desktop order with ID `124,…,005` arrives, the cloud's next auto ID becomes `124,…,006`, which is a valid Snowflake another device may generate. **That is a real collision risk.** So those tables must stop using `AUTO_INCREMENT`.

**Steps per table** (`orders`, `order_items`, `payments`, `refunds`, `stock_movements`, `cash_sessions`, `customers`, …):

1. **Audit foreign-key column types.** Every column pointing at these tables must be `BIGINT`. Snowflakes today are already about 1.2×10^14, which overflows `INT`/`UNSIGNED INT` (max ~4.3×10^9). Older Laravel migrations often used `integer()` / `unsignedInteger()`. **Widen them first.** This also applies in MongoDB documents and in any other service or report that stores these IDs.
2. **Audit every insert path** into the table: Eloquent creates, `DB::table()->insert()`, imports, other services, seeders, triggers, stored procedures. Each must get its ID from the generator. Removing `AUTO_INCREMENT` makes a forgotten path **fail loudly** (`Field 'id' doesn't have a default value`) instead of silently colliding. That's the safety net, but find them first.
3. **Audit the cloud frontend and APIs** for code assuming IDs are small or sequential: for example `id > lastId` pagination (still fine: IDs increase over time), `INT` casts in PHP or SQL, IDs in spreadsheets or exports (Excel rounds numbers above 15 digits), and third-party integrations.
4. **Deploy the generator** in cloud models for these tables (`HasSnowflakeIds`), with a feature flag.
5. **Remove `AUTO_INCREMENT`:** `ALTER TABLE orders MODIFY id BIGINT UNSIGNED NOT NULL`. On large tables this rebuilds the table, so use `gh-ost` or `pt-online-schema-change`, and test on a production-size copy.
6. **Existing rows keep their old small IDs.** No collision is possible: the smallest Snowflake from the 2026 epoch is far above any existing auto-increment value. Assert this at deploy time (`MAX(id)` < the first Snowflake issued).

**Fallback if the audit shows a table is too risky to change:** keep its auto-increment `id`, add `sync_id BIGINT UNSIGNED UNIQUE` (a Snowflake), and have the sync API use `sync_id` for that table. This brings back the resolver for that one table only.

### 4.6 Things Snowflake IDs reveal

An ID shows when it was created and which device made it. In public URLs (online ordering, receipts with links), that leaks rough order volume and timing. Use the human-readable number (§6) or a separate random token in public URLs. Never use the raw ID.

## 5. User switches between offline desktop and cloud web

### 5.1 Scenario walk-through

*Synthetic example: user "Cashier A" at branch `B01`, device `T02`.*

| Time | Where | What happens |
|---|---|---|
| 09:00–10:00 | Desktop, offline | 30 orders created locally (`B01-T02-000101` … `000130`). Each writes order + lines + payments + stock movements + outbox rows in **one** SQLite transaction. Receipts print. |
| 10:00 | Desktop comes online | Scheduled sync (or Sync button) pushes the 30 orders **oldest first**, then pulls changes. |
| 10:05–11:00 | Cloud web app | Same user sells 12 orders on the web. They get the **cloud's own series** (`B01-WEB-000045` …). Admin changes the price of a product and records a purchase of 50 units. |
| 11:00 | Desktop online, then offline | Before going offline, the last pull brought down: new price, purchase movement (+50), and (if branch-order pull is enabled) the 12 web orders as read-only rows for reports. |
| 11:00–12:00 | Desktop offline | Sells at the **new** price. Local stock = previous sum + 50 − sales. |
| 12:00 | Online again | Push the new orders; pull again. |

**What does not conflict, and why:**
- Desktop orders and web orders are **different records** with different Snowflake IDs (different node IDs) and different number series. Both simply exist.
- Stock is a sum of movements from both sides. Order of arrival does not matter (§7.3).
- The price change is master data: the cloud wins and the desktop just applies it. Orders already rung keep their snapshot price.

### 5.2 The one real conflict: the same open order edited on both sides

Example: a dine-in tab opened on the desktop, then someone tries to add items to it from the web while the desktop is offline.

**Rule: single owner.**
1. Each open order has `owner_device_id` (or `owner = cloud`).
2. Only the owner may change it. The cloud UI shows non-owned open orders as read-only, with "owned by till T02, last seen 10:42".
3. To move a tab to the web (or to another till), call **transfer ownership**. It needs the current owner online (or, through the hub, reachable on the LAN).
4. **Escape hatch:** an admin can **force-take** ownership of an order whose owner is offline for too long. If the old owner later uploads changes to it, they are not lost: they are stored as **conflict records** and shown in a "Needs review" list in the cloud. Nothing is silently dropped.

To keep even forced cases mergeable, order lines are **append-only**: removing an item is a new "void line" row, not a delete. Two sides adding lines therefore produce a union, not an overwrite. Only the order header's status needs a rule. It uses a state machine where terminal states win: `voided` > `refunded` > `paid` > `open`. A paid order cannot be reopened by a stale update.

---

## 6. Human-readable order and invoice numbers

Snowflake IDs are the identity. Customers and tax receipts need short, sequential numbers. Rule: **each device has its own series**, so devices never compete for the next number.

### 6.1 Format

```text
{branch_code}-{device_code}-{sequence}
B01-T02-000123
```

- `branch_code` and `device_code` are assigned by the cloud when the device is registered. They never change and are never reused for another device.
- `sequence` is a per-device counter in a local table `number_series` (`series_key`, `next_value`). It is incremented **inside the same transaction** as the order insert, so it is gapless on that device. SQLite allows one writer at a time, so two orders can't take the same number.
- The cloud web app is just another "device" with its own code (`B01-WEB-000045`).
- Different document types get separate series if required (`INV`, `RFD`, `ORD`).
- **Reinstall or replacement:** a new install always registers as a **new device code**, never continuing the old series. This avoids restarting at 1 and duplicating numbers.
- **Cloud check:** the cloud keeps a unique index on (`device_id`, `document_type`, `sequence`). If it ever receives a duplicate number with a different ID, it accepts the record, flags it, and alerts. This catches cloned devices (§13).

### 6.2 Tax e-invoicing (needs compliance review)

If these receipts are tax invoices in Saudi Arabia, **ZATCA e-invoicing (Fatoora) Phase 2** most likely applies. As I understand it, that means:
- Each POS device is an **EGS unit** onboarded with ZATCA and holding its own cryptographic certificate (CSID).
- Each invoice carries a UUID, an **invoice counter (ICV)** and the **hash of the previous invoice (PIH)**. This is a per-device chain, which fits the per-device series above.
- **Simplified (B2C) invoices must be reported to ZATCA within 24 hours.** A device offline for longer would be non-compliant.
- The QR code and cryptographic stamp must be generated **on the device at sale time**, offline.

This has a big impact on the desktop (signing keys on the device, the hash chain must never fork, a maximum offline duration). **Please confirm with the compliance/tax team before we finalize §6.** I'm not giving tax or legal advice here; this needs to be verified.

---

## 7. Prices, purchases, purchase returns and stock

### 7.1 Prices

- Prices come down as master data with `effective_from` / `effective_to`. The cloud can schedule a change ahead of time, so an offline till still switches at the right moment.
- The desktop picks the price valid **at the moment of sale**, using device time (with tamper checks, §10).
- When the cloud changes a price while a till is offline, the till keeps the old price until its next pull. **This is accepted by design.** The order line records what was actually charged.

### 7.2 Already-rung sales are never repriced

Each order line stores a snapshot: `product_id`, `name`, `unit_price`, `tax_rate`, `tax_amount`, `discount`, `price_list_version`. The cloud stores **exactly what the desktop sent** and never recalculates. Money is stored as integers in minor units (halalas), handled with `brick/money`.

The cloud also checks each line: was `unit_price` the price valid at `occurred_at`? If not, it adds a **price variance** flag for the report. It never changes the order. This shows how many sales a late sync affected.

### 7.3 Stock as movements

One table on both sides: `stock_movements`.

| Column | Example (synthetic) |
|---|---|
| `id` | `124434933483781` (Snowflake) |
| `branch_id`, `product_id` | |
| `quantity_delta` | `-2`, `+50` |
| `type` | `sale`, `refund`, `purchase`, `purchase_return`, `transfer_in`, `transfer_out`, `wastage`, `adjustment`, `stocktake` |
| `source_type`, `source_id` | `order` + order ID, `purchase` + purchase ID |
| `occurred_at` (UTC), `device_id`, `channel` | |

- **On hand = sum of movements.** Each side keeps a cached `stock_levels` projection, recomputed from movements and never synced.
- **Purchases and purchase returns** are recorded in the cloud and arrive as `+`/`−` movements in the pull. The desktop just inserts them. Order doesn't matter: addition is commutative.
- **Sales offline** create `−` movements locally and push them up.
- **Negative stock is allowed** (configurable warning). A POS must not refuse a sale because the books are behind. The cloud reports negative stock for follow-up.
- **Stocktake while tills are offline:** the counted quantity is stored with its `counted_at` time. The cloud computes the adjustment as `counted − sum(movements with occurred_at ≤ counted_at)` **when it calculates**, and recomputes if older offline sales arrive later. A count taken at 10:00 is not distorted by 09:30 sales that sync at 11:00.

### 7.4 Deletions

- Master data is **archived** (`archived_at`), not deleted. Old orders keep pointing at the archived product. The pull sends archived rows so the desktop hides them from sale but keeps them for history and refunds.
- True hard deletes in the cloud (rare) are sent as **tombstones** in the change log (`op: delete`).
- Desktop business records are never deleted. Voids and refunds are new records.

### 7.5 Refunds of sales made elsewhere

A refund references the original order ID. If the original was made on another till or the web, the desktop needs its copy:
- **Online:** fetch it on demand (`GET /orders/{id}`).
- **Offline:** allow it only if the branch-orders pull (§8.3) already brought it down. Otherwise allow a "refund without receipt" with a manager PIN and a reason, logged.

---

## 8. Sync protocol

All endpoints are on the **cloud**, under a versioned prefix, authenticated with the **device token**.

### 8.1 Device registration

`POST /api/sync/v1/devices/register`
A staff member logs in on first run, picks the branch, and the cloud returns:
```json
{
  "device_id": 501,
  "node_id": 1042,
  "device_code": "T02",
  "branch_id": 12,
  "branch_code": "B01",
  "token": "<sanctum token, shown once>",
  "min_app_version": "1.4.0"
}
```
- `node_id` is the device's Snowflake node (§4.2). It is allocated once and never reused, even after the device is retired.
- The token is a **Sanctum personal access token owned by the device**, with abilities like `sync:push` and `sync:pull`. It can be revoked from the cloud admin.
- It is stored encrypted with Electron `safeStorage` (OS keychain), not in `.env` or plain SQLite.

### 8.2 Push (desktop → cloud)

**Local outbox** (`sync_outbox`, local-only, written in the same transaction as the business change):

| Column | Purpose |
|---|---|
| `id` | Local auto-increment, used for ordering only. |
| `aggregate_type`, `aggregate_id` | e.g. `order`, `124434933483781`. |
| `payload` | JSON snapshot of the whole aggregate at commit time. |
| `schema_version` | Payload format version. |
| `status` | `pending`, `sending`, `done`, `failed`. |
| `attempts`, `next_attempt_at`, `last_error` | Retry state. |
| `created_at`, `pushed_at` | |

The **aggregate** is the unit of sync: one order envelope contains the header, lines, modifiers, payments, stock movements and audit entries. The cloud saves it **all or nothing** in one transaction, so it never sees an order without its lines.

`POST /api/sync/v1/push`
```json
{
  "batch_id": 124434933483846,
  "device_id": 501,
  "app_version": "1.4.2",
  "sent_at_device": "2026-12-10T09:15:00Z",
  "items": [
    {
      "outbox_id": 4512,
      "type": "order",
      "id": 124434933483781,
      "schema_version": 1,
      "hash": "sha256:…",
      "occurred_at_device": "2026-12-10T08:41:12Z",
      "data": { "number": "B01-T02-000123", "lines": [], "payments": [], "stock_movements": [] }
    }
  ]
}
```

Response, **one result per item**:
```json
{
  "server_time": "2026-12-10T09:15:01Z",
  "results": [
    { "outbox_id": 4512, "status": "accepted" },
    { "outbox_id": 4513, "status": "duplicate" },
    { "outbox_id": 4514, "status": "rejected", "code": "validation", "message": "unknown product_id" },
    { "outbox_id": 4515, "status": "retry", "code": "dependency_missing" }
  ]
}
```

**Idempotency**
- The aggregate ID is the cloud primary key, so it is unique. If it already exists **with the same hash**, the response is `duplicate`, which the desktop treats as success.
- **Same ID with a different hash** should never happen, since aggregates are immutable. If it does, the cloud stores the new version as a conflict record for review and returns `duplicate` so the outbox doesn't loop.
- The cloud records `(device_id, batch_id)` so a replayed request is cheap.

**Ordering and dependencies**
- Push in outbox order (oldest first).
- If an item references something the cloud doesn't have yet (e.g. a customer created on this till, still in the outbox), the server returns `retry: dependency_missing`. The client sends dependencies first: customers before orders, orders before refunds.

### 8.3 Pull (cloud → desktop)

The cloud writes a row to **`sync_changes`** in the same transaction as every change to synced data:

| Column | Purpose |
|---|---|
| `id` | BIGINT auto-increment: the cursor. |
| `tenant_id`, `branch_id` (nullable = all branches) | Scope. |
| `entity`, `entity_id` | What changed. |
| `op` | `upsert` or `delete`. |
| `changed_at` | Info only. |

Write it from model observers or, better, from the shared Action classes. Raw SQL updates that bypass Eloquent would be missed. Bulk imports must write change rows explicitly.

`GET /api/sync/v1/pull?cursor=<opaque>&limit=500`
```json
{
  "changes": [
    { "entity": "product", "op": "upsert", "id": 7340, "data": { "name": "Test Burger", "barcode": "0000000000017" } },
    { "entity": "price", "op": "upsert", "id": 88112, "data": { "product_id": 7340, "amount_minor": 1500, "effective_from": "2026-12-11T00:00:00Z" } },
    { "entity": "stock_movement", "op": "upsert", "id": 124434681693057, "data": { "type": "purchase", "quantity_delta": 50 } },
    { "entity": "product", "op": "delete", "id": 7311 }
  ],
  "next_cursor": "<opaque>",
  "has_more": true
}
```

- The **cursor is the change-log ID, not `updated_at`**. Timestamps break on clock differences, identical seconds and long transactions.
- **Gap safety:** with concurrent cloud transactions, ID 101 can commit after ID 102. The server only serves changes older than a short safety window (e.g. 5 seconds). Applying a change is an idempotent upsert, so re-reading a small overlap is harmless.
- The server sends the **current row state** for each changed entity, not the diff. Several changes to one product collapse into one row.
- The desktop applies a page and saves the new cursor **in one local transaction**.
- **Branch orders (optional):** orders created by other channels in the same branch can come down read-only for local reports and refunds (§7.5). These are flagged `origin != this device` and are never pushed back.

**First sync and full resync:** `GET /api/sync/v1/snapshot` pages through all current master data. The server captures the latest change-log ID **before** starting, and the client continues pulling from that cursor afterwards. A full resync is also the recovery path if the cursor is lost or older than the change-log retention (keep about 90 days).

### 8.4 When sync runs

- **Scheduled:** Laravel scheduler (Electron calls `schedule:run`) dispatches a `RunSync` job every minute when online. The job holds a lock (`withoutOverlapping` / cache lock) so runs never overlap.
- **Manual:** the "Sync now" button dispatches the same job and shows progress.
- **After each sale:** an extra push is requested (debounced), so sales usually reach the cloud within seconds when online.
- **Each run:** push first (so the cloud has our sales), then pull. Each run has a time budget (e.g. 50 seconds), then yields and continues next run.
- **Status bar on screen:** online/offline, last successful sync time, pending count, failed count. Staff must be able to see "247 sales not uploaded".

### 8.5 Batching, retries, errors

| Situation | Behavior |
|---|---|
| Network error, timeout, 5xx | Retry with exponential backoff and jitter (e.g. 5 s → 10 min max). Outbox rows stay `pending`. |
| `429` | Respect `Retry-After`. |
| `401` (token revoked or expired) | Stop syncing, show "Device must be re-authorized". **Never delete local data.** |
| `426` / "update required" | Keep selling if allowed, show an update banner; block if past a hard deadline (§8.6). |
| Per-item `rejected` (validation) | Mark that outbox row `failed`, keep going with others (unless dependent), and show in a "Sync problems" screen and in cloud monitoring. A bad record must not block the queue. |
| Per-item `retry` | Leave pending and back off. |
| Large backlog (days offline) | Batches of ~100 aggregates or ~1 MB, gzip, oldest first, loop until empty within the time budget. |
| Crash mid-push | Rows marked `sending` reset to `pending` on startup. Idempotency makes the resend safe. |

### 8.6 Versioning

- Path version: `/api/sync/v1`. A breaking change means `/v2`; `/v1` stays alive for an agreed period (e.g. 90 days).
- Each payload carries `schema_version`. The cloud upgrades older payloads to the current shape before saving (an "upcaster" per version).
- Headers `X-App-Version` and `X-Device-Id` go on every call. Each response carries `min_app_version` and an optional `update_deadline`.
- **Desktop schema migrations:** back up the SQLite file before every migration. Never run a migration that drops or rewrites outbox rows. Push the outbox **before** auto-update installs, when online.

---

## 9. Multiple tills and the local hub

**Recommended topology:** one **hub** per branch. Other tills and KDS screens use the hub over the shop LAN. **Only the hub syncs with the cloud.**

```text
            Cloud (MySQL + MongoDB)
                    ▲  push / pull (HTTPS, device token)
                    │
             ┌──────┴──────┐
             │  Hub (T01)  │  SQLite, outbox, number series per till
             └──┬───────┬──┘
          LAN   │       │   LAN
           ┌────┴──┐ ┌──┴─────┐
           │ Till  │ │  KDS   │
           │ T02   │ │ screen │
           └───────┘ └────────┘
```

- **One database per branch** (on the hub) means no till-to-till sync, one stock total, and one owner for open tabs, so kitchen screens see every order.
- Each till still has **its own device code and number series**, stored on the hub.
- **What we must build or check:**
  1. NativePHP's PHP server listens on `127.0.0.1` with PHP's single-threaded built-in server (verified in `php.ts`). The hub needs a **LAN-facing, multi-request server**: for example a bundled FrankenPHP or Caddy+php-fpm, started by the hub. Needs a spike.
  2. LAN security: pairing tills to the hub with a one-time code, TLS or at least a per-till token, and firewall prompts on Windows.
  3. Hub discovery (mDNS or a typed IP) and what happens when the hub machine is off.
- **v1 suggestion:** ship **single-device mode first** (each device syncs directly with the cloud). Add hub mode as phase 2, after the spike. The sync protocol does not change; only where the database lives.
- **Hub down:** tills cannot sell in pure hub mode. A later option is "till fallback mode": the till sells into its own local SQLite and syncs to the hub (or cloud) when it returns. The same outbox protocol works because IDs and number series are already per device.

---

## 10. Time and clocks

- Store everything in **UTC**. The branch timezone (e.g. `Asia/Riyadh`) comes from the cloud and is used only for display, business day and reports.
- Each order has `occurred_at_device` (device clock), `received_at_server` (cloud clock) and an explicit **`business_date`** (from the open cash session). A restaurant shift that crosses midnight belongs to one business day.
- **Clock checks:** every sync response includes `server_time`. The desktop stores the offset. If it is above a threshold (e.g. 5 minutes), it shows a warning and records it in the heartbeat. The cloud flags orders whose device time is in the future or far from the received time.
- **Tamper signals:** device time going backwards (an order older than the previous one in the same series) is flagged. The per-device sequence number, not the clock, is the source of truth for ordering within a device.

---

## 11. SQLite vs MySQL on the desktop

**Recommendation: SQLite.** Revisit only if the hub spike shows SQLite can't keep up.

| | SQLite | MySQL on the customer machine |
|---|---|---|
| Install | Nothing; one file, built into PHP | Install and run a service on Windows/macOS/Linux; we'd own upgrades |
| NativePHP support | Native (it configures WAL and busy timeout itself) | Manual configuration |
| Failure modes | File locked or corrupted (rare with WAL) | Service won't start, port 3306 taken, antivirus, password resets, disk full |
| Backup / restore | Copy one file | Dump/restore tooling |
| Memory | Near zero | Hundreds of MB |
| Concurrency | One writer at a time; ample for one shop (dozens of writes a minute) | Many writers |
| Same SQL as cloud | No: dialect differences | Yes |
| Encryption at rest | Not by default (SQLCipher needs a custom PHP build) | Possible, complex |
| Support load | Low | High: every shop becomes a DB server to support |

**Handling dialect differences:** keep shared Action classes free of raw MySQL-only SQL (`JSON_*` functions, `ON DUPLICATE KEY`, date functions). Use Eloquent and the query builder (`upsert()` works on both). Run the shared package's test suite on **both** SQLite and MySQL in CI.

---

## 12. MongoDB on the cloud side

- **The desktop never talks to MongoDB.** The sync API is the only interface, and the desktop doesn't know which database holds which data.
- **Down:** if data the desktop needs lives in MongoDB (e.g. menu layouts, settings documents), the cloud exposes it through the same `/pull` endpoint as normal entities. Its changes must also write `sync_changes` rows. If MongoDB is written by code paths that skip the Laravel app, use MongoDB change streams to feed the change log.
- **Up:** if the cloud stores some uploaded data in MongoDB (e.g. audit logs, KDS events), the push handler writes there. Make it idempotent with a unique index on the Snowflake `id` (stored as `NumberLong`).
- **Cross-database atomicity:** an order aggregate stored partly in MySQL and partly in MongoDB cannot be saved in one transaction. Make MySQL the source of truth for the aggregate, and write the MongoDB part afterwards from a queued job (a cloud-side outbox), retried until done.
- **Need from you:** the list of collections involved in POS/KDS/reports (§15).

**Personal data (PDPL):** customer phone numbers and names are personal data. Pull only the fields checkout needs. Don't log sync payloads containing them. Encrypt the token at rest. Consider SQLite encryption (§13). Confirm the retention period for customer data on devices with the data-protection team.

---

## 13. Risks and edge cases

| # | Risk / edge case | Handling |
|---|---|---|
| 1 | **Partial batch failure** | Results are per item. Accepted items are done; failed items stay in the outbox. Aggregates are atomic on the server. |
| 2 | **Large backlog** (days offline) | Batched, oldest first, time-budgeted, resumable. Show the backlog count to staff. Alert the cloud when a device hasn't synced in N hours. |
| 3 | **Poison record** blocks sync | Mark `failed`, continue with others, show in "Sync problems" screen and cloud dashboard. Allow support to replay it after a fix. |
| 4 | **Duplicate upload** (retry, crash, double click) | Unique aggregate ID + hash → `duplicate` = success. |
| 5 | **Same open order edited on two sides** | Single owner, transfer ownership, force-take with conflict records (§5.2). |
| 6 | **Price changed while offline** | Accepted. Line snapshot keeps what was charged; cloud flags price variance. Use `effective_from` for planned changes. |
| 7 | **Product archived in cloud while still sold offline** | The order is still accepted (it's a fact that happened). Archived products are never hard-deleted. |
| 8 | **Staff deactivated in cloud while device offline** | They can still log in until the next pull. Keep the offline window short; the cloud can see which user made each sale. Optionally cap offline login with a "last verified" age. |
| 9 | **Negative stock** after merging | Allowed. Report and investigate; never block a sale. |
| 10 | **Device lost, stolen or wiped with unsynced sales** | Those sales are lost. Mitigate: sync after every sale when online, show unsynced count/age prominently, warn above a threshold, optional periodic encrypted local backup. Revoke the token remotely. |
| 11 | **Reinstall / new machine** | Always registers a new device code and number series. Never reuse old codes. Old device marked retired once its outbox is empty, or forced. |
| 12 | **Cloned device** (SQLite file copied to a second PC) | Same device and node ID on two machines would generate **colliding Snowflake IDs** and fork the number series and hash chain. Detect: device fingerprint in the heartbeat, number sequences going backwards or duplicated per device. Block one device and alert. |
| 13 | **Clock tampering** | Device vs server time recorded, offset warnings, sequence over clock for ordering (§10). |
| 14 | **Schema change between versions** | `schema_version` on every payload, upcasters on the cloud, `/v1` kept alive, backup before local migration, outbox drained before auto-update when online. |
| 15 | **Old app versions in the field** | `min_app_version` + `update_deadline`; heartbeat reports versions so support knows who to contact. |
| 16 | **Change-log cursor gaps** (out-of-order commits) | Safety window + idempotent upserts (§8.3). |
| 17 | **Cursor lost or too old** | Full resync via `/snapshot`. Local business data and outbox are untouched by a resync. |
| 18 | **Cloud writes that skip Eloquent** (raw SQL, imports, MongoDB scripts) | Must write `sync_changes` explicitly. Add a nightly checksum job per branch (counts/hash of products and prices) that the desktop compares, and trigger a resync on mismatch. |
| 19 | **Sequential tax numbering / ZATCA** | Per-device gapless series, hash chain on device, 24-hour reporting window (§6.2). **Needs compliance review.** |
| 20 | **Business day across midnight** | Explicit `business_date` from the cash session (§10). |
| 21 | **Refund of an order from another device while offline** | Only if pulled earlier; otherwise "refund without receipt" with manager PIN and reason (§7.5). |
| 22 | **Online orders (web/delivery) can't reach the kitchen while the shop is offline** | Unavoidable. Show "online orders paused" and let the cloud stop accepting online orders for that branch when its hub heartbeat is lost. |
| 23 | **Data on the customer's machine is readable** | Use SQLite encryption if a compatible build is feasible. Keep tokens in the OS keychain. Pull minimal personal data. Never store card data. |
| 24 | **Money rounding differences** between desktop and cloud | Integers in minor units, `brick/money`, one shared calculation Action used by both sides, shared JSON test cases with synthetic baskets. |
| 25 | **Logic drift** between desktop and cloud code | Shared Composer package (`ARCHITECTURE.md`), with the same tests run on both. |
| 26 | **Hub machine failure** | Phase 2 "till fallback mode" (§9). Until then, document a manual switch to another machine. |
| 27 | **Concurrent sync runs** (scheduler + button) | Single lock; the button joins the running sync instead of starting another. |
| 28 | **Outbox growth** | Delete or archive `done` rows after N days. Keep business records, which are needed for local reports and refunds. |
| 29 | **Snowflake IDs above 2^53 corrupted in JavaScript** | The 53-bit layout keeps every ID ≤ 2^53 − 1. Add a test asserting the maximum possible ID is a safe integer. |
| 30 | **Device clock goes backwards → duplicate IDs** | Logical clock `max(now, last_second)`, persisted in SQLite; IDs never depend on the clock being correct (§4.4). |
| 31 | **Cloud `INT` foreign keys overflow** with Snowflake values | Audit and widen to `BIGINT` before switching (§4.5 step 1). |
| 32 | **Forgotten cloud insert path** after removing `AUTO_INCREMENT` | Insert fails loudly; find paths by audit first, roll out per table behind a flag (§4.5). |
| 33 | **Node IDs run out** | Never reuse; monitor allocation; revisit bit split if growth demands (§15 q9). |

---

## 14. Work needed on the cloud side (not in this repo)

1. Snowflake migration for tables that receive device rows (§4.5): widen FK columns to `BIGINT`, audit insert paths, add the generator, drop `AUTO_INCREMENT`. Same for related MongoDB fields.
2. Install Sanctum, plus a `devices` table and admin screens (register, list, revoke, retire, last seen, version).
3. `sync_changes` change log, written by shared Actions/observers.
4. `/api/sync/v1/*` endpoints: register, push, pull, snapshot, heartbeat, order lookup.
5. Push ingestion with aggregate transactions, idempotency, conflict records table and review screen.
6. Number series per device (cloud web is its own series).
7. Ownership fields on open orders + read-only UI for non-owned orders.
8. Monitoring: devices not synced in N hours, failed items, clock offsets, price variances, duplicate numbers.

---

## 15. Open questions for you

1. **Cloud schema:** which cloud tables hold carts, orders, order items, payments, refunds, stock, purchases and customers? What do they look like?
2. **MongoDB:** which collections relate to POS, kitchen or reports, and which direction would they sync?
3. **Carts:** does any business process depend on seeing **unpaid carts** from the desktop in the cloud, or are parked orders enough (§3.4)?
4. **Open tabs:** do dine-in tabs need to move between desktop and web, or is single-owner + transfer acceptable?
5. **Tax invoices:** is the desktop issuing ZATCA tax invoices? Who in compliance should review §6.2?
6. **Maximum offline time** the business accepts (it affects ZATCA and risk #8/#10).
7. **Hub:** is multi-till per shop needed in the first release, or can v1 be single-device?
8. **Branch orders down:** should the desktop show other channels' orders in its reports?
9. **Device capacity:** how many devices (including reinstalls and replacements) do we expect over the product's life? The 53-bit layout allows 32,768 node IDs (§4.2).
10. **Cloud ID generator:** does the cloud have Redis in production (for the per-second counter), or should cloud processes lease node IDs (§4.4)?
11. **Integrations:** which external systems, exports or reports store or compare order/customer IDs and may assume `INT` or small numbers (§4.5 step 3)?

---

## 16. Suggested implementation steps (after approval)

Each step is small and tested with synthetic data only.

1. Desktop: `HasSnowflakeIds` trait + generator (logical clock, block reservation, multi-process safe) with tests, `sync_outbox`, `number_series`, `sync_state` (cursor, device identity) migrations + tests.
2. Desktop: `CompleteSale` Action writing order aggregate + stock movements + outbox + number in one transaction + tests.
3. Cloud: FK/insert-path audit, generator, `AUTO_INCREMENT` removal on device-written tables + tests.
4. Cloud: device registration + Sanctum tokens.
5. Cloud + desktop: push endpoint and client, idempotency, per-item results, retries, with feature tests and a fake HTTP cloud (`Http::fake`).
6. Cloud: `sync_changes` + pull endpoint; desktop: pull client + cursor + apply.
7. Snapshot / full resync.
8. Sync status UI, Sync button, scheduler job with lock.
9. Stock projection + stocktake math.
10. Open-order ownership.
11. Hub spike, then hub mode.
12. ZATCA work, as defined by compliance.
