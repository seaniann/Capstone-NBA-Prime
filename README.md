# Rookie-Contract Decisions: What a Young NBA Player's First Seasons Say About the Next Five

This project uses a player's first 2 to 4 NBA seasons and draft profile to forecast his production over the next five seasons, estimate his chance of washing out, and turn both into a fair salary and a number of guaranteed contract years.

## Key findings

- **Washout risk is the strongest result.** A logistic model of "will he play fewer than 3 of the next 5 seasons" scores an AUC of 0.885 on a sealed test, against 0.839 for what a team already knows (draft slot plus minutes per game). The gain is +0.046 [+0.005, +0.083]. The tiers it produces are honest: 8% of players it calls low risk washed out, against 36% medium and 78% high.
- **The guaranteed-years rule saves real money.** Guaranteeing 4, 2 or 1 years by risk tier wastes about $1.1M less guaranteed money per player than the same rule built from draft slot and minutes per game: +$1.12M [+0.68, +1.57] on development players and +$1.09M [+0.28, +1.86] on the sealed test.
- **The five-season VORP forecast is good, not decisive.** Boosting beats the "he keeps doing what he has done" reference by 0.24 VORP of mean absolute error on 924 development players (interval above zero), but only 0.19 on the 241 sealed-test players, where the interval includes zero.
- **A few inputs are enough.** Four features reproduce the forty-feature forecast, and four reproduce the washout model (sealed AUC 0.882 against 0.885). Extra data (honors, build, background, team strength) did not help.
- **Stars are the weak spot.** The forecast underpredicts top prospects, and its 80% range for the top predictions is about 14 VORP wide, so it should not set a maximum contract on its own.

## Problem Statement

A team that drafts a player holds a rookie-scale contract for about four seasons. The next decision is the expensive one: how much to pay him and for how many guaranteed years. A guarantee for a player who then fades is dead money. A short deal for a player who becomes a star is a missed bargain. The question here is whether a player's early record can guide that second contract better than a simple rule, and by how much, in dollars.

The project began as a different question, when players peak. That question could not be answered fairly. A "peak" label only exists for players who last long enough to have one, and recent draft classes have not finished their careers, so their peaks look artificially early. Of the players who reached a third season and have a settled career, 32.8% never get a three-season peak label, and the ones who do had a first-three-season PER 3.35 points above those who washed out. Predicting total VORP (value over replacement player) in a fixed five-season window removes both problems: a player who washes out is not dropped, he simply has a low value, and every labeled player is observed over the same window length.

The results matter to front offices setting contract terms, to agents benchmarking an ask, and to anyone who wants to know how much of a young player's future is knowable from his first seasons. The answer here is a mixed one: the risk of washing out is quite predictable, the size of the success is only partly predictable, and risk is the part that pays off in contract structure.

## Data

**Source.** The Kaggle "NBA Historical Database" (season stats, advanced stats, draft history, player bios, salaries and a few optional tables), seasons 1995 to 2026 (a season is labeled by its ending year). Columns that leak career outcomes (career totals in the draft table, similarity scores, Hall of Fame fields) are never read.

**Size.** 17,391 raw player-stint rows for totals and the same for advanced stats, cleaned to **15,402 player-seasons for 2,973 players**. After scope rules, **2,366 players** are in scope. Labeled players (those whose five-season window is complete) number 1,490, 1,165 and 964 at horizons 2, 3 and 4 (seasons of data available when the forecast is made). Horizon 3 is the headline.

**Key cleaning and transformation decisions**
- Players traded mid-season appear as several rows, so stints are combined into one player-season. PER and usage are minutes-weighted, and true shooting is recomputed from totals. Everything is keyed on a player id, never a name, because names repeat.
- 3 rows with no minutes or no PER were dropped, and nothing else was removed for missing values; the remaining gaps (for example 0.4% of rows missing free-throw rate) stay as NaN.
- Lockout and COVID seasons (1999, 2012, 2020, 2021) are flagged, not dropped, and availability is measured against the schedule derived from the data.
- Players who debut at 26 or older are out of scope, whether drafted or not (late or stashed debuts). In all, 607 of the 2,973 players fall outside the scope rules.
- Salaries have no player id in Kaggle, so 13,114 of 14,960 salary rows were matched by normalized name, season, team and age, with none guessed. 97.7% of regular player-seasons (1,000+ minutes) end up with a salary. Each salary is divided by that season's median regular-player salary, giving an index that is comparable across eras (1.0 is a typical regular, $9.6M in the latest season).
- Era effects: PER is league-normalized by construction, and shooting efficiency is adjusted relative to each season.

