# Logistics Freight Analytics

End-to-end Python and Pandas audit of carrier cost variance, transit duration, and master-data governance, culminating in a BI-ready scorecard export (`outputs/carrier_scorecard.csv`).
## Dashboard Preview

![Power BI Carrier Scorecard](dashboard/powerbi_carrier_scorecard.png)

- Packaged Tableau workbook (`.hyper` extract): [dashboard/freight_carrier_scorecard.twbx](dashboard/freight_carrier_scorecard.twbx)
- Unpackaged Tableau workbook: [dashboard/freight_carrier_scorecard.twb](dashboard/freight_carrier_scorecard.twb)

## Project Structure

- `notebooks/01_data_cleaning.ipynb` — Carrier name normalization and shipment record cleaning.
- `notebooks/02_freight_analytics.ipynb` — KPI aggregations, mode-mismatch audit, scorecard polish, and round-trip CSV checks.
- `outputs/carrier_scorecard.csv` — Flattened, deduplicated carrier scorecard ready for Power BI / Tableau.

## Carrier Scorecard Summary

- **Total Shipments:** 15
- **Total Cost Variance:** $1,211.50
- **Flagged Rows:** 8

## Key Findings

- **Cumulative vs. per-shipment exposure:** Maersk drives the highest total cost variance ($530.50) and transit load (68 days), while Royal Air Maroc Cargo posts the highest median/mean overrun per shipment ($165.00).
- **Billing stability:** CMA CGM shows $0.00 variance across all 3 shipments; Turkish Cargo records the lowest average percentage drift (0.54%) due to negative variances on select legs.

## Data Governance Caveat

This scorecard summarizes **15 shipments across 5 carriers**. Lane-level rollups in the current sample are single-row (`count = 1`) and should not be generalized as route benchmarks. In addition, **8 of 15 rows** (40.0%–66.7% per carrier) carry `mode_mismatch_flag == True`; because clean rows account for 67.7% of total cost variance ($820.25), mode mismatches appear primarily to reflect carrier-master mapping gaps rather than systemic billing inflation. Re-verify scorecards after dimension-table cleanup.