# FMCG Sales, Inventory & Pricing Analysis

A data-driven business analysis project focused on understanding sales performance, demand patterns, promotion effectiveness, pricing behavior, and inventory risk across an FMCG portfolio.

## Overview

This project analyzes a multi-dimensional FMCG sales dataset spanning January 2022 to December 2024. The analysis is designed to answer business-critical questions such as:

- Is demand truly growing or is growth being masked by portfolio expansion?
- Which products and categories drive the largest share of revenue?
- Are promotions generating real volume lift or simply shifting demand timing?
- Are stockouts causing lost revenue?
- Is there evidence of overstock or inefficient inventory allocation?
- Which channels and regions are performing similarly or differently?

The work combines exploratory data analysis, statistical testing, feature engineering, and Power BI-ready data exports to support both analytical and executive decision-making.

## Business Context

The dataset reflects a daily SKU × date × channel × region sales and inventory feed for FMCG products, representing a realistic commercial planning and replenishment scenario. The business challenge is to separate genuine demand change from portfolio growth effects, identify operational risks, and highlight opportunities for merchandising, promotion, and inventory optimization.

## Dataset

- File: `data/fmcg dataset.xlsx`
- Granularity: SKU × Date × Channel × Region
- Records: 190,757
- Time span: Jan 2022 – Dec 2024
- Dimensions include:
  - `date`
  - `sku`
  - `brand`
  - `segment`
  - `category`
  - `channel`
  - `region`
  - `pack_type`
- Core measures include:
  - `price_unit`
  - `promotion_flag`
  - `delivery_days`
  - `stock_available`
  - `delivered_qty`
  - `units_sold`
  - `revenue`

## Objectives

1. Validate the dataset grain and quality.
2. Understand overall sales and demand trends.
3. Measure the effect of promotions and pricing.
4. Quantify stockout risk and revenue leakage.
5. Identify top-performing SKUs and categories.
6. Detect seasonality and product lifecycle patterns.
7. Export clean star-schema tables for dashboard reporting in Power BI.

## Project Structure

```text
11fmcg_analysis/
├── FMCG_Analysis.ipynb         # Main exploratory analysis notebook
├── data/
│   └── fmcg dataset.xlsx       # Source dataset
├── outputs/
│   ├── fact_sales.csv          # Fact table export
│   ├── dim_product.csv         # Product dimension
│   ├── dim_date.csv            # Date dimension
│   ├── dim_channel.csv         # Channel dimension
│   ├── dim_region.csv          # Region dimension
│   └── sku_performance_summary.csv
├── README.md                   # Project documentation
└── .gitignore                  # Optional project hygiene file if added later
```

## Analysis Highlights

### 1. Demand Softening Was Masked by Portfolio Growth

A key finding of the analysis is that raw revenue totals do not tell the whole story. As new SKUs were launched over time, the portfolio increased in size, which inflated total sales. Once normalized on a like-for-like basis (units per active row / active SKU-day), demand intensity declined from 2023 to 2024.

This indicates a broad-based softening in demand that would likely be missed by a simple revenue-only review.

### 2. Promotions Generated Real Volume Lift

Promoted records showed a statistically significant increase in volume compared with non-promoted records. Importantly, the analysis suggests that promotional lift was driven primarily by volume growth rather than discount-driven price differences.

### 3. Stockouts Cause Direct Revenue Loss

The analysis shows a near-perfect relationship between zero-stock rows and zero sales. This makes stockouts a tangible operational issue with measurable financial impact. The project estimates revenue loss from stockouts and identifies SKUs with the highest stockout risk.

### 4. SKU-Level Inventory Planning Matters More Than Channel-Level Rebalancing

The dataset shows relatively balanced performance across channels and regions. The more actionable opportunities lie in SKU-level inventory optimization and replenishment planning rather than broad regional or channel redistribution.

### 5. Price Was Not a Strong Business Lever in This Dataset

Price showed little meaningful correlation with volume, and promotional variation did not indicate strong pricing strategy effects. This is treated as a data limitation and indicates that, in this dataset, pricing is not currently a reliable predictor of demand.

## Methodology

The project follows a structured analytics workflow:

1. Data validation and grain confirmation
2. Data quality checks and cleaning
3. Feature engineering for lifecycle and performance indicators
4. Descriptive analysis across time, category, channel, and region
5. Statistical testing for business significance
6. Inventory and promotion diagnostics
7. Power BI-ready star schema export

Key analytical techniques used:

- Pandas for data cleaning and transformation
- NumPy for numerical logic and engineered features
- Matplotlib and Seaborn for data visualization
- SciPy statistical testing
- Correlation and variance analysis
- Product and inventory performance segmentation

## Key Files

### Notebook

- `FMCG_Analysis.ipynb` — complete exploratory analysis and model-building workflow

### Exported Outputs

- `outputs/fact_sales.csv` — fact table containing sales and operational measures
- `outputs/dim_product.csv` — product dimension
- `outputs/dim_date.csv` — calendar/date dimension
- `outputs/dim_channel.csv` — channel dimension
- `outputs/dim_region.csv` — region dimension
- `outputs/sku_performance_summary.csv` — aggregated SKU performance metrics

## Technical Setup

### Prerequisites

- Python 3.9+
- Jupyter Notebook or VS Code with Jupyter support
- Required packages:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scipy
  - openpyxl (for Excel ingestion)

### Installation

```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl
```

### Running the Notebook

```bash
jupyter notebook FMCG_Analysis.ipynb
```

Or open the notebook in VS Code and run the cells sequentially.

## Business Recommendations from the Analysis

- Prioritize replenishment for high-risk SKUs with elevated stockout rates.
- Use units sold per active SKU as a KPI to track true demand trends.
- Validate promotion impact with controlled experiments before scaling spend.
- Build inventory planning around seasonal demand cycles.
- Focus SKU-level planning rather than broad channel or regional reallocation.
- Collect more external demand drivers to investigate the 2024 demand softening.

## Strengths of the Project

- Strong business framing and analytical storytelling
- Clear identification of data quality and caveats
- Use of normalized metrics to control for portfolio growth
- Statistical validation of key business hypotheses
- Ready-to-use output tables for Power BI

## Limitations

- The dataset does not include external market drivers such as macroeconomic indicators, marketing spend, or competitor pricing.
- Price variation appears noisy and may not reflect real commercial pricing strategy.
- Promotions are observed as correlated business activity rather than a controlled experiment.

## Conclusion

This project demonstrates a professional analytics workflow for commercial decision support in FMCG. It goes beyond surface-level reporting by combining business context, statistical analysis, operational diagnostics, and data export design for decision-makers and dashboarding tools.

## Author

This portfolio project was developed as a business-focused data analysis and data science exercise aimed at translating raw operational data into actionable strategic and operational insights.
