# Data Handling Rules (SAMA / PDPL)

- **Synthetic data only.** Tests, factories, seeders, fixtures, docs and examples must use made-up data. Never paste or commit real customer data.
- **Personal data** (names tied to customers, mobile numbers, national ID / Iqama numbers, IBANs, bank or card details) must never appear in code, fixtures, logs or sync payload logs. Use obviously fake values (e.g. `+000 555 0100`, `Test Customer 1`).
- If you are given real customer or financial data, stop. Ask for it to be removed or masked, and continue only with redacted input.
- IDs (company, branch, device, user, Snowflake IDs), CR numbers and unified numbers are not personal data.
- **Card payments:** store only the payment terminal's reference. Never store card numbers or CVV.
- **Pull minimal personal data** to the desktop: only the fields checkout needs.
- Don't log full sync payloads. Log aggregate type, ID, status and error code.
- Output that affects tax invoices, regulatory reporting (ZATCA/SAMA) or financial/legal decisions is decision support only. Flag it for review by the compliance or relevant function.
