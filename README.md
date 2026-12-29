# Almaty housing analysis

How much do asking prices vary across Almaty, and how do data quality issues affect a price model? I cleaned **1,080 distinct listings** across eight districts and fitted a linear regression baseline.

[Open the notebook](shakenbayev_ML_task_1.ipynb) · [Raw listings](data/almaty_apartments_raw.csv) · [Cleaned sample](data/almaty_apartments_clean.csv)

## Price differences across districts

The median asking price per square metre in Medeu was **2.28 times** the median in Nauryzbay. The table uses the cleaned coursework sample. It describes asking prices at the time of collection, so it cannot establish current transaction prices or isolate a causal effect of location.

| District | Listings | Median KZT per m² |
| --- | ---: | ---: |
| Medeu | 164 | 1,067,103 |
| Bostandyk | 141 | 966,004 |
| Almaly | 122 | 880,723 |
| Auezov | 147 | 646,748 |
| Zhetysu | 126 | 619,747 |
| Turksib | 145 | 515,401 |
| Alatau | 120 | 475,642 |
| Nauryzbay | 115 | 468,700 |

## What changed during cleaning

- **Duplicate listings.** I sampled 90% of unique listing IDs, then resolved duplicates and reposts. That reduced 1,155 rows to 1,080 listings.
- **Unusual prices.** A single citywide IQR rule flagged no listings. Applying it within each district flagged 12. I investigated the underlying areas before deciding which values to correct.
- **Missing ceiling heights.** On masked training values, using a median for each building type reduced mean absolute error from 0.147 m to 0.083 m compared with the overall median.

## Price model

I trained on 864 listings and held out 216. The model uses apartment features, district and building type. It excludes price per square metre because that feature already contains the target price.

The baseline achieved **R² = 0.881** on the holdout. Some cleaning rules used price information before the split. A stricter test would define those rules on training data alone and evaluate on a later batch of listings.

## Run the notebook

Use Python 3.12 in a fresh virtual environment. From the repository root, run

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

Open `shakenbayev_ML_task_1.ipynb` and run all cells in order. The notebook regenerates the cleaned CSV and displays the district plots, masking experiment and regression score.

*Machine learning coursework at Narxoz University · Diyar Shakenbayev*
