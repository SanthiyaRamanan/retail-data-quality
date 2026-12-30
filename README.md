# Retail KPI Dictionary & Data Quality Contract

## Files
- `data_profile.ipynb`: executable data-quality checks
- `kpi_dictionary.xlsx`: 8 KPIs with live formulas
- `data_quality_contract.md`: thresholds and escalation
- `retail-orders-raw.csv`, `retail-data-dictionary.csv`: inputs
- `retail-orders-clean.csv`, `retail-orders-quarantine.csv`: notebook outputs

## Run
1. `pip install pandas jupyter`
2. Open this folder in VS Code (Python and Jupyter extensions installed).
3. Open `data_profile.ipynb`, select a Python kernel and click **Run All**.

The workbook holds a snapshot of the clean data; it does not update when the notebook is rerun.
