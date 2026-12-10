# Factory-to-Customer Shipping Route Efficiency — Nassau Candy Distributor

An end-to-end logistics analysis of how efficiently Nassau Candy's five factories serve customers across the US and Canada. It finds slow routes and geographic bottlenecks, compares ship modes, and simulates how re-assigning production could cut shipping distance.

Deliverables: a reproducible Python pipeline, an analysis notebook, a research report, and an interactive Streamlit dashboard.

## Project links

| Item | Link |
|---|---|
| **Live dashboard (Streamlit)** | https://35bdebymwtbq5kjk9zesbz.streamlit.app/ |
| **Project walkthrough video** | https://drive.google.com/file/d/1og_QNLTi5H1CygkQcOHQyvnocCCZMcBQ/view?usp=drive_link |
| **Research report (PDF)** | [Research report](https://github.com/Omkarrathod173/nassau-candy-shipping-route-efficiency/blob/main/reports/Nassau_Candy_Route_Efficiency_Research_Report.pdf) |
| **Executive summary (PDF)** | [Executive summary](https://github.com/Omkarrathod173/nassau-candy-shipping-route-efficiency/blob/main/reports/Nassau_Candy_Route_Efficiency_Executive_Summary.pdf) |
| **Analysis notebook** | [01_shipping_route_efficiency_analysis.ipynb](https://github.com/Omkarrathod173/nassau-candy-shipping-route-efficiency/blob/main/notebooks/01_shipping_route_efficiency_analysis.ipynb) |

## Headline result

Routing each chocolate order to the nearer of two chocolate plants cuts chocolate shipping distance by **49%** (unit-miles). Service also worsened sharply in 2025, with the SLA breach rate rising from 7.4% to 18.7%.

## Business problem

Nassau Candy makes 15 products in 5 factories and ships them by 4 ship modes to customers in 4 regions. Management had no route-level view of logistics performance. This project answers:

- Which factory → customer routes are fast and reliable, and which are not?
- Where are the geographic bottlenecks?
- How do ship modes compare on speed and reliability?
- Is the factory network well placed relative to where customers are?

## Key findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | Order-processing delays are not explained by distance. | Spearman ρ = 0.007 (p = 0.50) between distance and mode-adjusted lead time. Lead time here is order → dispatch, not transit. |
| 2 | Service deteriorated sharply in 2025. | SLA breach rate rose from **7.4% (2024) to 18.7% (2025)**, inside every ship mode, with the mode mix held constant. |
| 3 | Ship mode sets the speed. | Same Day 0.4 d, First 2.5 d, Second 3.6 d, Standard 5.3 d. Standard Class is 60% of volume and has the highest breach rate (17.1%). |
| 4 | Premium service is unreliable. | 14.6% of First Class shipments miss their 3-day benchmark. |
| 5 | Clear geographic bottlenecks. | Minnesota, Missouri, Utah, Oklahoma, Indiana, Washington, and Illinois are significantly slower than average (95% CI above zero). |
| 6 | The factory network is "crossed." | Lot's O' Nuts (Arizona) handles 56% of shipments but ships the furthest (1,333 mi average), largely to the East Coast. Wicked Choccy's (Georgia) ships heavily to the West Coast. |
| 7 | Large distance savings are available. | Nearest-plant routing for chocolate cuts unit-miles by 49%. Adding Secret Factory (Illinois) raises this to 56%. |
| 8 | The raw ship dates are shifted. | Raw ship-minus-order gaps are 904–1,642 days. Corrected before analysis (see Data). **All lead times depend on this correction.** |

**Best routes:** short regional lanes, such as Wicked Choccy's → Wisconsin, Ohio, North Carolina, and Georgia, and Lot's O' Nuts → Texas.
**Worst routes:** Wicked Choccy's → Washington and Minnesota (36% breach rate), and Lot's O' Nuts → Connecticut, New Jersey, and Missouri.

## Recommendations

1. **Investigate the 2025 dispatch slowdown** (staffing, carrier pick-up windows, cut-off times) and add fulfilment capacity.
2. **Dual-source Wonka Bars** from the Arizona and Georgia plants using nearest-plant routing. This gives a 49% reduction in chocolate unit-miles before capacity and cost checks.
3. **Protect First Class** with a dedicated pick lane or an earlier cut-off.
4. **Review bottleneck states** (MN, MO, UT, OK, IN, WA, IL).
5. **Fix the date-shift defect** in the order/ship-date export, and start capturing freight cost and delivery date.

## Dashboard

Run `streamlit run app.py`. Seven tabs share one set of sidebar filters: order-date range, region, state/province, ship mode, factory, delay definition, and minimum route volume.

| Tab | What it shows |
|-----|---------------|
| Overview | Headline KPIs, monthly delay trend and volume, factory summary |
| Route Efficiency | Top and bottom 10 routes, sortable scorecard with CSV export |
| Geographic Map | US map of delay rate, lead time, excess days, volume, and distance; factory locations; bottleneck states |
| Ship Modes | Lead time vs benchmark, delay rate, distributions, mode × region heatmap |
| Route Drill-Down | Per-route KPIs, monthly trend, ship-mode mix, order-level timeline, CSV export |
| Sourcing Scenarios | Nearest-plant simulation and single-factory relocation check for each product |
| Data & Method | Evidence for the date-shift correction and all KPI definitions |

| Overview | Route efficiency |
|---|---|
| ![Overview](docs/screenshots/01_overview.png) | ![Route efficiency](docs/screenshots/02_route_efficiency.png) |
| **Ship modes** | **Route drill-down** |
| ![Ship modes](docs/screenshots/03_ship_modes.png) | ![Drill-down](docs/screenshots/04_route_drilldown.png) |

## Data

**Source:** `data/raw/Nassau_Candy_Distributor.csv`, containing 10,194 order lines across 18 fields (January 2024 – December 2025).

| Check | Result | Action |
|-------|--------|--------|
| Missing values / duplicates | 0 / 0 | None needed |
| Sales − Cost = Gross Profit | Holds on every row | Financials trusted |
| 4-digit US ZIP codes | 449 rows (leading zero lost) | Padded to 5 digits |
| Product → factory mapping | 15 of 15 products | Factory and coordinates joined |
| Geocoding | 100% (ZIP or city centroid) | Haversine distance computed |
| Ship date − order date | 904–1,642 days | Date-shift corrected |

![Lead-time decomposition](reports/figures/fig01_lead_time_decomposition.png)

The raw gaps fall into three narrow bands starting at 904, 1,269, and 1,634 days, exactly 365 days apart. Within each band, the leftover days follow the ship-mode order. This pattern suggests a whole-year shift in the export, so the correction is:

```python
lead_time_days = (raw_gap_days - 904) % 365      # src/data_prep.py
```

The raw value is kept as `raw_lead_time_days` for transparency. This correction is an inference from the data pattern, not something the data owner has confirmed.

## Method

| KPI | Definition |
|-----|------------|
| Shipping lead time | Processing days from order to dispatch, with the date shift removed |
| Delay frequency | Share of shipments above the benchmark for their ship mode: Same Day ≤ 1 d, First ≤ 3 d, Second ≤ 5 d, Standard ≤ 6 d (roughly each mode's 75th percentile) |
| Excess days | Lead time minus the network average for the same ship mode, so routes compare fairly despite mode mix |
| Route Efficiency Score | 0–100, higher is better. 50% excess days, 30% delay frequency, 20% distance, each percentile-ranked across routes with at least 30 shipments |
| Distance | Great-circle (haversine) miles from factory to customer |

Statistics: Kruskal–Wallis tests on excess days by region, factory, and state; 95% confidence intervals per state; Spearman correlation between distance and excess days; unit-weighted distance simulations for production re-assignment.

## Assumptions

- **Date-shift correction:** The 365-day band structure strongly suggests an export shift, but the exact offset is an assumption. A different offset would change absolute lead times. Relative comparisons between routes and ship modes would be mostly unaffected.
- **Benchmarks are internal, not contractual.** About a quarter of shipments exceed them by construction. Read delay rates as relative performance. The 2024 → 2025 change is meaningful because the thresholds stay fixed across both years.
- **Lead time excludes transit.** "Distance does not drive delay" applies to processing time only.
- **Score weights (50/30/20)** are a judgement call. The dashboard exposes the underlying KPIs so the ranking can be re-weighted.

## Repository structure

```
nassau-candy-shipping-route-efficiency/
├── app.py                         # Streamlit dashboard
├── requirements.txt
├── src/
│   ├── config.py                  # factories, product→factory map, benchmarks
│   ├── data_prep.py               # cleaning, geocoding, distance, date correction
│   └── metrics.py                 # KPI, score, bottleneck, and scenario functions
├── data/
│   ├── raw/                       # original CSV, unchanged
│   ├── processed/                 # shipments_clean.csv
│   └── reference/                 # factories, product map, benchmarks
├── notebooks/
│   └── 01_shipping_route_efficiency_analysis.ipynb
├── reports/
│   ├── Nassau_Candy_Route_Efficiency_Research_Report.pdf
│   ├── Nassau_Candy_Route_Efficiency_Executive_Summary.pdf
│   ├── build_report.py            # regenerates both PDFs
│   └── figures/
└── docs/screenshots/
```

The notebook, the PDFs, and the dashboard all import the same `src/` functions, so each number is defined once.

## How to run

```bash
git clone https://github.com/Omkarrathod173/nassau-candy-shipping-route-efficiency.git
cd nassau-candy-shipping-route-efficiency
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python -m src.data_prep            # 1. rebuild data/processed/shipments_clean.csv
streamlit run app.py               # 2. launch dashboard at http://localhost:8501
python -m reports.build_report     # 3. optional: regenerate the PDF reports
```

Follow the analysis step by step in `notebooks/01_shipping_route_efficiency_analysis.ipynb`.

## Limitations

- Lead time is order → dispatch. There is no delivery date, so transit time cannot be measured.
- The date-shift correction is inferred and not confirmed by the data owner.
- Benchmarks are percentile-based internal targets, not contract SLAs.
- Distances are straight-line. Road miles are longer but rank routes the same way.
- Freight cost is not in the data, so savings are in unit-miles, not dollars.
- Factory capacity is not modelled in the sourcing scenarios.
- The Sugar and Other divisions are small (350 shipments in total), so their route results are indicative only.

---
**Author:** Omkar Banoth · Data Analyst Intern · [GitHub](https://github.com/Omkarrathod173)
