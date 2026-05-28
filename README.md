[README-soi.md](https://github.com/user-attachments/files/28328007/README-soi.md)
# IRS SOI Tax Data Explorer

An interactive dashboard analyzing 2021 IRS Statistics of Income (SOI) data across 160.8 million individual tax returns — visualizing income concentration, effective tax rates, and deduction patterns by AGI bracket.

**[Live Demo](https://jchung0621.github.io/irs-soi-explorer/irs-soi-explorer.html)**

---

## Overview

The IRS publishes aggregate Statistics of Income data annually through Publication 1304, covering every individual Form 1040 filed. This dashboard transforms those raw tables into an interactive four-tab explorer that reveals structural patterns in how Americans earn, deduct, and pay taxes.

## Dashboard Tabs

**Overview**
- Total returns filed, AGI, and tax revenue by income group
- Dual-axis chart comparing headcount vs. total income by bracket

**Income Distribution**
- AGI concentration: share of filers vs. share of total income
- Wage & salary income vs. capital gains by bracket — showing how income *type* shifts at higher income levels

**Tax Burden**
- Effective federal income tax rates across all AGI brackets
- Share of total federal tax paid by each income group

**Deductions**
- Average SALT, charitable, and mortgage interest deductions by bracket
- Visual evidence of the $10,000 SALT cap from the 2017 Tax Cuts and Jobs Act binding at the $200k+ income level

## Key Findings

- The top 0.5% of filers (over $1M AGI) hold **17.3% of all reported income** — a 34× multiple relative to their headcount
- Capital gains displace wages as the primary income source above $500k, taxed at preferential 15–20% rates vs. ordinary rates up to 37% — directly explaining the flattening of the effective rate curve at high incomes
- The SALT deduction plateaus at exactly $10,000 for all brackets above $200k, a direct fingerprint of the TCJA cap
- Charitable deductions jump from $14,800 average at the $200k–$500k level to $190,400 for filers over $1M — reflecting both greater capacity and strategic use of donor-advised funds

## Data Sources

| Table | Description |
|-------|-------------|
| IRS SOI Table 1.1 | Selected income items by AGI size |
| IRS SOI Table 1.4 | Sources of income and adjustments by AGI |
| IRS SOI Table 2.1 | Itemized deductions by type and AGI |
| IRS SOI Table 3.2 | Effective tax rates by AGI and marital status |

All data publicly available at [irs.gov/statistics](https://www.irs.gov/statistics/soi-tax-stats-individual-statistical-tables-by-size-of-adjusted-gross-income) — Tax Year 2021, IRS Rev. Proc. Publication 1304.

## Tech Stack

- Vanilla JavaScript — zero frameworks, zero dependencies
- Chart.js 4.4 for all data visualizations
- Single self-contained HTML file — no build step, no server needed

## Usage

Open `irs-soi-explorer.html` in any browser. No installation required.

---

Built by Jason Chung · UCLA Statistics & Data Science
