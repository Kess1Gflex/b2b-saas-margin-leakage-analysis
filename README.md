# Margin Leakage Analysis: Finding and Fixing Discount-Driven Profit Loss

A sales operations analysis of **2,500 B2B software deals** designed to identify where discount-driven margin leakage occurs, which sales representatives are responsible, and how much profit a targeted discount-cap policy could recover.

The project combines a Google Sheets financial model with a four-page interactive Power BI dashboard to investigate pricing behaviour, identify the root cause of profit loss, and simulate alternative discount policies.

## Project Deliverables

- **[Google Sheets Model](https://docs.google.com/spreadsheets/d/1A_ZGvrQZ8tUCv2smoLl0nm-bSV7d4l0YW6487r0_qJ0/edit?usp=sharing)** – Deal-level calculations, pivot tables, root-cause analysis and churn-adjusted policy simulator.
- **[Power BI Dashboard (.PBIX)](./Margin_Leakage.pbix)** – Downloadable interactive dashboard for Power BI Desktop users.
- **[Dashboard Screenshots](#dashboard-tour)** – Preview of all four dashboard pages directly in this repository.

**Raw data:** The original uncleaned dataset is available in [`BA_Margin_Project/`](./BA_Margin_Project/) for anyone interested in auditing the starting point.

---

## Executive Summary

| Category | Finding |
|---|---|
| **Problem** | Discounts cost the business **$4.94M** on $32.6M of list-price revenue, reducing blended profit margin to 69.3%. |
| **Root Cause** | Junior sales representatives offer significantly higher discounts, averaging **28.11%**, compared with approximately 9% for Account Executives and Senior representatives. |
| **Financial Impact** | Junior representatives account for **$2.92M (59%)** of total discount leakage. |
| **Customer Segment** | Discounting is consistent across Enterprise, Mid-Market and SMB customers, averaging between 15.19% and 15.26%. |
| **Product Exposure** | Enterprise Core ($1.97M) and Pro Analytics ($1.38M) account for approximately two-thirds of total leakage. |
| **Recommendation** | Introduce a **15% discount cap for Junior representatives only**, phased in from 20%. |
| **Projected Gain** | **+$812,975 over 18 months**, equivalent to approximately $541,983 annualised. |
| **Risk Threshold** | The policy remains profitable until churn on capped deals reaches approximately 18–19%. The model assumes 10%. |

**Key takeaway:** Discount-driven margin leakage is primarily a sales-representative pricing behaviour issue rather than a customer-segment issue. A targeted discount policy could recover substantial profit without unnecessarily restricting experienced sales representatives.

---

## Business Problem

Revenue appeared healthy, but profit margins were lower than expected.

The analysis investigates three business questions:

1. Is discounting responsible for the margin reduction, and where is the leakage concentrated?
2. Which representatives, products, regions and customer segments contribute most to the problem?
3. Would introducing a discount cap recover profit after accounting for potential customer churn?

The objective is to move beyond identifying the problem and quantify the financial value of a potential solution.

## Dataset Overview

The analysis uses a synthetic dataset modelled on a B2B SaaS sales organisation.

| Dataset Attribute | Description |
|---|---|
| Analysis Period | January 2025 – June 2026 |
| Total Deals | 2,500 |
| Sales Representatives | 15 |
| Representative Tiers | Junior, Account Executive, Senior |
| Customers | 400 |
| Customer Segments | Enterprise, Mid-Market, SMB |
| Products | 5 |
| Regions | North America, EMEA, APAC, LATAM |

### Workbook Structure

| Worksheet | Description |
|---|---|
| `Fact_Deals` | Deal-level transactional records containing close date, customer, representative, product, seats and discount percentage. |
| `Dim_Reps` | Representative information, including sales tier and region. |
| `Dim_Products` | Product information, including list price and delivery costs. |
| `Dim_Customers` | Customer information and segmentation. |
| `Modeled_Deals` | Calculated revenue, net revenue, costs, profit and simulated policy outcomes. |
| `1_Root_Cause_Analysis` | Pivot tables and charts analysing margin leakage across different business dimensions. |
| `2_Discount_Simulator` | Discount-cap controls, churn assumptions, scenario comparisons and sensitivity analysis. |

---

## Methodology

### 1. Data Modelling and Financial Calculations

Each transaction was modelled to calculate its financial performance.

The following calculations were applied:

- **Revenue** = Seats × List Price
- **Net Revenue** = Revenue × (1 − Discount %)
- **Total Cost** = Seats × Delivery Cost + One-Time Onboarding Cost
- **Net Profit** = Net Revenue − Total Cost
- **Profit Margin** = Net Profit / Net Revenue

### 2. Exploratory Data Analysis and Root-Cause Investigation

Pivot tables and comparative analysis were used to investigate discounting and profitability across:

- Sales representative tiers.
- Individual sales representatives.
- Customer segments.
- Geographical regions.
- Product categories.

The objective was to determine whether margin leakage was driven by customer characteristics, product pricing, geographical differences or representative behaviour.

### 3. Discount Policy Simulation

A scenario-based financial model was developed to evaluate the impact of introducing discount caps.

The model:

- Identifies deals exceeding the selected discount cap.
- Recalculates their selling price at the cap.
- Applies an expected churn rate to affected deals.
- Assumes churned deals lose their full modelled profit.
- Compares current profit against simulated profit.
- Evaluates alternative discount caps and churn assumptions through a sensitivity matrix.

### 4. Power BI Dashboard Development

The transactional and dimension tables were loaded into Power BI and structured using a star-schema data model with a dedicated date table.

DAX measures were created for:

- Revenue
- Net Revenue
- Discount Leakage
- Net Profit
- Profit Margin %
- Average Discount %
- Simulated Net Profit
- Profit Gain
- Affected Deals

Interactive what-if parameters, slicers, drill-down functionality and a decomposition tree were implemented to support business investigation and decision-making.

---

## Dashboard Tour

The Power BI dashboard consists of four interactive pages.

### Page 1: Executive Summary

![Executive Summary](./images/01_executive_summary.png)

Provides a high-level overview of business performance through:

- Total Revenue.
- Net Revenue.
- Net Profit.
- Profit Margin.
- Discount Leakage.
- Average Discount by Representative Tier.
- Revenue and Profit Margin Trends.

Interactive slicers allow users to explore performance by year, representative tier, region and customer segment.

### Page 2: Root Cause Analysis

![Root Cause Analysis](./images/02_root_cause.png)

Investigates the distribution of discount-driven profit leakage.

Key visualisations include:

- Discount Percentage vs Profit Margin by Sales Representative.
- Discount Leakage by Product and Representative Tier.
- Leakage and Margin Comparison Across Tiers.

This page highlights the concentration of high discounting among Junior representatives.

### Page 3: Discount Policy Simulation

![Discount Policy Simulation](./images/03_policy_simulation.png)

An interactive scenario-testing page designed to evaluate the financial impact of alternative discount policies.

Features include:

- Adjustable discount-cap slider.
- All Representatives vs Junior Only policy scope.
- Current vs Simulated Net Profit.
- Projected Profit Gain.
- Affected Deals.
- Profit Gain by Representative Tier.
- Automatically generated scenario takeaways.

### Page 4: Deal-Level Investigation

![Deal-Level Investigation](./images/04_deal_level.png)

Provides transaction-level investigation and auditability.

Features include:

- Interactive decomposition tree.
- Drill-down by representative tier, region, representative, product and customer segment.
- Deal-level audit table.
- Revenue, discount percentage, net profit and profit margin.

This page allows users to investigate the individual transactions contributing to the overall margin leakage.

---

## Key Findings

### 1. Junior Representatives Drive the Largest Share of Leakage

| Representative Tier | Average Discount | Profit Margin |
|---|---:|---:|
| Junior | 28.11% | 63.21% |
| Account Executive | 9.06% | 71.67% |
| Senior | 8.74% | 71.28% |

Junior representatives discount significantly more than their experienced counterparts.

The resulting margin gap is approximately 8.5 percentage points.

Despite having the same average deal size of 2.4 seats, Junior representatives generate **$2.92M of the $4.94M total discount leakage**.

### 2. Customer Segment Is Not the Primary Driver

Average discounting is remarkably consistent across customer segments.

| Customer Segment | Average Discount |
|---|---:|
| Enterprise | 15.26% |
| Mid-Market | 15.22% |
| SMB | 15.19% |

Profit margins remain closely grouped between 68.77% and 69.69%.

This suggests that customer segment alone does not explain the observed margin leakage.

### 3. The Problem Is Consistent Across Regions

Junior representative discounting remains high across the regions where Junior representatives operate.

| Region | Junior Average Discount |
|---|---:|
| EMEA | 27.18% |
| LATAM | 29.16% |
| North America | 29.83% |

There are no Junior representatives in APAC.

EMEA carries the largest dollar exposure, with 493 Junior deals and $4.42M in net revenue.

### 4. The Highest-Discounting Representatives Are All Junior

The five highest-discounting representatives have average discounts ranging from 20.76% to 30.20%.

All five belong to the Junior tier.

There is an 11.3-percentage-point difference between the highest-discounting Junior representative and the highest-discounting Account Executive.

This reinforces the finding that the problem is concentrated within the Junior representative tier.

### 5. Two Products Account for Most of the Leakage

| Product | Discount Leakage |
|---|---:|
| Enterprise Core | $1.97M |
| Pro Analytics | $1.38M |

Together, these products account for approximately two-thirds of total discount leakage.

They should therefore receive additional attention when implementing discount approval controls.

---

## Discount Policy Simulation

The recommended scenario evaluates a 15% discount cap applied exclusively to Junior representatives, with an assumed 10% churn rate on affected deals.

### Scenario Comparison

| Scenario | Net Profit Gain (18 Months) | Annualised Gain |
|---|---:|---:|
| 15% Cap – All Representatives | +$661,859 | +$441,239 |
| **15% Cap – Junior Only** | **+$812,975** | **+$541,983** |

The Junior-only policy produces a higher modelled profit gain because it avoids unnecessary churn exposure among Account Executives and Senior representatives whose existing discounting is already relatively controlled.

Under the all-representative scenario:

- 993 deals are affected.
- This represents 39.7% of all deals.
- Average discount falls from 15.2% to 10.7%.
- Churn-related profit losses reduce the potential benefit.

### Sensitivity Analysis

The following table evaluates the impact of different discount caps and churn assumptions under an all-representative policy.

| Discount Cap / Churn | 0% Churn | 10% Churn | 20% Churn |
|---|---:|---:|---:|
| 10% Cap | +$2,303,940 | +$1,053,039 | -$197,862 |
| 15% Cap | +$1,447,440 | +$661,859 | -$123,722 |
| 20% Cap | +$907,152 | +$438,520 | -$30,112 |

At a 15% cap, the break-even churn threshold is approximately 18–19%.

Beyond this point, the financial losses associated with churn outweigh the profit recovered through discount reduction.

---

## Business Recommendations

Based on the findings, the following actions are recommended:

**1. Introduce a 15% Discount Cap for Junior Representatives**

Apply targeted discount controls to the representative tier responsible for the largest share of leakage.

**2. Implement a Phased Rollout**

Begin with a 20% cap before gradually reducing it to 15%, allowing the organisation to monitor customer responses and retention.

**3. Introduce Discount Approval Workflows**

Require management approval for exceptions and provide pricing and value-selling training to Junior representatives.

**4. Prioritise High-Leakage Products**

Focus additional pricing controls on Enterprise Core and Pro Analytics deals.

**5. Monitor Churn and Profitability Monthly**

Track churn among affected deals against the modelled 18–19% break-even threshold.

---

## Assumptions and Limitations

- The dataset is **synthetic** and designed to demonstrate analytical methods rather than represent the actual performance of a company.
- Churn is modelled using a single assumed percentage applied uniformly to affected deals.
- Real-world churn would likely vary by customer segment, product, deal size and customer relationship.
- A churned deal is assumed to lose 100% of its modelled profit.
- Annualised projections scale the 18-month results to 12 months and assume consistent performance.
- The model does not account for price elasticity, upselling opportunities or customer lifetime value.

These assumptions should be revisited using actual business data before implementing any real pricing policy.

---

## Tools and Technologies

| Tool | Application |
|---|---|
| Google Sheets / Excel | Financial modelling, formulas, pivot tables, charts and scenario analysis. |
| Power BI Desktop | Interactive dashboard development, data modelling and business intelligence reporting. |
| DAX | Financial measures, profit calculations and interactive scenario analysis. |
| Power Query | Data preparation and transformation. |

---

## Repository Structure

```text
Data_Portfolio/
│
├── README.md
│
├── Margin_Leakage.pbix
│
├── BA_Margin_Project/
│   └── Raw source data
│
└── images/
    ├── 01_executive_summary.png
    ├── 02_root_cause.png
    ├── 03_policy_simulation.png
    └── 04_deal_level.png
```

---

## Author

**Blessing Ogburogho**  
Business & Data Analyst

[LinkedIn](https://www.linkedin.com/in/ogburogho-blessing-22376b23a/) | [GitHub Portfolio](https://github.com/Kess1Gflex/Data_Portfolio)

*Turning data into insights, insights into decisions, and decisions into measurable business value.*
