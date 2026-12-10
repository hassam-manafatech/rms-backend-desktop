# Sync Rules (desktop ↔ cloud)

The full design is in `docs/SYNC-DESIGN.md` (status: **draft, under review**). Where that document and this file disagree, ask the user. Don't guess.

## Invariants (agreed, do not break)

1. **The network is never in the checkout path.** A sale commits to local SQLite and the receipt prints without any HTTP call.
2. **Outbox in the same transaction.** Every change to synced data writes its `sync_outbox` row inside the same `DB::transaction()` as the business change. Never dispatch a sync job *instead of* writing the outbox.
3. **Snowflake identity.** Tables whose rows are created on devices (orders, lines, payments, refunds, stock movements, cash sessions, customers, audit) use 53-bit Snowflake `BIGINT` primary keys via `HasSnowflakeIds` (layout: 31-bit seconds since 2026-01-01 | 15-bit node | 7-bit seq; see design §4). Never use UUID/ULID or auto-increment for them. Every ID must be ≤ 2^53 − 1 (JavaScript-safe). Local-only tables (outbox, jobs, cache) may use auto-increment.
4. **Down-only data keeps the cloud's existing `id` as its local primary key.** No separate local ID or mapping table.
4a. **ID generator safety:** generator state lives in the database (`id_generator` row per node), updated in the same write transaction. Use a logical clock (`max(now, last_second)`) so a clock moving backwards can't produce duplicates. Never generate IDs from in-memory state alone (several PHP processes run at once).
5. **Idempotent.** Push and pull handlers must be safe to run twice with the same input (unique ID + payload hash; upserts on pull).
6. **Append-only business records.** Orders, order lines, payments, refunds, voids and stock movements are never updated after they are final and never deleted. A correction is a new record. Removing an order item is a "void line" row.
7. **Stock is movements.** Never store or sync an overwritten on-hand quantity. `stock_levels` is a local projection computed from `stock_movements` and is not synced.
8. **Snapshots on lines.** Order lines store name, unit price, tax rate/amount and discount as charged. Never recalculate a completed order from current prices.
9. **Cloud wins for master data.** Products, prices, taxes, staff, settings are read-only on the desktop.
10. **Single owner for open orders.** Only `owner_device_id` may modify an open order.
11. **Pull cursor is the change-log ID, never `updated_at`.**
12. **Versioned API.** Sync endpoints live under `/api/sync/v{n}`. Every payload carries `schema_version`.
13. **Times in UTC**, plus explicit `business_date`. Record both device time and server time on sales.
14. **Never delete local business data** on errors (401, resync, update). Only `done` outbox rows may be pruned.
15. **Secrets:** the device token is stored encrypted (Electron `safeStorage`), never in `.env`, code or plain SQLite.

## Implementation conventions

- Business logic goes in Action classes (`app/Actions/...`) with no HTTP knowledge; controllers stay thin.
- Sync jobs must hold a lock (`ShouldBeUnique` / `withoutOverlapping`) so scheduler and "Sync now" never run together.
- HTTP to the cloud uses Laravel's `Http` client with timeouts and retry. Tests use `Http::fake()`, never a real cloud.
- Avoid MySQL-only or SQLite-only SQL in code meant for the shared package; use the query builder (`upsert()`, etc.).
- Each new sync behavior needs a Pest feature test, including its failure mode: retry, duplicate, rejected item, offline.