**Features and labels.** There are 40 production features built only from seasons up to the forecast point: recent and smoothed performance, trajectory (slope and change), cumulative box-score rates, availability, age, draft position and position group. Labels come only from the five calendar seasons after that point: total VORP (`y_vorp5`), seasons played, a washout flag (fewer than 3 of 5 seasons), and a four-outcome tier (bench, rotation, starter, star, cut at 2, 7 and 15 VORP). Leakage tests scramble later seasons and check that the features do not change.

**Splits.** Players, never single seasons, are split into 5 folds once. Folds 1 to 4 are the development set, used for every choice (4-fold cross-validation). Fold 0 is a sealed test, scored once with models fixed in advance: 309, 241 and 195 players at horizons 2, 3 and 4.

## Methodology

**A reference to beat.** Every model is compared with the same plain rules, because a model that cannot beat them adds nothing. For the forecast, the reference is carried-forward VORP: five times the player's average VORP per season so far, plus the typical gap. For washout and for contract years, it is draft tier plus minutes per game, which is what a team already knows. Differences are reported with paired bootstrap intervals over players, and a result counts only if the interval clears zero.

**Models.**
1. *Baselines and linear models* (notebook 05): league mean and median, draft tier, draft position, the carried-forward reference, then OLS, Ridge and Lasso. Linear models are the natural baseline for a small table, and Lasso shows which inputs matter.
2. *Gradient boosting* (06): chosen because the relationship between early production and later value is likely non-linear and because it gives feature importances. Depth and iterations are tuned by an inner cross-validation.
3. *Washout classifier* (07): a regularized logistic model, compared with a boosting classifier and the reference. Probabilities are cut into low, medium and high tiers (below 25%, below 50%, above). A multinomial logistic model predicts the four outcome tiers.
4. *Price of production and contract terms* (08): salary is fitted to the forecast using what players were actually paid after the rookie contract (career years 5 and later, inside their window). A line, a quadratic and monotone steps are compared on development, and the winner is scored once on the sealed test. Guaranteed years per risk tier are the most years that at least 80% of that tier actually played.
5. *Extra features* (09): tests honors, background, physical build and team strength on development folds only, with a keep rule fixed in advance.
6. *Slim models* (10): checks whether a few features do as well as all of them.
7. *Policy backtest* (11): compares the guaranteed-years rule with a draft-tier rule, the reference rule and flat guarantees, in dead money at equal coverage, with a sensitivity check on the tier cut points, retention share and years floor.

## Results

### 1. Forecasting five-season VORP (horizon 3)

| Model | MAE, development (n=924) | MAE, sealed (n=241) | RMSE, sealed | R², sealed |
|---|---|---|---|---|
| Gradient boosting | **2.16** | **2.22** | 4.34 | 0.62 |
| Reference (carried-forward VORP + typical gap) | 2.40 | 2.41 | 4.13 | 0.66 |
| Lasso (best linear) | 2.39 | 2.46 | 3.93 | 0.69 |
| OLS | 2.46 | 2.58 | 3.97 | 0.68 |
| League mean | 4.13 | 4.48 | 7.08 | 0.00 |

![Baseline comparison](images/baseline_comparison.png)

Boosting has the lowest MAE, 0.24 VORP below the reference on development ([+0.15, +0.34]) and 0.19 below on the sealed test ([-0.02, +0.38]). Only one of the six sealed comparisons across horizons and reference models is clear of zero (boosting against Lasso at horizon 3, +0.24 [+0.01, +0.45]). The linear models do not beat the reference at all. Boosting does not have the lowest RMSE because it underpredicts the biggest outcomes.

An average miss of about 2.2 VORP over five seasons is roughly 0.44 per season, which is about $1.9M a year at the fitted price of $4.3M per VORP. That is useful for a role player. For a star it is too loose: bias is -1.05 VORP for top-quarter picks, -1.38 for players who debut at 20 or younger, and the 80% range for the top predictions is about 14 VORP wide.

