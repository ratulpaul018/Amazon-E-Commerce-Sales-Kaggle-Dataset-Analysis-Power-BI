# Amazon E-Commerce Sales Analysis & Power BI Dashboard

An end-to-end e-commerce sales analytics portfolio project based on the Amazon Sale Report dataset. The project combines exploratory data analysis in Python, data preparation and dimensional modeling, KPI validation, a six-page Power BI implementation blueprint, and an interactive browser-based dashboard.

> **Dataset included:** The source transaction file is provided at `data/Amazon Sale Report.csv`. The file is approximately 69 MB. Check the dataset's license and attribution requirements before publishing it publicly.

## Project at a glance

- **Business domain:** E-commerce / retail sales
- **Source period:** April–June 2022, as described in the implementation blueprint
- **Analysis tools:** Python, pandas, NumPy, Matplotlib, Seaborn
- **BI design:** Power BI star schema, DAX KPI definitions, six-page report blueprint
- **Interactive web report:** HTML, Tailwind CSS, Chart.js
- **Notebook environment:** Google Colab or local Jupyter

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── amazon_sales_analysis.ipynb
├── dashboard/
│   └── index.html
├── docs/
│   └── power_bi_sales_analytics_blueprint.pdf
└── data/
    ├── Amazon Sale Report.csv
    └── README.md
```

## Business questions

The analysis and dashboard are designed to help answer questions such as:

1. How much revenue and how many units/orders were recorded?
2. How does revenue and order volume change month over month?
3. Which product categories and SKUs contribute the most revenue?
4. Which product sizes have the strongest demand?
5. Which states and cities contribute the most sales?
6. How do Amazon and Merchant fulfilment compare?
7. What is the split between Standard and Expedited shipping?
8. How do promotional and non-promotional orders compare?
9. What are the cancellation, delivery, and return rates?
10. Which category-size combinations should be monitored for replenishment?

## Included deliverables

### 1. Python analysis notebook

`notebooks/amazon_sales_analysis.ipynb` contains data inspection and cleaning, exploratory analysis, dimensional table creation, a fact table, KPI calculations, and visual mock-ups for the six proposed report pages.

The notebook currently reads the source CSV from:

```python
df = pd.read_csv("/content/Amazon Sale Report.csv")
```

For Google Colab, upload the CSV to the session with that filename, or update the path. For local Jupyter, update it to the location of your local CSV, for example:

```python
df = pd.read_csv("../data/Amazon Sale Report.csv")
```

### 2. Interactive HTML dashboard

Open `dashboard/index.html` in a modern browser. The report includes navigation between analytical sections, interactive charts/cross-filtering, slicers, theme choices, and an option to load a cleaned CSV named `df_cleaned.csv`.

The HTML uses CDN-hosted libraries (Tailwind CSS and Chart.js), so an internet connection is required for those libraries to load. The dashboard is a browser-based companion/demo; it is **not** a native `.pbix` Power BI file.

### 3. Power BI implementation blueprint

`docs/power_bi_sales_analytics_blueprint.pdf` documents the proposed star schema, baseline metrics and DAX measure patterns, and the layouts for six Power BI report pages.

## Power BI report plan

| Page | Report page | Main analytical focus |
|---|---|---|
| 1 | Executive Sales Overview | Revenue, orders, units, AOV, monthly trend, category mix |
| 2 | Product Performance & Inventory | Top SKUs, category performance, size demand |
| 3 | Geographical Sales Analytics | Revenue by state and top cities |
| 4 | Logistics & Fulfilment | Fulfilment split, shipping service levels, order status |
| 5 | Marketing & Promotion | Promotion vs non-promotion revenue and campaign performance |
| 6 | Size & Category Demand Heatmap | Units sold by product category and size |

## Getting started

### Option A — Google Colab

1. Open `notebooks/amazon_sales_analysis.ipynb` in Google Colab.
2. Upload the source file named `Amazon Sale Report.csv` to the Colab session.
3. Run the notebook cells from top to bottom.
4. If the notebook generates cleaned data or report outputs, download/save the required outputs from Colab.

### Option B — Local Python environment

Python 3.10 or newer is recommended.

```bash
# Clone the repository
git clone <YOUR_REPOSITORY_URL>
cd Amazon-E-Commerce-Sales-Kaggle-Dataset-Analysis-Power-BI

# Create and activate a virtual environment (Windows)
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux activation:
# source .venv/bin/activate

# Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

Place `Amazon Sale Report.csv` in `data/` and update the notebook's initial `pd.read_csv(...)` path to `../data/Amazon Sale Report.csv`.

## Data model

The blueprint describes a dimensional model centered on `FactSales` and supporting dimensions:

- `FactSales`
- `DimProduct`
- `DimLocation`
- `DimOrderStatus`
- `DimFulfilment`
- `DimPromotion`
- `DimDate`

Use one-to-many relationships from each dimension to the fact table in Power BI, using the corresponding surrogate keys created by the notebook. Confirm relationship direction, data types, uniqueness of dimension keys, and date-table configuration in Power BI before publishing.

## Baseline figures documented in the blueprint

The supplied PDF records the following control figures for the cleaned dataset. Treat them as documented reference values and validate them against the exact CSV version you use.

| Metric | Documented baseline |
|---|---:|
| Fact rows after cleansing | 121,180 |
| Distinct orders | 113,030 |
| Total revenue | INR 78,592,678.30 |
| Units sold | 116,482 |
| Average order value (AOV) | INR 695.33 |
| Average selling price per unit (ASPU) | INR 674.72 |
| Cancellation rate | 8.81% |
| Delivered rate | 23.50% |
| Return rate | 1.76% |

**Important validation note:** KPI definitions and order-status rules can materially affect results. The notebook, PDF blueprint, and HTML dashboard may use slightly different calculations or labels in places. Recompute the measures from the source data and reconcile any differences before using the figures for business decisions.

## Requirements and limitations

- Python packages are listed in `requirements.txt`.
- The source transaction CSV is included in `data/` (approximately 69 MB). GitHub supports individual files up to 100 MB; use Git LFS if the dataset grows beyond that limit.
- The interactive HTML report loads Tailwind CSS and Chart.js from public CDNs.
- No native Power BI `.pbix` file was included in the supplied materials.
- Dashboard values and seeded visual states should be validated against the dataset you load; do not interpret mock-up or seed values as a live connection to Amazon.

## Suggested next improvements

- Add a reproducible data-preparation script that exports `df_cleaned.csv` and the dimension/fact tables.
- Add a native `.pbix` file with documented relationships, DAX measures, and report pages.
- Add screenshots of each report page to the README.
- Add automated data-quality checks for nulls, duplicates, key uniqueness, and KPI reconciliation.
- Record the dataset source, license, and attribution requirements.

## License

No license has been assigned to this repository. Add a license only after confirming that you have the rights to license the original code and any included assets. The dataset may have separate terms.
