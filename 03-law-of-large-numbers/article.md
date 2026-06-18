# Law of Large Numbers: A Beginner's Guide (with Olympic Athletes)

*Part 3 of the Statistics for Data Science series — code: [`notebook.ipynb`](./notebook.ipynb)*

## Introduction

Every data scientist has said some version of "we need more data to be sure." The Law of Large Numbers (LLN) is the reason that statement is true. It's the quiet assumption behind A/B testing, model evaluation, polling, insurance pricing, and pretty much every average you've ever trusted.

In this article, we'll build it up from a formal definition to a real demonstration using 271,116 Olympic athlete records — and show exactly how an average stops wobbling and "settles down" as sample size grows.

## What is the Law of Large Numbers?

**Formal definition:** As the sample size *n* increases, the sample mean $\bar{x}$ converges to the true population mean $\mu$.

**In plain English:** the more observations you average together, the closer your average gets to the "true" value — and the less it jumps around if you repeated the experiment.

Two things are happening at once:
1. The sample mean gets **closer** to the population mean as *n* grows.
2. The sample mean gets **less variable** — repeating the sampling process gives more consistent results.

## Real-world example

Think about a casino. A single hand of blackjack is close to a coin flip — the house edge (roughly 1-2%) is invisible in any one hand, or even a hundred hands. A player could easily walk away up money after one night.

But across **millions** of hands per year, that tiny edge becomes an almost guaranteed profit margin. The casino doesn't need to win every hand — it needs enough hands for the average outcome to converge to the expected value.

The same logic applies to insurance: predicting whether *you* will file a claim this year is nearly impossible. Predicting the *average* claim cost across 500,000 policyholders is remarkably stable — stable enough to set premiums on.

## Practical demonstration

We'll use the Age column from the Olympic athletes dataset — 261,642 non-null values, with population mean **25.557** and standard deviation **6.394**. Importantly, this distribution is **right-skewed** (skew = 1.75): most athletes are in their early-to-mid twenties, with a long tail of older competitors in sports like equestrian, sailing, and shooting.

Because we have the *entire* population, we know the true mean exactly — which lets us check how close a sample gets.

We drew random samples of increasing size and computed the mean of each:

| Sample size (n) | Sample mean | Distance from true mean (25.557) |
|---|---|---|
| 5 | 29.400 | 3.843 |
| 10 | 25.000 | 0.557 |
| 50 | 24.460 | 1.097 |
| 100 | 24.510 | 1.047 |
| 500 | 25.038 | 0.519 |
| 1,000 | 25.865 | 0.308 |
| 5,000 | 25.500 | 0.057 |
| 20,000 | 25.551 | 0.006 |
| 100,000 | 25.532 | 0.025 |
| 261,642 (full population) | 25.557 | 0.000 |

At **n = 5**, the sample mean (29.4) overshoots the true mean by almost 4 years — a huge miss relative to the spread of the data. By **n = 5,000**, the sample mean is within 0.06 years. By **n = 20,000**, it's within 0.006.

Run this in the notebook and you'll see the same pattern: a wobbly line at small *n* that flattens out and hugs the population mean as *n* grows — even though the underlying Age distribution is far from a clean bell curve.

## Tasks for readers

Open [`notebook.ipynb`](./notebook.ipynb) and try:

1. Re-run the sampling with `replace=True` instead of `False` — does the convergence pattern change?
2. Swap `Age` for `Weight` or `Height` — do they converge at a similar rate? (Hint: compare their standard deviations.)
3. At roughly what sample size does the sample mean first land within ±0.1 of the population mean?
4. Run the n=10 sample 5 times with different random seeds. Then run n=10,000 five times. How much does the spread shrink?

## Application steps

How to apply this idea to your own analysis:

1. Identify the metric you're estimating (e.g., average order value, average session length).
2. If possible, know or estimate the population's standard deviation — it determines how "wobbly" small samples will be.
3. Decide on a sample size based on how precise an estimate you need.
4. Draw your sample (random, representative, without systematic bias).
5. Compute the sample mean.
6. If you can, repeat with a different sample of the same size and compare — large swings mean your sample is too small.
7. Increase *n* if the estimate needs to be more stable.
8. Document the sample size used — it's part of how reproducible (or not) your result is.
9. Don't assume "the average converged" means "the average converged to something *useful*" — see Limitations below.
10. Move to the next concept: the **Central Limit Theorem** tells you *how* the sample mean is distributed around the true mean for a given *n* — not just that it converges.

## Properties

- **Convergence in probability** (and, under slightly stronger conditions, *almost surely* — the "Strong LLN"): the sample mean approaches the population mean as $n \to \infty$.
- Requires **independent, identically distributed (i.i.d.)** observations with a finite mean.
- Says **nothing about the shape** of the distribution of possible sample means for a given *n* — that's the Central Limit Theorem's job (next article).
- The **rate** of convergence depends on the population's variance: a high-variance population needs a larger *n* to settle down to the same degree of precision as a low-variance one.

## When to use this

- Justifying "is my sample big enough?" — LLN is the intuition behind minimum sample size requirements.
- Explaining why an average computed over millions of rows is trustworthy, while an average over 10 rows might not be.
- Sanity-checking whether a small sample's average might be skewed by one or two extreme values.

## Applications

- **A/B testing** — the observed conversion rate in each group converges to the true conversion rate as more users are exposed.
- **Insurance & finance** — average claim cost / average return becomes predictable across a large enough portfolio.
- **Quality control** — the average defect rate across a production run converges to the true process defect rate.
- **Polling** — the average opinion across respondents converges to the true population opinion (subject to sampling bias).
- **Model evaluation** — average cross-validation score across folds becomes more stable as you add folds or data.

## Limitations

- **It doesn't describe the *spread*.** LLN guarantees convergence but says nothing about how far off a sample mean is likely to be for a *specific* finite *n* — you need the Central Limit Theorem for that.
- **Requires finite variance.** For some heavy-tailed distributions (e.g., Cauchy), the sample mean never converges, no matter how large *n* gets.
- **Requires independence.** Correlated data — like a time series with a trend — can violate the i.i.d. assumption and break the guarantee.
- **Doesn't fix bias.** If your sampling method is systematically skewed (e.g., only sampling Summer Olympics athletes when you care about all athletes), more data makes you more *confidently wrong*, not more correct.

## Conclusion

The Law of Large Numbers tells us that sample means converge to the population mean. What it doesn't tell us is what the *distribution* of possible sample means looks like for a given sample size — how much should we expect a sample mean to vary, and what shape does that variation take?

That's exactly what the **Central Limit Theorem** answers — and it's the subject of the next article in this series, [`04-Central-Limit-Theorem`](../04-Central-Limit-Theorem/article.md).