![Target distribution](images/target_distribution.png)

The target is heavily skewed (median 0.4, mean 3.3 at horizon 3), which is why the star end is hard.

![Permutation importance](images/permutation_importance.png)

One feature, VORP per season so far, does most of the work. Scrambling it raises MAE by about 1.0, against about 0.2 for the next feature.

### 2. Predicting washout (horizon 3)

| Model | AUC, development | AUC, sealed | Brier skill, sealed | Log loss, sealed |
|---|---|---|---|---|
| Logistic (regularized) | **0.878** | **0.885** | 0.413 | 0.394 |
| Gradient boosting classifier | 0.867 | 0.878 | 0.396 | 0.404 |
| Reference (draft tier + minutes per game) | 0.816 | 0.839 | 0.294 | 0.453 |
| Draft-tier rate | 0.638 | 0.652 | 0.075 | 0.577 |

The logistic model beats the reference by +0.062 [+0.039, +0.085] AUC on development and +0.046 [+0.005, +0.083] on the sealed test, and the boosting classifier is no better. Trained on debuts before 2008 and tested on 2008 and later, AUC is 0.891 against 0.832.

![Washout calibration](images/washout_calibration.png)

Risk tiers on the sealed test (horizon 3):

| Tier | Share of players | Mean predicted washout | Observed washout |
|---|---|---|---|
| Low | 54% | 8.9% | 7.6% |
| Medium | 21% | 35.7% | 36.0% |
| High | 25% | 76.3% | 78.3% |

A "30% risk" really means about 30%. The model is also good at the four-outcome question (bench, rotation, starter, star). On the sealed test it has log loss 0.603 against 0.780 for the reference, accuracy 0.747 against 0.656, and AUC for "starter or better" of 0.957 against 0.885. It separates bench players and stars well but confuses rotation players and starters.

### 3. Price and guaranteed years

- **Price of production.** One VORP is worth about 0.45 times a typical regular's salary, or $4.3M in the latest season, with replacement-level pay near $12.9M under the simple line. In index units the price rose across eras (0.40, 0.43, 0.53), which is a limit on pooling years.
- **Better price curve.** A quadratic fitted to post-rookie pay has a sealed-test error of $5.4M, against $6.8M for the straight line (gain +$1.39M [+0.83, +1.93]) and $7.1M for a draft-tier rule (gain +$1.71M [+0.81, +2.73]).
- **Guaranteed years.** By risk tier:

| Risk tier | Guaranteed years | Share who played every guaranteed year, development | Share, sealed test | Sealed players |
|---|---|---|---|---|
| Low | 4 | 86% | 85% | 131 |
| Medium | 2 | 81% | 76% | 50 |
| High | 1 | 60% | 48% | 60 |

The high tier cannot reach the 80% target because it already has a one-year floor.

### 4. Does the years rule beat simpler rules?

The policy backtest "signs" every labeled player at his fair salary and counts how many of five seasons he played. Dead money is the guaranteed years he did not play times his salary. Because a rule that guarantees more years also wastes more, rules are compared with flat guarantees at the same coverage of played seasons (savings, in $M per player).

| Rule | Savings, development | Savings, sealed test |
|---|---|---|
| Risk-tier rule (washout model) | 3.50 [+2.94, +4.04] | 3.63 [+2.50, +4.79] |
| Reference rule (draft tier + minutes per game) | 2.37 [+1.85, +2.93] | 2.53 [+1.45, +3.72] |
| Draft-tier rule | 0.71 [+0.38, +1.05] | 0.86 [+0.03, +1.78] |

| Headline difference | Development | Sealed test |
|---|---|---|
| Risk-tier minus reference rule | +1.12 [+0.68, +1.57] | +1.09 [+0.28, +1.86] |
| Risk-tier minus draft-tier rule | +2.79 [+2.26, +3.33] | +2.77 [+1.72, +3.79] |

![Policy frontier](images/policy_frontier.png)

Both intervals for the headline test are above zero, so the washout model adds money-saving information beyond draft slot and minutes. The risk-tier rule guarantees more years on average (2.8 against 2.5), so read the savings, not dead money alone. Notebook 11 also reruns this test under eight alternative settings (tier cut points, retention share, years floor, years without salary weighting); its conclusion cell reports how many keep the interval above zero.

