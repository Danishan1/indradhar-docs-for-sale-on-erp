# Example 2 — Sales setup and pricing

[← Examples](README.md) · Guides: [02](../02-setup-and-settings.md), [05](../05-pricing-and-discounts.md), [06](../06-targets-territories-performance.md) · Next: [Example 3](03-enquiry-to-order.md)

## 1. Settings

**Sales & Marketing → Settings** (as Meera or an admin):

| Setting | Demo value |
|---|---|
| Max line discount without approval | **10 %** |
| Max grand total without approval | **₹5,00,000** |
| Default validity | **15 days** |
| Default terms & conditions | `DEMO terms: prices ex-factory Bengaluru, 30 days credit, delivery as agreed.` |
| Max automatic discount per line | **15 %** |
| Forecast default probabilities | Approved 30 %, Issued 50 %, Accepted 90 % |
| Campaigns need approval | On |
| Budget warning | **80 %** |

## 2. Sales channels

**Sales & Marketing → Sales Channels → New**, three times:

| Code | Name | Manager |
|---|---|---|
| DEMO-DOM | DEMO Domestic wholesale | Meera |
| DEMO-EXP | DEMO Export buyers | Meera |
| DEMO-AGT | DEMO Through agents | Meera |

## 3. Territories

**Sales & Marketing → Territories → New**, as Meera:

| Code | Name | Reps (from today) | Customers |
|---|---|---|---|
| DEMO-SOUTH | DEMO South India | **Ravi (primary)** | DEMO-C003, DEMO-C004 |
| DEMO-WEST | DEMO West India | **Priya (primary)** | DEMO-C002 |
| DEMO-EXPORT | DEMO Export | Meera (primary) | DEMO-C001 |

**Try the rules:**

- Add Priya as a second *primary* rep on DEMO-SOUTH → refused, because one primary at a time is allowed.
- Add DEMO-C003 to DEMO-WEST → refused, because a customer already in a territory has to be **moved** instead.

## 4. Price lists

### Default list

**Price Lists → New:** code `DEMO-DEF`, name `DEMO Default prices`, kind **Default**, priority **10**.

Version 1, effective from **today**:

| Style | Unit | From qty | Unit price |
|---|---|---|---|
| DEMO-ST01 | PCS | 1 | ₹320 |
| DEMO-ST01 | PCS | 500 | ₹295 |
| DEMO-ST02 | PCS | 1 | ₹540 |
| DEMO-ST02 | PCS | 300 | ₹510 |
| DEMO-ST03 | PCS | 1 | ₹610 |

**Submit for approval** as Meera, then **Approve** as Kavya. If Meera tries to approve her own version, it is refused.

### Customer list

**Price Lists → New:** code `DEMO-CORAL`, name `DEMO Coral Bay contract`, kind **Customer** → DEMO-C002, priority **10**.

Version 1, from today:

| Style | Unit | From qty | Unit price |
|---|---|---|---|
| DEMO-ST01 | PCS | 1 | ₹300 |

Submit, and approve as Kavya.

## 5. Discount rules

**Discount Rules → New**, then submit, and approve as Kavya:

| Code | Name | Type | Value | Stacking | Conditions |
|---|---|---|---|---|---|
| DEMO-BULK5 | DEMO 5 % volume discount | % off | 5 | **Stackable** | Style DEMO-ST01, minimum quantity **1000** |
| DEMO-KEY10 | DEMO Key account ₹10 off | ₹ off per unit | 10 | **Exclusive** | Customer DEMO-C003 |

## 6. Check with the pricing preview

**Sales & Marketing → Pricing Preview.** Enter each case and compare:

| # | Customer | Style | Qty | Unit | Expected unit price | Why |
|---|---|---|---|---|---|---|
| a | DEMO-C003 Meadow Lane | DEMO-ST01 | 100 | PCS | **₹310.00** | Default list ₹320 (below 500), key-account rule −₹10 |
| b | DEMO-C003 Meadow Lane | DEMO-ST01 | 600 | PCS | **₹285.00** | Break 500+ → ₹295, then −₹10 |
| c | DEMO-C003 Meadow Lane | DEMO-ST01 | 1200 | PCS | **₹280.25** | ₹295. The stackable 5 % (₹14.75) beats the exclusive ₹10, so the bigger discount wins |
| d | DEMO-C002 Coral Bay | DEMO-ST01 | 50 | DZN | **₹3,600.00** per DZN | Customer list ₹300/PCS × 12. 600 pcs is below the 1000 needed for 5 % |
| e | (none — prospect) | DEMO-ST02 | 400 | PCS | **₹510.00** | Default list break 300+ |
| f | DEMO-C004 Urban Loom | DEMO-ST03 | 10 | PCS | **₹610.00** | Default list; no rule applies |

Each result also explains which lists and rules were skipped and why. Read them: that's how the engine reasons.

## 7. Try a scheduled price change (optional)

On `DEMO-DEF`, create **version 2** with DEMO-ST03 at ₹640, effective from **today + 30**, and approve it. In the preview, a date before today + 30 still gives ₹610; a date after it gives ₹640.

## Check

- [ ] Both price lists show **In force**; the two rules show **Active**.
- [ ] Preview cases a–f match the table.
