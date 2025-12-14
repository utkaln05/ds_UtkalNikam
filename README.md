
# Internship Data Analysis

## Overview

This project analyzes the relationship between **crypto market sentiment** (Fear & Greed Index) and **trading performance** from historical trade data.

The workflow is notebook-driven (`notebook1.ipynb`) and produces:

- **Merged dataset** combining trades and sentiment by date
- **Daily metrics** summarizing average profit and trading volume by sentiment classification
- **Plots** saved as PNGs

## Project Structure

```text
.
├─ notebook1.ipynb
├─ csv_files/
│  ├─ fear_greed_index.csv
│  ├─ historical_data.csv
│  ├─ merged_data.csv
│  └─ daily_metrics.csv
├─ outputs/
│  ├─ pnl_vs_sentiment.png
│  └─ volume_vs_sentiment.png
└─ report.pdf
```

## Data Sources (Local Files)

The notebook reads these CSVs from `csv_files/`:

- `fear_greed_index.csv` (columns include `date`, `value`, `classification`)
- `historical_data.csv` (trade history with `Closed PnL`, `Size USD`, timestamps, etc.)

## How It Works (Notebook)

`notebook1.ipynb`:

- Loads sentiment and trades CSVs
- Parses dates and creates a normalized `Date` field
- Merges the datasets on `Date`
- Exports:
  - `csv_files/merged_data.csv`
  - `csv_files/daily_metrics.csv`
- Creates and saves plots:
  - `outputs/pnl_vs_sentiment.png`
  - `outputs/volume_vs_sentiment.png`

## Requirements

- Python 3.9+ (recommended)
- Jupyter Notebook / JupyterLab

Python packages used in the notebook:

- `pandas`
- `matplotlib`
- `seaborn`

## Setup

Install dependencies:

```bash
pip install pandas matplotlib seaborn jupyter
```

## Run

1. Ensure the input CSV files exist in `csv_files/`:
   - `fear_greed_index.csv`
   - `historical_data.csv`
2. Open the notebook:

```bash
jupyter notebook
```

3. Open `notebook1.ipynb` and run all cells.

## Outputs

- **CSV outputs**
  - `csv_files/merged_data.csv`: trade rows enriched with sentiment fields
  - `csv_files/daily_metrics.csv`: average profit and volume per sentiment classification
- **Charts**
  - `outputs/pnl_vs_sentiment.png`
  - `outputs/volume_vs_sentiment.png`

## Notes

- `csv_files/historical_data.csv` can be large; running the notebook may require sufficient RAM.