### 5. How many inputs does a team need?

![Slim model](images/slim_mae_vs_features.png)

Four features (`vorp_per_season`, `box_plus_minus_cum`, `mpg_last`, `age_N`) forecast as well as all 40. The gap to the full model is -0.011 VORP [-0.090, +0.064] on development and -0.059 [-0.168, +0.038] on the sealed test. For washout, four features (`avail_mean`, `ws48_cum`, `mpg_last`, `box_plus_minus_cum`) reach a sealed AUC of 0.882 against 0.885. None of the four extra feature groups from notebook 09 passed the keep rule.

### What a team could do with this

- Use the risk tier to set guaranteed years (4, 2 or 1), and use the forecast range to set the fair, conservative and upside salary.
- Treat star-level deals with incentives rather than guarantees, because the forecast is weakest there.
- Use only the four inputs above if a simple scorecard is wanted.

The notebooks score 211 active players this way and write the offers to `current_players_contract_recommendations.csv`.

## Limitations

- **The sealed test is small.** 241 players at horizon 3. Its intervals are wide, and the VORP gain over the reference is not distinguishable from zero there. The development result (924 players) carries the weight, and the sealed test is a consistency check.
- **Stars are underpredicted,** and the ranges for top prospects are wide. The forecast should not set a maximum contract by itself.
- **Pay is a proxy.** Kaggle has salary by season, not contract terms, so "second-contract pay" is the average salary in career years 5 and later inside the window. There are no injury, medical or market-size data, so the comparison with today's contracts is a short list for a person to check, not a test of the model.
- **Fair salary comes from the forecast,** so players rated near zero are still priced at replacement-level pay, and "played a season" is not the same as "was worth the money".
- **The price drifts across eras** in index units, and VORP and PER for traded players are approximated from stint aggregates.
- **Nationality is empty** in the Kaggle data, so the `is_international` feature is all missing and the background group was tested only through the no-college flag.
- **The label mixes skill with opportunity.** Coaching, injuries and roster spots affect who plays.

With more time I would add a second sealed-style check on a later class as it matures, a quantile or two-stage model for the high end, pay as a share of the salary cap, and a simulation of contract structures (options, incentives) rather than years alone.

## Repository layout and how to run

```
data/external/kaggle/   Kaggle CSVs (not committed; see below)
data/raw/               per-season files written by notebook 00
data/interim/           cleaned tables (notebooks 03, 03b)
data/processed_v4/      modeling tables and predictions (notebooks 04 to 09)
images/                 figures used in this README
notebooks/              the 11 notebooks, in the order below
requirements.txt
```

1. `pip install -r requirements.txt`.
2. Download the Kaggle NBA Historical Database and put its CSVs in `data/external/kaggle/`.
3. Run notebook 00. It writes to `data/raw_kaggle/`; copy those files to `data/raw/` (keep the Kaggle folder outside `data/raw`).
4. Run the notebooks in this order: **00, 03, 03b, 04, 09, 05, 06, 07, 08, 10, 11.** Notebook 09 comes before 05 because 05, 06, 07 and 10 read the feature list it writes. Notebook 08 writes `price_curve.json` for 11.
5. Each notebook finds the repository root by looking for a `.git` folder, so run them from inside the repository.

| Notebook | Purpose |
|---|---|
| 00 Kaggle Import | Convert the Kaggle tables to per-season files and extras |
| 03 Cleaning, 03b Contracts Clean | One clean row per player-season; salary index |
| 04 Features Labels | Features, five-season labels, folds, leakage tests |
| 05 Baselines | Baselines, linear models, sealed test |
| 06 Gradient Boosting | Boosting, importance, failure analysis |
| 07 Washout Classifier | Washout probability, risk tiers, four outcome tiers |
| 08 Contract Terms | Price of production, guaranteed years, offers |
| 09 Feature Experiments | Do extra feature groups help? |
| 10 Slim Model | How few features are enough? |
| 11 Policy Backtest | Does the years rule beat simpler rules? |

Figures are written to `images/` when the notebooks are rerun. The numbers above come from the recorded notebook runs; rerun the notebooks top to bottom before submitting so the outputs and this README agree.
