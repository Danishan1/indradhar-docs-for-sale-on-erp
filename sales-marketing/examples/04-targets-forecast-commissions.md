# Example 4 — Targets, forecast and commissions

[← Examples](README.md) · Guides: [06](../06-targets-territories-performance.md), [07](../07-forecasting.md), [08](../08-channels-commissions-incentives.md) · Next: [Example 5](05-marketing.md)

## 1. Targets for this month

**Sales & Marketing → Sales Targets → New target** as Meera. Metric **Booked order value**, period **this month**:

| Scope | Subject | Target |
|---|---|---|
| Rep | Ravi | ₹3,00,000 |
| Rep | Priya | ₹2,50,000 |
| Team | Meera (Ravi + Priya + Meera) | ₹6,00,000 |
| Company | — | ₹10,00,000 |

Submit each one, and approve as Kavya. Until it is approved, a target shows **Not approved yet**.

**Try:** create a second Rep target for Ravi, same metric and month. It is refused as a duplicate.

## 2. Team performance

**Sales & Marketing → Team Performance**, metric *Booked order value*, this month:

| Row | Target | Actual | Gap | Attainment |
|---|---|---|---|---|
| Ravi | 3,00,000 | **1,71,000** | 1,29,000 | **57.0 %** |
| Priya | 2,50,000 | **1,58,400** | 91,600 | **63.4 %** |
| Team Meera | 6,00,000 | **3,29,400** | 2,70,600 | **54.9 %** |
| Company | 10,00,000 | **3,29,400** | 6,70,600 | **32.9 %** |

- Click Ravi's row: it lists exactly one order (₹1,71,000).
- Switch the metric to **Accepted quotation value**: Ravi ₹1,71,000, Priya ₹1,58,400. Quotation 3 is not accepted, so it isn't counted.
- **Try:** log in as Ravi. He sees himself, but not Priya or the company total.

## 3. Forecast

**Sales & Marketing → Forecast**, this month, pipeline-weighted method:

| Item | Value | Probability | Weighted |
|---|---|---|---|
| Quotation 3 (issued, valid-until this month) | ₹5,10,000 | 50 % | **₹2,55,000** |

| Figure | Expected |
|---|---|
| Actual booked so far | ₹3,29,400 |
| **Forecast** | **₹5,84,400** (3,29,400 + 2,55,000) |
| Company target | ₹10,00,000 |
| Still needed | ₹6,70,600 |
| Coverage | 2,55,000 ÷ 6,70,600 = **38 %** |

If you gave Quotation 3 a valid-until date in **next** month, it shows in next month's forecast instead.

Then:

1. **Save snapshot** with the note "DEMO baseline".
2. **Scenarios → New:** probability factor **60 %**. Quotation 3 becomes 30 % → weighted ₹1,53,000 → forecast **₹4,82,400**.

## 4. Commission plan for reps

**Commission Plans → New** as Meera:

| Field | Value |
|---|---|
| Code / name | `DEMO-REP-STD` / DEMO Standard rep commission |
| Payee type | Rep |
| Basis | **Invoiced value** |
| Method | Percent, **all-units** |
| Tiers | from ₹0 → **2 %**; from ₹1,50,000 → **3 %** |
| Effective from | 1st of this month |

1. Submit, and approve as Kavya.
2. **Assignments:** add **Ravi** and **Priya** from the 1st of this month.

## 5. Commission plan for the agent

| Field | Value |
|---|---|
| Code / name | `DEMO-AGENT` / DEMO Agent commission |
| Payee type | Sales agent |
| Basis | **Collected value** |
| Method | Percent, one tier from ₹0 → **5 %** |

Approve, and assign **DEMO Coastline Trade Agents**.

## 6. Incentive plan

**Incentive Plans → New:** metric *Booked order value*, period **Month**, tiers **50 % → ₹1,000** and **100 % → ₹5,000**, reps: all with an approved target. Approve it.

## 7. Statements

Statements can only be **submitted after the month ends**. During the month, **Calculate** gives a preview. Calculate this month:

| Payee | Lines | Expected |
|---|---|---|
| Ravi | Invoice ₹1,71,000 → above ₹1,50,000, so 3 % on all | **₹5,130.00** |
| Priya | Invoice ₹1,58,400 → 3 % on all | **₹4,752.00** |
| DEMO Coastline Trade Agents | Payment ₹83,160 allocated, minus its GST share → basis ₹79,200 × 5 % | **₹3,960.00** |

For comparison, a **progressive** plan would give Ravi 1,50,000 × 2 % + 21,000 × 3 % = **₹3,630.00**. Change a draft copy of the plan to see it.

**After the month ends:**

1. Calculate. Ravi's statement also gets the **incentive line ₹1,000**, because his 57 % attainment reached the 50 % tier. Priya also reaches the 50 % tier (63.4 %).
2. Add an **adjustment** of +₹500 to Ravi, reason "DEMO trade-fair support".
3. Submit, then approve as Kavya.
4. Neha finds the **Payment Requests** (type *Sales commission*) in **Accounts → Payment Requests**, approves and pays them. The statements then show **Paid**.

**Try:** cancel Ravi's invoice after his statement is approved. The next month's statement gets a **reversal line of −₹5,130**.

## Check

- [ ] Attainment: Ravi 57.0 %, Priya 63.4 %, team 54.9 %.
- [ ] Forecast ₹5,84,400 (if Quotation 3 is valid until this month).
- [ ] Commission preview: Ravi ₹5,130, Priya ₹4,752, agent ₹3,960.
