# Example 5 — Marketing: campaign, budget, audience, content, message, promotion

[← Examples](README.md) · Guides: [09](../09-campaigns-and-budgets.md), [10](../10-audience-segments.md), [11](../11-content-library.md), [12](../12-sending-campaign-messages.md), [13](../13-promotions.md) · Next: [Example 6](06-attribution-analytics-dashboard.md)

## 1. Two campaigns

**Sales & Marketing → Campaigns → New** as Arjun:

| Field | Campaign A | Campaign B |
|---|---|---|
| Code | `DEMO-CMP-FEST` | `DEMO-CMP-FAIR` |
| Name | DEMO Festive retail push | DEMO Bengaluru trade fair |
| Type / objective | Email / Orders | Trade show / Leads |
| Owner / channel | Arjun / DEMO-DOM | Arjun / DEMO-DOM |
| Planned dates | 1st of this month → end of next month | 1st → 5th of this month |
| Planned budget | **₹1,00,000** | ₹25,000 |
| Success metrics | Enquiries 10; Booked order value ₹10,00,000 | Leads 30 (manual: booth visitors 200) |

1. **Submit** both, and approve as Kavya.
2. **Activate** them. Activating doesn't send anything.
3. **Try:** on the approved Campaign A, change the planned budget to ₹1,20,000. It becomes a **new revision** waiting for approval, and the approved ₹1,00,000 stays in force until Kavya approves it. Reject it for this demo.

## 2. Tag the deals with campaigns

These tags drive the attribution in Example 6.

| Record | Campaign |
|---|---|
| Enquiry 1 (Meadow Lane) | **DEMO-CMP-FAIR** (the buyer was met at the fair) |
| Quotation 1 and its Sales Order | **DEMO-CMP-FEST** (the festive offer closed the deal). The order has a Campaign panel, and changing it there needs a reason |

Leave Enquiry 2 / Quotation 2 without a campaign.

On Campaign A, the metrics now show **booked order value ₹1,71,000** (1 order). On Campaign B, **enquiries 1**.

## 3. Budget, spend and alerts (Campaign A)

**Campaign Budgets → DEMO-CMP-FEST → Budget lines:**

| Line | Spend category | Amount |
|---|---|---|
| Email & digital | Digital | ₹30,000 |
| Trade samples | Samples | ₹50,000 |
| Printing | Printing | ₹20,000 |

**Try:** add a 4th line of ₹5,000. It is refused, because the lines can't exceed the approved ₹1,00,000.

Link the spend (Neha creates the records in Accounts / Purchase; Arjun links them on the Budget panel):

| Record | Amount (before GST) | Status | Line |
|---|---|---|---|
| Expense "DEMO festive flyers" | ₹18,000 | Approved, dated this month | Printing |
| Purchase order "DEMO sample garments" | ₹40,000 | Approved, not invoiced | Trade samples |

Expected:

| Measure | Campaign | Printing line |
|---|---|---|
| Approved / limit | 1,00,000 | 20,000 |
| Actual | **18,000** | 18,000 |
| Committed | **40,000** | — |
| Remaining | **42,000** | 2,000 |
| Used % | **58 %** | **90 %** → **warning alert** (≥ 80 %) |

The warning appears on the campaign, in **Needs your attention** on the dashboard, and starts the *Budget exception* workflow if it is switched on.

## 4. Audience segment

**Audience Segments → New** as Arjun:

- Code `DEMO-SEG-SOUTH`, name *DEMO South India customers*, source **ERP customers**, **Dynamic**.
- Rules (ALL): **Country** *is* `India` **and** **Sales territory** *is* `DEMO-SOUTH`.
- **Preview** → **2** (Meadow Lane, Urban Loom).
- Add a rule **Total booked order value (₹)** *at least* `100000` → preview **1** (Meadow Lane, ₹1,71,000).
- **Activate**, then **Evaluate** to take a snapshot. Mark it **Keep** with the label "DEMO festive audience".

Then, on Campaign A → **Audience**, add DEMO-SEG-SOUTH as **Include** and pin the snapshot.

For messages you need **CRM contacts**:

1. Create 2 CRM contacts with addresses **you own**, e.g. your own e-mail plus `+test1` / `+test2` variants.
2. Make a contacts segment `DEMO-SEG-TESTERS` with the rule *Email contains* `+test` and channel **Email**.
3. Record an **opt-out (email)** on one of them. Its preview shows that one as **ineligible: consent restricted**.

## 5. Content

**Content Library → Assets → Upload** any small JPG named `demo-festive-banner.jpg`, with tags `demo, festive`. **Submit for review**, and approve as Kavya.

Campaign A → **Content → New content from a template**:

- Pick an e-mail template from CRM → Templates. Create one first if there is none: subject `DEMO Festive offers from {{company.name}}` and a body that uses `{{contact.firstName}}`.
- Language **en-IN**.
- Attach the approved banner.
- Save, submit, and approve as Kavya.

## 6. Send a test message

You need an e-mail **Channel Connection**. As admin: **Channel Connections → Add → SMTP**, with your own mailbox details, then **Test**.

On Campaign A → **Channels & delivery**:

1. Add the SMTP connection with the campaign content.
2. **Send a test** to yourself. It arrives marked `[TEST]`.
3. **Check recipients** with the audience set to DEMO-SEG-TESTERS: **1 will receive, 1 skipped (consent)**.
4. Only if you want to: send now. The run page shows **Accepted** (SMTP has no delivery receipts) and the unsubscribe footer is in the mail. Click the unsubscribe link: the contact's consent becomes **Unsubscribed**, and the next run skips them.

## 7. Promotion

**Promotions → New** as Arjun:

| Field | Value |
|---|---|
| Code / name | `DEMO-FEST10` / DEMO Festive 10 % on linen |
| Applies | **With a code**: `FESTIVE10` |
| Discount | **10 %**, **Exclusive** |
| Styles | DEMO-ST02 |
| Campaign | DEMO-CMP-FEST |
| Valid | today → end of next month |
| Limits | total uses **5**, per customer **1** |

1. Submit, and approve as Kavya.
2. **Switch on** (needs approve, so Kavya does it). Status: **Running**.

**Use it:** create a quotation for **DEMO-C003 Meadow Lane**, line DEMO-ST02 **200 PCS**, and enter code `FESTIVE10`. Expected price:

- List ₹540 (below the 300 break).
- Exclusive discounts compete: the key-account ₹10 and FESTIVE10 10 % (₹54). The bigger one wins.
- **Net ₹486.00**, taxable **₹97,200**.

**Issue** it: the promotion shows **1 use reserved**.

**Try:** a second quotation for Meadow Lane with `FESTIVE10`. It is refused at issue, because the per-customer limit is 1. Cancel the first quotation: the use is **released**, and the second one can now be issued.

## Check

- [ ] Campaign A: actual ₹18,000, committed ₹40,000, used 58 %; a Printing-line warning alert.
- [ ] DEMO-SEG-SOUTH preview: 2 (1 with the order-value rule).
- [ ] FESTIVE10 prices DEMO-ST02 at ₹486.00 for Meadow Lane.
