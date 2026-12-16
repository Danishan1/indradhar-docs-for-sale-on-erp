# Worked examples with demo data

[← Back to the user guide](../README.md)

This folder holds **demo data you can enter** while reading the user guide, so you can try every feature and check your results against the expected figures. The examples follow one story from start to finish, so later examples use records made in earlier ones. Work through them **in order**.

> **Use a test or training system, not your live company.** Many records (posted invoices, approved versions, history) can't be deleted afterwards. Everything in the demo starts with `DEMO`, so it is easy to recognise and to filter out if it ever lands somewhere it shouldn't. All companies, people, e-mails (`@example.com`) and GSTINs in the demo are made up.

## The story

**Your company** is a garment maker in **Bengaluru (Karnataka)** that sells polos, shirts and chinos to retailers in India and abroad. In the demo:

- **Ravi** and **Priya** are sales reps who both report to **Meera**, the sales manager.
- **Kavya** approves quotations, prices, targets and campaigns.
- **Arjun** runs marketing.
- **Neha** is in Accounts.

Over one month, the team will:

1. set up prices, territories and targets;
2. turn three buyer enquiries into quotations;
3. win two of them and convert them to Sales Orders;
4. invoice those orders and collect a payment;
5. pay commission on them;
6. run a festive campaign with a budget and a promotion;
7. measure which campaigns earned the business;
8. watch it all on the dashboard and in Analytics.

## The people (create these users first)

Create them in **Administration → Users** with e-mails you control, or `…@example.com` if your system doesn't send mail. Then set the CRM reporting lines: Ravi → Meera and Priya → Meera.

| Person | Role | Does in the demo |
|---|---|---|
| **Meera (DEMO)** — sales manager | Management | Targets, territories, team views, commission plans |
| **Ravi (DEMO)** — sales rep | Merchandiser | Enquiries and quotations for South India |
| **Priya (DEMO)** — sales rep | Merchandiser | Enquiries and quotations for West India |
| **Kavya (DEMO)** — approver | Management | Approves everything the others prepare |
| **Arjun (DEMO)** — marketing | Merchandiser + marketing modules | Campaigns, segments, content, promotions |
| **Neha (DEMO)** — accounts | Accounts manager | Invoices, payments, expenses, commission payout |

You can also do everything as one Super Admin, but then you won't see the "approver must be someone else" rule in action. A Super Admin is allowed to approve their own work.

## The examples

| # | Example | Uses guide | Time |
|---|---|---|---|
| 1 | [Demo master data](01-demo-master-data.md): customers, colours, sizes, styles, agent (CSV files in [`data/`](data/)) | [02](../02-setup-and-settings.md) | 15 min |
| 2 | [Sales setup and pricing](02-sales-setup-and-pricing.md): settings, channels, territories, price lists, discount rules | [02](../02-setup-and-settings.md), [05](../05-pricing-and-discounts.md), [06](../06-targets-territories-performance.md) | 30 min |
| 3 | [Enquiry to Sales Order](03-enquiry-to-order.md): three enquiries, three quotations, approval, acceptance, conversion | [03](../03-enquiries.md), [04](../04-quotations-and-orders.md) | 45 min |
| 4 | [Targets, forecast and commissions](04-targets-forecast-commissions.md) | [06](../06-targets-territories-performance.md), [07](../07-forecasting.md), [08](../08-channels-commissions-incentives.md) | 40 min |
| 5 | [Marketing](05-marketing.md): campaign, budget, segment, content, test message, promotion | [09](../09-campaigns-and-budgets.md)–[13](../13-promotions.md) | 60 min |
| 6 | [Attribution, analytics and the dashboard](06-attribution-analytics-dashboard.md) | [14](../14-attribution-and-roi.md), [15](../15-analytics-and-reports.md), [01](../01-getting-started.md) | 30 min |
| 7 | [Automation and integrations](07-automation-and-integrations.md): enquiry import, bulk jobs, workflows, API | [16](../16-bulk-jobs-and-import.md)–[18](../18-integrations.md) | 40 min |
| — | [Expected results checklist](expected-results.md): every figure you should see, on one page | | |

## Demo data files (`data/`)

| File | Import it in | Rows |
|---|---|---|
| [`demo-customers.csv`](data/demo-customers.csv) | Administration → Bulk import → Customer | 4 |
| [`demo-colors.csv`](data/demo-colors.csv) | Administration → Bulk import → Color | 3 |
| [`demo-sizes.csv`](data/demo-sizes.csv) | Administration → Bulk import → Size | 4 |
| [`demo-styles.csv`](data/demo-styles.csv) | Administration → Bulk import → Product | 3 |
| [`demo-style-variants.csv`](data/demo-style-variants.csv) | Administration → Bulk import → Product variant | 18 |
| [`demo-sales-agents.csv`](data/demo-sales-agents.csv) | Administration → Bulk import → Sales agent | 1 |
| [`demo-enquiries-import.csv`](data/demo-enquiries-import.csv) | Sales & Marketing → Enquiries → Import | 5 |

All seven files were checked by running them through the ERP's own import on a test database: every row imported without errors.

## About dates and amounts

- The examples say **"today"**, **"today + 14"** and so on. Use real dates from the month you are testing in, so the figures land in **This month** on the dashboard.
- The enquiry import file uses dates in **November 2026**. If you test in another month, change the date columns first (keep the `YYYY-MM-DD` format).
- Amounts are in ₹. GST examples assume your company's GSTIN starts with **29** (Karnataka). If it doesn't, CGST + SGST and IGST simply swap places; **the totals stay the same**.
