# Margin Leakage Analysis: Finding and Fixing Discount-Driven Profit Loss

> A sales-ops analysis of 2,500 B2B software deals that isolates **where** margin is leaking, **who** is driving it, and **what a discount-cap policy would be worth**, including a churn-adjusted simulator.

**[View the live model in Google Sheets](https://docs.google.com/spreadsheets/d/1A_ZGvrQZ8tUCv2smoLl0nm-bSV7d4l0YW6487r0_qJ0/edit?usp=sharing)** (all formulas, pivots and the interactive simulator)

**Raw data:** the original uncleaned file is in [`/BA_Margin_Project`](./BA_Margin_Project) for anyone who wants to audit the starting point.

---

## TL;DR for managers

| | |
|---|---|
| **Problem** | Discounts cost the business **$4.94M** on $32.6M of list-price revenue, taking blended margin to 69.3%. |
| **Root cause** | The leak is **100% a rep-tier behaviour issue**. Junior reps discount **28.1%** on average vs **~9%** for Account Executives and Seniors, on the same average deal size (2.4 seats). |
| **Not the cause** | Customer segment. Average discount is flat across Enterprise, Mid-Market and SMB (15.2% to 15.3%). |
| **Recommendation** | A **15% discount cap for Junior reps only**, phased in from 20%. Modelled gain: **+$812,975 over 18 months (about +$542K annualised)**. |
| **Risk threshold** | The policy stays profitable until churn on capped deals reaches roughly **18 to 19%**. The model assumes 10%. |

---

## Business question

Revenue looked healthy, but margin was lower than the cost structure suggested. The questions:

1. Is discounting the cause, and if so, where is it concentrated (rep, tier, region, segment, product)?
2. Would a discount cap recover profit after accounting for customers who walk away?
3. Which version of the policy is worth rolling out?

## Dataset

Synthetic dataset modelled on a B2B SaaS sales team.

| Item | Detail |
|---|---|
| Period | Jan 2025 to Jun 2026 (18 months) |
| Deals | 2,500 |
| Reps | 15 across 3 tiers (Junior, Account Executive, Senior) |
| Customers | 400 across 3 segments (Enterprise, Mid-Market, SMB) |
| Products | 5 (Starter Seat, Growth Suite, Pro Analytics, Enterprise Core, AI Add-On Pack) |
| Regions | North America, EMEA, APAC, LATAM |

### Workbook structure

| Tab | Purpose |
|---|---|
| `Fact_Deals` | One row per deal: close date, customer, rep, product, seats, discount % |
| `Dim_Reps`, `Dim_Products`, `Dim_Customers` | Lookup tables (rep tier and region, list price and costs, customer segment) |
| `Modeled_Deals` | Deal-level calculations: revenue, net revenue, cost, net profit, and simulated values under the cap |
| `1_Root_Cause_Analysis` | Pivot tables and charts breaking margin down by tier, segment, region and rep |
| `2_Discount_Simulator` | Policy controls (cap %, expected churn %), scenario comparison and sensitivity matrix |

## Method

**1. Build the deal-level model.** For each deal:

- Revenue = seats x list price
- Net revenue = revenue x (1 - discount %)
- Total cost = seats x delivery cost + one-time onboarding cost
- Net profit = net revenue - total cost
- Profit margin = net profit / net revenue

**2. Isolate the driver.** Pivoted discount and margin by rep tier, customer segment, region and individual rep to test one explanation at a time, and ruled out the ones that didn't hold.

**3. Simulate the policy.** For every deal above the cap, re-price it at the cap, then apply the expected churn rate (a churned deal loses its full profit). Deals at or below the cap are unchanged. Controls for cap % and churn % drive the whole simulator, and a sensitivity matrix shows results across a range of both.

## Key findings

### 1. The leak sits in the Junior tier

| Rep tier | Avg discount | Profit margin |
|---|---|---|
| Junior | 28.11% | 63.21% |
| Account Executive | 9.06% | 71.67% |
| Senior | 8.74% | 71.28% |

An **8.5-point margin gap** with identical deal sizes means the cause is pricing behaviour, not larger or smaller orders.

### 2. It is not the customer segment

Avg discount: Enterprise 15.26%, Mid-Market 15.22%, SMB 15.19%. Margins stay tightly clustered between 68.77% and 69.69%.

### 3. It is a tier-wide enablement gap, not one office

Junior discounting is high everywhere Junior reps work: EMEA 27.18%, LATAM 29.16%, North America 29.83% (APAC has no Junior reps). EMEA carries the largest dollar exposure, with 493 Junior deals and $4.42M net revenue.

### 4. Every top discounter is Junior

The five highest-discounting reps (20.76% to 30.20%) are all Junior. There is an **11.3-point cliff** between them and the highest-discounting Account Executive (9.45%).

## Policy simulation (15% cap, 10% expected churn on capped deals)

| Scenario | Net profit gain (18 mo) | Annualised |
|---|---|---|
| **A. 15% cap, all reps** | +$661,859 | +$441,239 |
| **B. 15% cap, Junior reps only (recommended)** | **+$812,975** | **+$541,983** |

Scenario A caps 993 deals (39.7% of all deals) and lowers average discount from 15.2% to 10.7%. It gains less than B because it also costs Account Executives (-$96,000) and Seniors (-$55,116) in churn on deals they were already pricing sensibly.

### Sensitivity: net profit impact of an all-reps cap

| Cap \ Churn | 0% | 10% | 20% |
|---|---|---|---|
| 10% | +$2,303,940 | +$1,053,039 | -$197,862 |
| 15% | +$1,447,440 | +$661,859 | -$123,722 |
| 20% | +$907,152 | +$438,520 | -$30,112 |

**Break-even churn is roughly 18 to 19%** at a 15% cap. Beyond that, the cap destroys more profit than it recovers.

## Recommendation

1. **Cap discounts at 15% for Junior reps only.** It captures the full gain and avoids churn drag on tiers that are not the problem.
2. **Phase it in** (20% first, then 15%) to protect retention while the gap closes.
3. **Pair the cap with enablement**: approval workflow for exceptions and pricing/value-selling coaching for Junior reps.
4. **Monitor churn on capped deals monthly** against the ~18% break-even threshold.

## Assumptions and limitations

- Data is **synthetic**. Findings demonstrate method, not a real company's performance.
- Churn is a **single modelled rate** applied evenly to capped deals. Real churn would vary by customer, product and deal size.
- A churned deal is assumed to lose **100% of its profit**.
- Annualised figures scale the 18-month result to 12 months and assume consistent performance.
- No price elasticity, upsell or lifetime-value effects are modelled. A fuller version would add them.

## Tools

Google Sheets / Excel (pivot tables, formulas, charts, scenario controls).

## Repository contents

```text
.
├── README.md
├── BA_Margin_Project/        # raw, uncleaned source file
└── images/                   # dashboard & simulator screenshots
```

## Author

**Blessing Ogburogho** — Business & Data Analyst
