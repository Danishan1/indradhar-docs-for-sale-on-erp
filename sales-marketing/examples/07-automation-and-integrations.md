# Example 7 — Import, bulk jobs, workflows and the API

[← Examples](README.md) · Guides: [03](../03-enquiries.md) §5, [16](../16-bulk-jobs-and-import.md), [17](../17-workflows.md), [18](../18-integrations.md)

## 1. Import enquiries

**Enquiries → Import** with [`data/demo-enquiries-import.csv`](data/demo-enquiries-import.csv). Five rows, owner blank (= you).

| Row | Party | Item | Qty |
|---|---|---|---|
| 1 | DEMO-C001 Northwind (customer) | DEMO-ST01 Navy/White, size DEMO-M | 3000 |
| 2 | DEMO-C004 Urban Loom (customer) | DEMO-ST02 Olive, DEMO-L | 800 |
| 3 | DEMO Sunrise Kidswear (**prospect**) | Free text "DEMO Kids stretch chino" | 1500 |
| 4 | DEMO Lakeside Outfitters (**prospect**, Urgent) | DEMO-ST01 White, DEMO-L | 1200 |
| 5 | DEMO-C003 Meadow Lane (customer) | DEMO-ST03 Navy, DEMO-XL | 400 |

1. **Validate** → **5 valid, 0 errors**. If you test in a month other than November 2026, change the dates first.
2. **Import** → 5 enquiries created.
3. **Validate the same file again** → all 5 rows refused as **duplicates**.
4. **Try an error:** change row 1's customer code to `DEMO-C999`. That row fails with "not found" and the others are unaffected.

## 2. Bulk actions

On the Enquiries list, filter on subject `DEMO` and tick the 5 imported enquiries. **Bulk actions → Assign owner → Priya.**

1. **Dry run first** → 5 *would succeed*.
2. **Run for real** → all five owned by Priya, and she is notified once per enquiry.
3. **Bulk actions → Export → Excel** → download it from **Bulk Jobs** (kept 7 days).
4. **Save as a schedule:** weekly export of enquiries with subject `DEMO`, Friday 17:00. You'll find it in **Bulk Jobs → Schedules**.

On the Quotations list, run **Check drafts** on all drafts. Each one says *ready to issue (₹…)* or *needs approval: …*. Nothing is changed.

## 3. Workflows

**Sales & Marketing → Workflows** as Meera:

1. Open **Enquiry → approved quotation**. Set the first reminder to **1 day** and escalation to Meera, then **Save** and **Switch on**. Meera becomes the run-as user.
2. Open the imported enquiry **DEMO Lakeside Outfitters** and move it to **Under review → Qualified**.
3. Within a minute, **Running & history** shows a new run. The owner (Priya) has a CRM task "Prepare a quotation" in **CRM → My Tasks**.
4. Create and submit a quotation for it. The run moves to "following approval" and the approver gets a reminder.
5. Issue it. The run **completes** (outcome *Quoted*) and the task is closed.

Also switch on **Budget exception**. The Printing-line alert from Example 5 creates a review task for Arjun.

## 4. API: read campaigns and send in an enquiry

**Integrations → API keys → Create**, as admin:

- name `DEMO website`;
- scopes **sm.campaigns:read**, **sm.enquiries:read**, **sm.enquiries:write**;
- expiry next month.

Copy the key; it is shown once.

Read campaigns (replace `https://your-erp.example.com` and the key):

```bash
curl https://your-erp.example.com/api/v1/integrations/sales-marketing/campaigns \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Expected: a JSON list including `DEMO-CMP-FEST` and `DEMO-CMP-FAIR`.

Send in an enquiry from a "website":

```bash
curl -X POST https://your-erp.example.com/api/v1/integrations/sales-marketing/enquiries \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: demo-web-1001-v1" \
  -d '{
    "system": "demo-website",
    "externalId": "1001",
    "sourceUpdatedAt": "2026-11-07T09:30:00Z",
    "enquiry": {
      "subject": "DEMO Website enquiry — polo tees",
      "prospect": { "name": "DEMO Hilltop Apparel", "email": "hilltop.demo@example.com" },
      "lines": [{ "styleName": "Polo tee", "quantity": 500, "targetUnitPrice": 310 }]
    }
  }'
```

- First call → **201**, a new `ENQ-` enquiry for prospect *DEMO Hilltop Apparel*.
- Send exactly the same call again → the same enquiry, with no duplicate.
- Send it with `"subject": "DEMO Website enquiry — polo tees (updated)"` and a **later** `sourceUpdatedAt` → **200 UPDATED**.
- Send it with an **earlier** `sourceUpdatedAt` → **STALE_IGNORED**.
- **Try a conflict:** in the ERP, change that enquiry's subject by hand. Then send another update with a newer `sourceUpdatedAt`. It appears under **Integrations → Sync conflicts**. Choose **Keep** to keep the ERP value.
- Remove the `sm.enquiries:write` scope by revoking and creating a key without it: the POST now returns **403**.

**Outgoing webhook (optional):** use a free request-inspector URL that you control.

1. **Outgoing webhooks → Create** with event *quotation accepted*, then **Test**.
2. Accept a quotation. A signed POST arrives, carrying a minimal payload with record IDs.

## 5. Clean up (optional)

- Pause the bulk and analytics schedules, and switch off the demo workflows.
- Revoke the demo API key and delete the webhook.
- Deactivate the DEMO price lists, discount rules and promotion; archive the DEMO segments; cancel or complete the DEMO campaigns.
- Posted invoices, payments and approved versions stay in the history. That's why a test system is recommended.
