# Statistics for Data Science

A practical series of articles and Python notebooks explaining core statistics concepts, each grounded in real data.

Every topic is structured the same way:
- **`article.md`** — a write-up following the pattern: formal definition → plain-English explanation → real-world analogy → hands-on demo → reader exercises → properties → use cases → applications → limitations
- **`notebook.ipynb`** — the code behind the demo, with pre-rendered plots

## Dataset

All notebooks use the **[120 Years of Olympic History: athletes and results](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)** dataset from Kaggle (271,116 athlete-events, 1896–2016).

Download `athlete_events.csv` from the link above and place it in the `data/` folder before running any notebook.

## Setup

```bash
git clone https://github.com/ekaterinaPo/statistics-for-data-science.git
cd statistics-for-data-science
pip install -r requirements.txt
# download athlete_events.csv from Kaggle → place in data/
jupyter notebook
```

## Topics

| # | Topic | Status |
|---|-------|--------|
| 03 | [Law of Large Numbers](./03-law-of-large-numbers/article.md) | ✅ Done |
| 04 | Central Limit Theorem | Coming soon |
| 05 | Z-scores & Standardization | Coming soon |
| 06 | Confidence Intervals | Coming soon |
| 07 | t-distribution & t-tests | Coming soon |
| 08 | Hypothesis Testing & p-values | Coming soon |
| 09 | A/B Testing | Coming soon |

> Topics 01 (Descriptive Statistics) and 02 (Probability Distributions) will be added as foundations once the series is further along.

## Why this series starts at 03

The Law of Large Numbers and Central Limit Theorem form the core of everything that follows — z-scores, confidence intervals, and hypothesis tests all build on what these two theorems establish. Starting here makes each subsequent topic click into place naturally.
