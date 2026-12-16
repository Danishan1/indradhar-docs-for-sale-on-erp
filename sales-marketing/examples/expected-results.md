# Expected results — checklist

[← Examples](README.md)

Every figure from the examples on one page. All amounts are in ₹. "This month" is the month you ran the examples in. If a figure is higher, you probably have extra records in the period (e.g. imported enquiries, Example 5 quotations).

## Pricing (Example 2, Pricing Preview)

| Case | Expected unit price |
|---|---|
| Meadow Lane, DEMO-ST01, 100 PCS | 310.00 |
| Meadow Lane, DEMO-ST01, 600 PCS | 285.00 |
| Meadow Lane, DEMO-ST01, 1200 PCS | 280.25 |
| Coral Bay, DEMO-ST01, 50 DZN | 3,600.00 per DZN |
| Prospect, DEMO-ST02, 400 PCS | 510.00 |
| Urban Loom, DEMO-ST03, 10 PCS | 610.00 |
| Meadow Lane, DEMO-ST02, 200 PCS with code FESTIVE10 (Example 5) | 486.00 |

## Quotations (Example 3)

| Quotation | Taxable | GST | Charges | Grand total | Approval |
|---|---|---|---|---|---|
| 1 — Meadow Lane, 600 × 285 + freight | 1,71,000.00 | 8,550.00 (CGST + SGST) + 360.00 on freight | 2,000.00 | **1,81,910.00** | Not needed |
| 2 — Coral Bay, 50 DZN × 3,600 − 12 % | 1,58,400.00 | 7,920.00 (IGST) | — | **1,66,320.00** | Needed (discount > 10 %) |
| 3 — Urban Loom, 1000 × 510 | 5,10,000.00 | 25,500.00 (IGST) | — | **5,35,500.00** | Needed (total > ₹5,00,000) |

## Orders and sales credit (Example 3)

| Order | Pieces × price | Value | Rep / territory |
|---|---|---|---|
| From Quotation 1 | 600 × 285.00 | **1,71,000.00** | Ravi / DEMO-SOUTH |
| From Quotation 2 | 600 × 264.00 | **1,58,400.00** | Priya / DEMO-WEST |

## Targets (Example 4, Team Performance, this month)

| Row | Target | Actual | Attainment |
|---|---|---|---|
| Ravi | 3,00,000 | 1,71,000 | 57.0 % |
| Priya | 2,50,000 | 1,58,400 | 63.4 % |
| Team Meera | 6,00,000 | 3,29,400 | 54.9 % |
| Company | 10,00,000 | 3,29,400 | 32.9 % |

## Forecast (Example 4)

| Figure | Expected |
|---|---|
| Weighted pipeline (Quotation 3 at 50 %) | 2,55,000 |
| Forecast | 5,84,400 |
| Scenario at 60 % probability | 4,82,400 |

## Commissions (Example 4)

| Payee | Expected |
|---|---|
| Ravi (all-units, 3 %) | 5,130.00 (+ incentive 1,000 at month end) |
| Priya (all-units, 3 %) | 4,752.00 (+ incentive 1,000 at month end) |
| Agent (collected, 5 % of 79,200) | 3,960.00 |
| Ravi on a progressive plan (comparison) | 3,630.00 |

## Campaign budget (Example 5, DEMO-CMP-FEST)

| Measure | Expected |
|---|---|
| Actual | 18,000 |
| Committed | 40,000 |
| Remaining | 42,000 |
| Used | 58 % |
| Printing line | 90 % → warning alert |

## Attribution (Example 6, DEMO-LINEAR, order value, collapse repeats on)

| Campaign | Attributed | Spend | ROI | ROAS |
|---|---|---|---|---|
| DEMO-CMP-FEST | 85,500 | 18,000 | 375.0 % | 4.75 |
| DEMO-CMP-FAIR | 85,500 | 0 | n/a | n/a |

## Dashboard and Analytics (Example 6, this month)

| Figure | Expected |
|---|---|
| Booked order value | 3,29,400 (2 orders) |
| Invoiced value before GST | 3,29,400 |
| Cash collected | 83,160 |
| Quoted value | 8,39,400 + any Example 5 quotations |
| Acceptance rate | 100 % |
| Funnel (3 manual enquiries) | received 3 · qualified 3 · quoted 3 · accepted 2 · ordered 2 · invoiced 2 |
| Bookings by rep | Ravi 1,71,000 · Priya 1,58,400 · ✓ reconciled |

## Import and API (Example 7)

| Check | Expected |
|---|---|
| Enquiry import, first validate | 5 valid, 0 errors |
| Same file again | 5 refused as duplicates |
| API POST first call | 201 created |
| Same call again | Same enquiry, no duplicate |
| Older `sourceUpdatedAt` | STALE_IGNORED |
| POST without the write scope | 403 |
