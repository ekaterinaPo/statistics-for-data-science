# Data

Download `athlete_events.csv` from Kaggle and place it in this folder:

**[120 Years of Olympic History: athletes and results](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)**

The CSV is ~41 MB and is excluded from this repo via `.gitignore`.

## Why Olympic data?

- Large enough (271,116 rows) to demonstrate convergence clearly
- The `Age` column is right-skewed (skew ≈ 1.75), which makes the Central Limit Theorem visually dramatic — the sampling distribution still becomes normal even though the raw data isn't
- `Height` and `Weight` offer additional non-normal variables for the reader exercises
