# Mood Swings & Stock Things

**Elon Musk's X Sentiment and Return Predictability in Tesla Inc.**

> **Status:** Work in progress. Concept and data preparation phase. Scope, data steps, and the specification may change as the analysis develops. Current phase: Data collection and pre-processing. The data pipeline is designed, the analysis has not been run yet.

Student project for the Data Literacy course. Final deliverable: a 4-page report.

**Repository.** https://github.com/FlorianUricher/mood_swings_and_stock_things

---

## Table of Contents
- [Research Question](#research-question)
- [Motivation](#motivation)
- [Approach](#approach)
- [Data](#data)
- [Pipeline](#pipeline)
- [Model](#model)
- [Expected Output](#expected-output)
- [Repository Structure](#repository-structure)
- [Team](#team)
- [Decision Log](#decision-log)

---

## Research Question

Does the emotional tone of Elon Musk's posts on X help predict Tesla's stock returns over their joint history?

**Null hypothesis:** No category of Elon Musk's mood (as conveyed in his X Tweets) has incremental predictive power for Tesla's abnormal returns once returns are lagged and controls are included (neither for mood estimated in a daily nor weekly approach).

## Motivation

Existing research on Musk's tweets and Tesla's share price provides mixed results; see [[1](#references), [2](#references), [3](#references), [10](#references), [11](#references), [12](#references), [13](#references), [14](#references), [15](#references), [16](#references)]. Most studies look at single announcements, selected tweet categories, or short event windows. Many also reduce emotion to a single positive-negative score and rely on descriptive statistics or event-study tests. This project tries to address these gaps by:

- pooling posts into daily and weekly blocks (over the complete joint history) instead of analysing single posts,
- using six basic emotions following [[4](#references)] instead of one polarity score,
- testing predictive content with a Granger-type regression instead of event windows,
- separating Tesla-related from non-Tesla-related posts.

## Approach

Mood is treated as a prolonged emotional state following Ekman's definition of mood, which lasts for days [[5](#references)], not as a direct measure of Musk's inner state. Pooling dampens impulsive, event-specific reactions. The estimated probabilities are therefore read as proxies for the emotional impression that Musk's readership may form over a day or a week.

## Data

| Source | Content | Access |
|---|---|---|
| GitHub archive | Musk's complete X tweet history | github.com/DudekCode/Elon-Musk-All-Tweets |
| Yahoo Finance | Daily prices for Tesla, S&P 500, VIX, and Nasdaq; daily log returns | yahoo-finance.com |
| FRED (Federal Reserve Bank of St. Louis) | Inflation, US GDP growth, effective federal funds rate | fred.stlouisfed.org |

Planned download date: [not all data downloaded yet]

Sample period: the joint history of Tesla and Musk's X activity. [Jun 29, 2010 - Dec 31, 2022]

## Pipeline

1. **Tweet classification.** Split tweets into Tesla-related and non-Tesla-related piles using keywords: "Tesla", "TSLA", "Model", "Cyber", "Semi", "Roadster", "Giga", "Megapack", "Megablock", "Powerwall", "Powerpack", "Supercharger", "NACS", "FSD", "Optimus", "Dojo", and "Autobidder".
2. **Timestamps.** Convert all timestamps to EST (UTC-5, New York time).
3. **Filtering.** Exclude retweets; keep Musk's own comments.
4. **Aggregation.**
   - *Daily blocks:* 9:00 pm EST to 8:59 pm EST the following day. Friday and the weekend form one block.
   - *Weekly blocks:* Monday 9:00 pm EST to the next Monday 8:59 pm EST.
5. **Emotion classification.** Apply `emotion-english-distilroberta-base` [[8](#references)] to each block, separately for each pile and for both frequencies. This yields probabilities for anger, disgust, fear, happiness, sadness, and surprise.
6. **Activity controls.** From likes and tweet counts, build log(1 + number of tweets), a zero-tweet dummy, the maximum number of likes, and the standard deviation of likes, for each block.
7. **Target variable.** Tesla abnormal return: the residual from regressing Tesla's excess log return on the S&P 500's excess log return. Excess returns are the log return minus the daily effective federal funds rate. The market beta is estimated on a rolling window of one year (about 252 trading days).

## Model

We regress Tesla's daily abnormal return on:

- L lags of the abnormal return, with L chosen by BIC,
- L' lags of each mood probability (lagged by one period), with L' also chosen by BIC (residual, *neutral* mood probability omitted), 
- control variables:
  - year dummies (first year omitted), 
  - weekday dummies (Monday omitted),
  - a dummy for Tesla's quarterly earnings week,
  - dummies for a Republican presidency and for Republican control of the Senate and the House (to account for Musk's political affiliation),
  - first difference in quarterly inflation rate 
  - quarterly US GDP growth,
  - the activity controls from step 6 in [Pipeline](#pipeline)

**Note.** In the model specification with mood probabilities based on weekly blocks, these mood probabilities apply to every trading day in the following week (=> no overlapping windows). 

**Test.** Granger-style Wald test of whether all mood lags are jointly zero, using autocorrelation-robust (HAC) standard errors; see [[6](#references), [7](#references)]. This is done separately for Tesla-related and non-Tesla-related moods, and for both the daily and weekly block models as a robustness check.

**Potential robustness check.** Instead of mood probabilities use the pre-softmax scores (logits) of the `emotion-english-distilroberta-base` model.

## Expected Output

- A table with mood coefficients, their standard errors, and the Wald test statistic for joint significance, for each specification (Tesla vs. non-Tesla, daily vs. weekly).
- A discussion of whether the results support the claim that mood carries predictive information, and whether the Tesla-specific split helps identify the source of that information.

Caveats to be discussed: Granger causality tests predictive content, not causation. The emotion classifier measures text, not the author's state.

## Repository Structure

```
.
├── data/
│   ├── raw/          # original downloads, never modified
│   └── processed/    # cleaned and aggregated data
├── notebooks/        # exploratory analysis and prototypes
│   ├── est_code/     # codes for model estimation
│   └── proc_code/    # codes for data preparation
├── docs/             # notes and concept sketches
└── report/           # final 4-page report (LaTeX / PDF)
```


## Team

- Nicolas Erhardt
- Pascal Erhardt
- Thorben Freitag
- Florian Uricher


## Decision Log

- [Fri 18, 2026] Initial project concept and planned workflow are set up.


## References

\[1\] Bhadamkar, A., and Bhattacharya, S. (2022). Tesla Inc. stock
prediction using sentiment analysis. *AABFJ*, 16, 52--66.

\[2\] Cunha, A. M., Lobão, J., and Pinto Alves, J. B. (2025). Social
media, market regulation and CEO influence: Lessons for market
efficiency. *Corvinus Journal of Sociology and Social Policy*, 16,
3--27.

\[3\] Dam, J. G. (2023). *CEO's tweets and firm stock returns: A case
study of Elon Musk and Tesla*. Bachelor's thesis, Georgia Southern
University.

\[4\] Ekman, P. (1992). An argument for basic emotions. *Cognition and
Emotion*, 6(3--4), 169--200.

\[5\] Ekman, P. (1994). Moods, emotions, and traits. In P. Ekman and R.
J. Davidson (Eds.), *The Nature of Emotion: Fundamental Questions*
(pp. 56--58). Oxford University Press.

\[6\] Granger, C. W. J. (1969). Investigating causal relations by
econometric models and cross-spectral methods. *Econometrica*, 37,
424--438.

\[7\] Hamilton, J. D. (1994). *Time Series Analysis*. Princeton
University Press.

\[8\] Hartmann, J. (2022). *Emotion English DistilRoBERTa-base*. Hugging
Face model repository:
https://huggingface.co/j-hartmann/emotion-english-distilroberta-base/

\[9\] Liu, Y., Ott, M., Goyal, N., Du, J., Joshi, M., Chen, D., Levy,
O., Lewis, M., Zettlemoyer, L., and Stoyanov, V. (2019). RoBERTa: A
robustly optimized BERT pretraining approach. arXiv:1907.11692.

\[10\] Metta, S., Madhavan, N., and Narayanan, K. K. (2022). Power of
280: Measuring the impact of Elon Musk's tweets on the stock market.
*Ushus-Journal of Business Management*, 21, 17--43.

\[11\] Rachek, A. (2023). *X and Tesla: The effect of Elon Musk's posts
on Tesla's stock price*. Bachelor's thesis, Gabelli School of Business.

\[12\] Roška, V., and Špoljarić, M. (2024). Musk's tweet effect on
Bitcoin and Tesla prices. *E4E -- Education for Entrepreneurship*, 14,
1--10.

\[13\] Sanh, V., Debut, L., Chaumond, J., and Wolf, T. (2019).
DistilBERT, a distilled version of BERT: Smaller, faster, cheaper and
lighter. arXiv:1910.01108.

\[14\] Strauss, N., and Smith, C. H. (2019). Buying on rumors: How
financial news flows affect the share price of Tesla. *Corporate
Communications: An International Journal*, 24, 593--607.

\[15\] Šević, J. S., Stakić, N., and Stakić, A. J. (2023). Impact of
Twitter on stock market performance: Evidence from Elon Musk and Tesla.
In *Proceedings of the 1st International Conference on Innovation in
Information Technology and Business (ICIITB 2022)* (pp. 47--52).
Atlantis Press.

\[16\] Weij, L. (2023). *Spillover effects of Elon Musk his tweets on
cryptocurrencies and Tesla on the price level of Tesla*. Bachelor's
thesis, Erasmus University Rotterdam.