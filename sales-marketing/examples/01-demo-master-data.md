# Example 1 — Demo master data

[← Examples](README.md) · Guide: [02 Setup & settings](../02-setup-and-settings.md) · Next: [Example 2](02-sales-setup-and-pricing.md)

## 1. Check the basics (no data to enter)

| Check | Where | What the demo assumes |
|---|---|---|
| Company GSTIN | Administration → Company | Starts with `29` (Karnataka) |
| Financial year starts | Administration → Company | April |
| Units | Masters → Lookups → Units | `PCS` exists, and `DZN` has base unit `PCS` with factor 12 |
| Tax rates | Accounts → Tax config | **GST 5 %** (garments) and **GST 18 %** (freight), effective from a date before today |

## 2. Import the demo masters

Go to **Administration → Bulk import**. Import these files **in this order**; each file needs the ones above it. For each: choose the type, upload the file, **Validate** (no errors expected), then **Import**.

| Order | Type | File | What it creates |
|---|---|---|---|
| 1 | Customer | [`data/demo-customers.csv`](data/demo-customers.csv) | 4 customers |
| 2 | Color | [`data/demo-colors.csv`](data/demo-colors.csv) | DEMO Navy, DEMO White, DEMO Olive |
| 3 | Size | [`data/demo-sizes.csv`](data/demo-sizes.csv) | DEMO S, DEMO M, DEMO L, DEMO XL |
| 4 | Product | [`data/demo-styles.csv`](data/demo-styles.csv) | 3 styles |
| 5 | Product variant | [`data/demo-style-variants.csv`](data/demo-style-variants.csv) | 18 colour × size variants |
| 6 | Sales agent | [`data/demo-sales-agents.csv`](data/demo-sales-agents.csv) | 1 agent |

The **customers**:

| Code | Name | Where | GSTIN (made up) | GST on its quotations* |
|---|---|---|---|---|
| DEMO-C001 | DEMO Northwind Fashion GmbH | Hamburg, Germany | — | — (used for enquiries only) |
| DEMO-C002 | DEMO Coral Bay Retail Pvt Ltd | Mumbai, Maharashtra | 27AAAAA0000A1Z5 | IGST (other state) |
| DEMO-C003 | DEMO Meadow Lane Stores | Bengaluru, Karnataka | 29AAAAA0000A1Z5 | CGST + SGST (same state) |
| DEMO-C004 | DEMO Urban Loom Boutiques | Chennai, Tamil Nadu | 33AAAAA0000A1Z5 | IGST (other state) |

\* when your company GSTIN starts with 29.

The **styles**:

| Code | Name | HSN | Variants |
|---|---|---|---|
| DEMO-ST01 | DEMO Classic Polo Tee | 6105 | Navy, White × S, M, L, XL |
| DEMO-ST02 | DEMO Linen Camp Shirt | 6205 | White, Olive × M, L |
| DEMO-ST03 | DEMO Stretch Chino Trouser | 6203 | Navy, Olive × M, L, XL |

## 3. One step by hand: base unit of the styles

The style import has no unit column. Open each of the three styles (**Masters → Products**) and set **Base unit = PCS**. Without it, quoting in dozens and price-list unit conversion won't work for these styles.

## 4. If an import says "already in use"

Codes are unique, and SKU codes are unique across the whole system. If you import the files a second time, or someone already used a `DEMO-…` code, the rows are refused. Change the codes in the file (e.g. `DEMO2-…`) and import again.

## Check

- [ ] Masters → Customers shows 4 `DEMO` customers.
- [ ] DEMO-ST01 has 8 variants and base unit PCS.
- [ ] Masters → Sales Agents shows DEMO Coastline Trade Agents (5 %).
