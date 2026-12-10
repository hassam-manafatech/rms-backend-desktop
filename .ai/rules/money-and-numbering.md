# Money and Document Numbering Rules

## Money
- Store amounts as **integers in minor units** (e.g. halalas), in columns named `*_minor`. Never use float or `decimal` arithmetic in PHP.
- Do calculations with `brick/money` (`Money`, `RoundingMode`). One shared calculation Action is used by both desktop and cloud.
- Tax and discount rounding must match the cloud exactly. Cover them with shared test cases built from synthetic baskets.

## Document numbers
- Format: `{branch_code}-{device_code}-{sequence}` (e.g. `B01-T02-000123`). A separate series per document type if required.
- Each device has its own series in `number_series`. Increment it **inside the same transaction** as the document insert, so numbers are gapless on that device.
- Never reuse a device code. A reinstall registers a new device with a new series.
- The Snowflake ID is the identity; the number is for humans and receipts only. Never put raw Snowflake IDs in public URLs (they reveal time and device). Never use the number as a foreign key.
- Tax-invoice (ZATCA) requirements are pending compliance review. See `docs/SYNC-DESIGN.md` §6.2.
