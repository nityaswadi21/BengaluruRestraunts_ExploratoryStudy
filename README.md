# Bengaluru Restaurant Market: What Relates to Restaurant Ratings?

Data Exploration and Visualization (23CS5PCDEV) AAT project, B. M. S. College of Engineering, Bengaluru.

**Question:** How do cuisine, location, cost for two and online-ordering availability relate to restaurant ratings?

**Team:** NAME1 (USN), NAME2 (USN), NAME3 (USN), NAME4 (USN)
**Guide:** Course faculty name

## Key findings

51,717 raw listings were cleaned to 12,457 unique restaurants, of which 9,455 have a usable rating.

| Factor | What the data shows |
|---|---|
| Ratings overall | Mean 3.63, median 3.7 out of 5 |
| Cost for two | Mean rating rises from 3.55 (up to Rs. 300) to 4.14 (above Rs. 2,000) |
| Location | Highest: Lavelle Road (4.07). Lowest: Bommanahalli (3.26). Areas with 50+ rated restaurants |
| Cuisine | Highest: European (4.19), Asian (4.07). Lowest: Rolls (3.49), Biryani (3.52). Cuisines with 100+ rated restaurants |
| Online ordering | Small positive link: +0.06 overall, about +0.11 within cost bands up to Rs. 2,000 |
| Combined model | The four factors together explain 22.4% of rating variation (linear regression R-squared) |

These are associations in a 2019 snapshot. They do not show that changing a factor would change a rating.

## Dataset

- **Name:** Zomato Bangalore Restaurants, by Himanshu Poddar
- **Source:** https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants
- **Size:** 51,717 rows, 17 columns, listings up to about March 2019
- **Copy analysed:** a public GitHub copy (https://github.com/shettysathvi213-lang/4SF25CI142_3A.), accessed 1 December 2026
- **Licence:** check the terms on the Kaggle page. The data was scraped from Zomato and is used here for academic study only.

The raw file is not stored in this repository because of its size (about 574 MB).

## Repository contents

| File | Purpose |
|---|---|
| `bengaluru_restaurants.ipynb` | Full analysis with code, outputs and charts |
| `fetch_data.py` | Downloads `zomato.csv` from Kaggle into `data/` |
| `requirements.txt` | Python packages needed |
| `data/zomato_clean.csv` | Cleaned table, one row per restaurant (phone numbers and review text removed) |
| `figures/` | Charts saved by the notebook when it runs |
| `report/` | Project report (PDF) |

## What the notebook does

1. **Acquisition:** loads the raw CSV and checks types.
2. **Preprocessing:** removes contact and free-text columns, repairs broken characters, converts ratings and costs from text to numbers, removes repeated listings of the same restaurant, treats invalid and missing values, checks outliers and builds new features (cost bands, number of cuisines, log cost and votes).
3. **Univariate analysis:** ratings, cost, services, locations and cuisines.
4. **Bivariate analysis:** rating against online ordering, cost band, cost and votes, location and cuisine, with confidence intervals and a bootstrap test.
5. **Multivariate analysis:** correlation heatmap, pivot-table heatmaps and a combined linear model.
6. **Statistical summary.**

## How to run

```bash
pip install -r requirements.txt
python fetch_data.py        # or place zomato.csv in data/ yourself
jupyter notebook bengaluru_restaurants.ipynb
```

Then choose Run All. The notebook also works in Google Colab: upload `zomato.csv` to a `data/` folder first.

Tools used: Python, pandas, NumPy, Matplotlib, Jupyter.

## Limitations

- The data is from 2019 and may not describe today's market.
- Only restaurants listed on Zomato are included, and restaurants without a rating (24%) tend to be cheaper.
- Food quality, service and age of the business are not in the data.
- Branches of the same chain are treated as separate restaurants.

## Generative AI declaration

Claude (Anthropic) was used to find a copy of the dataset, write the analysis code, produce the implementation screenshots and draft the report text except the SDG chapter. All members reviewed the code and results.

## Acknowledgements

Dataset by Himanshu Poddar on Kaggle. Zomato is the original source of the listings.
