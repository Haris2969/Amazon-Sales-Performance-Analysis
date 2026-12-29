# Amazon Sales & Product Performance Analysis — Interactive Dashboard

**Your Mentor: Haris Ali Paracha — Business Analyst | Data Analyst, Founder, H. Consultation**

![Dashboard screenshot](dashboard-screenshot.png)

## Honest labelling

This is an **interactive web recreation of my Power BI portfolio project, built from the project's verified results**. It is portfolio work, not client work.

- Original project: https://github.com/Haris2969/Amazon-Sales-Performance-Analysis
- Portfolio: https://haris2969.github.io/haris-ali-paracha-portfolio/
- The original repo contains only the PBIX, screenshots and documentation — **no raw data**. This dashboard is therefore built **only from the verified aggregates** in that project's README. No figures were invented, and no full daily series was fabricated (the trend chart plots only the verified labelled points and range band).
- The original README itself flags that **KPI definitions, units and currency need verification**. Sales are shown as **120.30K exactly as reported in the original dashboard**, labelled "sales (as reported in original dashboard)" — no ₹/$ symbol is presented as fact.

## What it shows

Amazon fashion sales across Indian states/cities, **31 Mar – 29 Jun 2022 (91 days)**, in four tabs — Overview, Geography, Products, Data Quality — recreating the spirit of the original 4-page Power BI report (Overview, Product, Product View, Product Tooltip; Power BI / DAX / Power Query).

### KPI table (verified aggregates only)

| KPI | Value | Note |
|---|---|---|
| Period | 31 Mar – 29 Jun 2022 | 91 days; first day 161 and last day 649 are partial days |
| Total sales (unfiltered) | 120.30K | As reported; currency/units unverified |
| Average daily sales | ~1,320 | |
| Peak daily sales | 1,947 | Early May 2022 |
| Daily low after peak | 1,016 | ~48% fall within two weeks of the peak |
| Late May–June daily range | 1,000–1,480 | Generally; highest labelled June day ~16% below highest labelled April day |
| Seller count | 19.25K | **Definition unverified** — shown as reported |
| Order statuses | 13 | Incl. 6 failure/return statuses (Cancelled, Lost in Transit, Damaged, Returned named) |
| Top state | Maharashtra ~21K | 17.5% of sales |
| Second state | Karnataka ~16K | 13.3% of sales |
| State concentration | Top 3 ~40%, top 5 ~57% | |
| Top cities | Bengaluru ~11K, Hyderabad ~9K, Mumbai ~7K, Chennai ~6K, New Delhi ~6K | Top 5 cities ~32%; Kerala & Andhra Pradesh have no city in the top 12 |
| Top product | BODYCARE Boxer for Boys Pack of 2 — 55 units, ~31K sales | Apr 22 units, May 14 (−36%), Jun 19 |
| Comparison product | Ties Necktie and Pocket Square Set — 3 units, ~5K sales | |

Derived figures on the page (e.g. sales per unit, Bengaluru's share of Karnataka) are computed from these rounded aggregates and labelled as derived/approximate.

## Key insights

1. **A sharp May peak, then a step down** — 1,947 → 1,016 (−48%) within two weeks, then a lower 1,000–1,480 plateau; June never recovered April's level.
2. **High geographic concentration** — top 3 states ~40%, top 5 states ~57%, top 5 cities ~32%. Two states (Maharashtra + Karnataka) alone are ~31%.
3. **One SKU carries ~26% of sales** — the BODYCARE boxer pack (~31K of 120.30K) is a concentration risk; its May unit dip (22 → 14) ran against the overall early-May peak and deserves a stock/listing check.
4. **White space to investigate** — Kerala and Andhra Pradesh have no top-12 city.

## Data quality & next steps (caveats)

Known issues from the original project's own review, kept visible on the dashboard's Data Quality tab:

- Returned/Review measures inconsistent → reconcile to one status definition before quoting any return rate (none is claimed here).
- Missing units/currency → confirm source currency and label every sales figure.
- Undefined seller count (19.25K) → define it or remove the card.
- Duplicate sales cards → keep one; use the space for orders or return rate.
- Partial first/last days (161 / 649) → exclude or flag in daily measures.
- Month sorting → sort by month number, not alphabetically.
- Inconsistent city casing → standardise in Power Query before modelling.
- No raw data in the repo → publish the cleaned dataset (or a sample) alongside the PBIX so figures can be re-derived.

## Files

- `amazon-sales-dashboard.html` — single self-contained file (inline CSS/JS, no CDN, hand-rolled SVG charts), mobile-responsive.
- `dashboard-screenshot.png` — desktop screenshot.
- `README.md` — this case study.

## Connect

- YouTube: [@HConsultationData](https://www.youtube.com/@HConsultationData)
- Facebook: [@HConsultationData](https://www.facebook.com/HConsultationData/)
- LinkedIn: [haris-ali-paracha](https://www.linkedin.com/in/haris-ali-paracha) · Company: [h-consultation-data](https://www.linkedin.com/company/h-consultation-data/)
- GitHub: [Haris2969](https://github.com/Haris2969)
- Fiverr: [harisparacha1](https://www.fiverr.com/harisparacha1)
