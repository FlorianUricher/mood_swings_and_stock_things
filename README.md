# Mood Swings & Stock Things

**Elon Musk's X Sentiment and Return Predictability in Tesla Inc.**

> **Status:** Work in progress. Concept and data preparation phase. Scope, data steps, and the specification may change as the analysis develops. Current phase: Data collection and pre-processing. The data pipeline is designed, the analysis has not been run yet.

Student project for the Data Literacy course. Final deliverable: a 4-page report.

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

Existing research on Musk's tweets and Tesla's share price provides mixed results. Most studies look at single announcements, selected tweet categories, or short event windows. Many also reduce emotion to a single positive-negative score and rely on descriptive statistics or event-study tests. This project tries to address these gaps by:

- pooling posts into daily and weekly blocks (over the complete joint history) instead of analysing single posts,
- using six basic emotions instead of one polarity score,
- testing predictive content with a Granger-type regression instead of event windows,
- separating Tesla-related from non-Tesla-related posts.

## Approach

Mood is treated as a prolonged emotional state (Ekman, 1994, definition of mood, which lasts for days), not as a direct measure of Musk's inner state. Pooling dampens impulsive, event-specific reactions. The estimated probabilities are therefore read as proxies for the emotional impression that Musk's readership may form over a day or a week.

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
5. **Emotion classification.** Apply `emotion-english-distilroberta-base` (Hartmann, 2022) to each block, separately for each pile and for both frequencies. This yields probabilities for anger, disgust, fear, happiness, sadness, and surprise.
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

**Test.** Granger-style Wald test of whether all mood lags are jointly zero, using autocorrelation-robust (HAC) standard errors. This is done separately for Tesla-related and non-Tesla-related moods, and for both the daily and weekly block models as a robustness check.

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