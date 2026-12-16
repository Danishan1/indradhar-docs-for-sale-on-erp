# Example 3 — From enquiry to Sales Order

[← Examples](README.md) · Guides: [03 Enquiries](../03-enquiries.md), [04 Quotations & orders](../04-quotations-and-orders.md) · Next: [Example 4](04-targets-forecast-commissions.md)

Three deals:

- **Deal 1** is quoted and won with no approval.
- **Deal 2** needs approval for its discount, then is won through an agent.
- **Deal 3** needs approval for its size and stays open (it feeds the forecast).

## 1. Three enquiries

**Sales & Marketing → Enquiries → New**:

| | Enquiry 1 | Enquiry 2 | Enquiry 3 |
|---|---|---|---|
| Create as | Ravi | Priya | Ravi |
| Customer | DEMO-C003 Meadow Lane | DEMO-C002 Coral Bay | DEMO-C004 Urban Loom |
| Date / source | today / Email | today / Phone | today / Trade show |
| Subject | `DEMO Polo tees for winter range` | `DEMO Polos for store uniforms` | `DEMO Linen shirts — summer drop` |
| Owner | Ravi | Priya | Ravi |
| Priority / next follow-up | High / today + 3 | Normal / today + 5 | Normal / **yesterday*** |
| Requested item | DEMO-ST01, Navy, 600 pcs, target ₹290 | DEMO-ST01, White, 600 pcs, target ₹270 | DEMO-ST02, Olive, 1000 pcs, target ₹500 |
| Channel & agent | DEMO-DOM, — | DEMO-AGT, **DEMO Coastline Trade Agents** | DEMO-DOM, — |

\* A follow-up date in the past makes Enquiry 3 show as **overdue**. Check the Overdue filter and the dashboard queue.

On each enquiry:

1. Add a **Call** note (for example "Buyer confirmed quantities").
2. Move the stage to **Under review**, then **Qualified**.

**Try:** move Enquiry 1 to **Won** by hand. It isn't offered, because Won is set by the system on conversion.

## 2. Quotation 1 — within limits, issued directly (Ravi)

On Enquiry 1, click **Create quotation**. The customer, owner and line are pre-filled. Set:

- Line: DEMO-ST01, **600 PCS**. The price fills in automatically as **₹285.00** ("List ₹295 · 500+ · rules −₹10"). Discount 0 %, GST **5 %**.
- **Freight ₹2,000** with GST **18 %**.
- Valid until: today + 15.

Expected totals (same state, so CGST + SGST):

| | ₹ |
|---|---|
| Taxable (600 × 285) | 1,71,000.00 |
| GST 5 % on goods (CGST 4,275 + SGST 4,275) | 8,550.00 |
| Freight | 2,000.00 |
| GST 18 % on freight (CGST 180 + SGST 180) | 360.00 |
| **Grand total** | **1,81,910.00** |

No approval is needed (discount 0 %, total under ₹5,00,000).

1. **Issue** it. Enquiry 1 moves to **Quoted**.
2. Download the **PDF**.
3. **Mark as sent** (to the buyer, by e-mail, today).
4. **Record acceptance:** today, method *Purchase order*, customer reference **`DEMO-ML-PO-7781`**.

## 3. Quotation 2 — discount needs approval (Priya, approved by Kavya)

On Enquiry 2, click **Create quotation**. Change the line to **50 DZN** of DEMO-ST01. The price fills in as **₹3,600.00 per DZN** from the customer list. Set **discount 12 %** and GST 5 %.

Expected totals (other state, so IGST):

| | ₹ |
|---|---|
| Gross (50 × 3,600) | 1,80,000.00 |
| Discount 12 % | − 21,600.00 |
| Taxable | 1,58,400.00 |
| IGST 5 % | 7,920.00 |
| **Grand total** | **1,66,320.00** |

The page says it **needs approval**: "line discount 12 % is above 10 %".

1. Priya clicks **Submit for approval**.
2. Kavya gets a notification, opens the quotation and clicks **Approve**. **Try:** Priya can't approve it herself.
3. Priya **issues** it, then **records acceptance** with customer reference **`DEMO-CB-PO-0042`**.

## 4. Quotation 3 — total needs approval, stays open (Ravi)

On Enquiry 3, click **Create quotation**. Line DEMO-ST02, **1000 PCS**. Price **₹510.00** (300+ break). GST 5 %.

| | ₹ |
|---|---|
| Taxable (1000 × 510) | 5,10,000.00 |
| IGST 5 % | 25,500.00 |
| **Grand total** | **5,35,500.00** → above ₹5,00,000, so it needs approval |

1. Submit, and approve as Kavya.
2. **Issue** with valid-until **within this month** (so it lands in this month's forecast).
3. Leave it **issued**: no decision yet.

**Try the override:** before submitting, change the price to ₹495 with the reason "Match competitor". The line becomes an *override* and adds the approval reason "below the list price ₹510". Then click **Use list price** to go back.

## 5. Convert the two accepted quotations

### Quotation 1 → Sales Order (Ravi)

Click **Convert to Sales Order**. The form shows one line of **600 pieces at ₹285.00**, PO `DEMO-ML-PO-7781`. Enter the split:

| Colour | S | M | L | XL | Total |
|---|---|---|---|---|---|
| DEMO Navy | 100 | 200 | 200 | 100 | **600** |

**Try:** enter 590 in total. It is refused ("must add up to 600").

Save. Expected:

- order value **₹1,71,000.00**, status **Draft**;
- the quotation is **Converted** and Enquiry 1 is **Won**;
- the order page shows "From quotation QUO-… revision 1".

### Quotation 2 → Sales Order (Priya)

Convert. One line of **600 pieces at ₹264.00** (1,58,400 ÷ 600). Split: DEMO White, M **300**, L **300**. Expected order value **₹1,58,400.00**.

### Confirm both orders

Open each Sales Order and **Confirm** it. Only confirmed orders count as **booked**.

## 6. Check the sales credit

On each order, the **Sales credit** panel should show:

| Order | Rep | Territory | Set by |
|---|---|---|---|
| From Quotation 1 | Ravi | DEMO-SOUTH | Quotation owner |
| From Quotation 2 | Priya | DEMO-WEST | Quotation owner |

The Quotation 2 order also carries channel **DEMO-AGT** and agent **DEMO Coastline Trade Agents**, copied from the quotation.

## 7. Invoice and collect (Neha, in Accounts)

1. Create and **post** a Sales Invoice for each of the two orders, through the normal Accounts flow, with GST 5 %. Expected invoice subtotals (before GST): **₹1,71,000** and **₹1,58,400**.
2. Record a **customer payment** from DEMO Coral Bay of **₹83,160** (half of a ₹1,66,320 invoice total) and **allocate** it to that invoice.

These feed the dashboard (invoiced, cash), the funnel (invoiced) and commissions (Example 4).

## Check

- [ ] Enquiries 1 and 2 are **Won**; Enquiry 3 is **Quoted** and shows **overdue**.
- [ ] Quotation 1 is Converted (₹1,81,910 total); Quotation 2 is Converted (₹1,66,320); Quotation 3 is Issued (₹5,35,500).
- [ ] Two confirmed orders: ₹1,71,000 (Ravi) and ₹1,58,400 (Priya).
