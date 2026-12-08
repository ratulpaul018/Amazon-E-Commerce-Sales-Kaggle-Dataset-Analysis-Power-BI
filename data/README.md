# Dataset

The main source file is included in this directory as `Amazon Sale Report.csv` (approximately 69 MB). It contains Amazon India sales-order records. Check the original dataset's license, attribution, and redistribution terms before publishing it publicly.

The notebook's default source path is configured for Google Colab (`/content/Amazon Sale Report.csv`). For local Jupyter execution, update the CSV-loading cell to:

```python
df = pd.read_csv("../data/Amazon Sale Report.csv")
```
