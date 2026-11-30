# Data

The raw data is **not stored** in this folder. The notebook loads it with:

```python
from vega_datasets import data
df = data.wheat()
```

If `vega_datasets` is not installed, the notebook installs it automatically (`pip install vega_datasets`).

## Source

- **William Playfair**, *A Letter on Our Agricultural Distresses, Their Causes and Remedies* (London, 1821): the original estimates of wheat prices and wages in England.
- Copy used: the `wheat` dataset in the `vega_datasets` Python package.

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| year | Year of the observation | year (mostly every 5 years) |
| wheat | Price of wheat | shillings per quarter (8 bushels, about 217.7 kg) |
| wages | Weekly wage of a good mechanic | shillings per week |

## Known data-quality issues

- `wages` is missing for the last years of the series.
- The time step is 5 years except for the last observation.
- Prices and wages are in old British shillings, so they are compared through an affordability measure rather than converted to modern money.

These are handled in the data preparation section of `notebooks/analysis.ipynb`.
