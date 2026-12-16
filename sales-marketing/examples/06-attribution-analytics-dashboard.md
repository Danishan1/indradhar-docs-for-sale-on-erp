# Example 6 — Attribution, Analytics and the dashboard

[← Examples](README.md) · Guides: [14](../14-attribution-and-roi.md), [15](../15-analytics-and-reports.md), [01](../01-getting-started.md) · Next: [Example 7](07-automation-and-integrations.md)

## 1. An attribution model

**Attribution & ROI → Models → New** as Arjun:

| Field | Value |
|---|---|
| Code / name | `DEMO-LINEAR` / DEMO Linear 90 days |
| Model | **Linear** |
| Window | **90 days** |
| Touch types | Campaign response, Message sent / delivered |
| Conversions | All four |
| Collapse repeats | **On** (one touch per campaign and touch type) |

Submit, and approve as Kavya. Then **Make default** and **Recalculate**.

## 2. Reading the result

**Attribution & ROI**, model DEMO-LINEAR, revenue basis **Order value**, period **this month**.

The Meadow Lane order (₹1,71,000) was touched by two campaigns:

- DEMO-CMP-FAIR through Enquiry 1;
- DEMO-CMP-FEST through Quotation 1 and the order, collapsed to one touch.

Linear shares it 50 / 50:

| Campaign | Credited orders | Attributed revenue | Actual spend | ROI (revenue-based) | ROAS |
|---|---|---|---|---|---|
| DEMO-CMP-FEST | 0.5 | **₹85,500** | ₹18,000 | **375.0 %** = (85,500 − 18,000) ÷ 18,000 | **4.75** |
| DEMO-CMP-FAIR | 0.5 | **₹85,500** | ₹0 | **n/a** (no spend linked) | n/a |

- Click DEMO-CMP-FEST to see the conversion, its 50 % share and the ordered list of touches.
- **Try:** create version 2 of the model with **First touch**, approve it and recalculate. All ₹1,71,000 now goes to DEMO-CMP-FAIR.
- **Try:** turn **Collapse repeats off** (new version). FEST has 2 touches and FAIR 1, so FEST gets ⅔ = ₹1,14,000 and FAIR ⅓ = ₹57,000.
- **Committed** spend (the ₹40,000 PO) is **not** spend for ROI; it is shown separately.

If the page says **Out of date**, click **Recalculate**.

## 3. Analytics

**Sales & Marketing → Analytics** as Meera.

### Dashboards

**Executive**, period *This month*: booked **₹3,29,400**, invoiced **₹3,29,400** (before GST), cash **₹83,160**, quoted **₹8,39,400** (1,71,000 + 1,58,400 + 5,10,000, plus any quotations from Example 5).

### Report builder: bookings by rep

1. Data **Booked Sales Orders**, metric **Booked order value** and **Booked orders**, group by **Sales rep**, period **This month**, compare **Previous period**. Run.

   | Rep | Booked order value | Orders |
   |---|---|---|
   | Ravi | 1,71,000 | 1 |
   | Priya | 1,58,400 | 1 |
   | **Total** | **3,29,400** | **2** |

   Below the result: **"✓ Total checked against sales_orders"**.
2. Click **Records** on Ravi's row. The one order is listed, with a link.
3. **Funnel:** data *Enquiry funnel*, all stage metrics, no grouping, this month. Expected for the three manual enquiries: received **3**, qualified **3**, quoted **3**, accepted **2**, ordered **2**, invoiced **2**. Enquiries imported in Example 7 or dated this month add to *received*.

### Save, share and schedule

1. **Save report:** name `DEMO Weekly bookings by rep`, period **This month** (relative), shared with **chosen people**: Ravi, Priya. Recipients: Meera, Ravi. Format Excel.
2. Open it as **Ravi**. Without *view all* he sees **only his own row** (₹1,71,000). Sharing never widens access.
3. As Meera, click **Send now**. Under **Deliveries**, Meera and Ravi each have a file. Ravi's copy has only his row.
4. **Add schedule:** weekly, Monday 08:15.
5. **Try:** remove Ravi's Analytics access and click Send now again. Ravi is **skipped**, with the reason, in Meera's delivery log.

## 4. The dashboard

**Sales & Marketing → Dashboard**, *This month*, as Meera:

| Tile | Expected |
|---|---|
| Booked order value | ₹3,29,400 |
| Invoiced value (before GST) | ₹3,29,400 |
| Cash collected | ₹83,160 |
| Quoted value | ₹8,39,400 (+ Example 5 quotations) |
| Quotation acceptance rate | 100 % (2 accepted of 2 decided) |
| Attributed revenue | ₹1,71,000 (both campaigns) |

In **Needs your attention**, you should see at least:

- **Overdue enquiry follow-ups** (Enquiry 3);
- **Open campaign budget alerts** (the Printing line).

**Team & targets:**

- top reps: Ravi, Priya;
- targets: Ravi 57 %, Priya 63.4 %, team 54.9 %, company 32.9 %, lowest first.

**Try:**

- Log in as **Ravi**. His tiles show only his own business.
- Log in as a user **without Accounts access**. The invoiced and cash tiles say *Not available to you*, not ₹0.

## Check

- [ ] DEMO-CMP-FEST attributed ₹85,500, ROI 375.0 %, ROAS 4.75.
- [ ] Bookings by rep totals ₹3,29,400 with the ✓ check.
- [ ] The dashboard queue shows the overdue enquiry and the budget alert.
