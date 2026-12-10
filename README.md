# QST843 FairGame: Measuring referee decisions in football

Do referees treat home and away teams the same? We looked at yellow and red cards across 14 top-flight European leagues, from 2012/13 to 2025/26.

This repo holds the final submission: one notebook that covers stage 1 (Part A, Q1 to Q5) and stage 2 (Part B, ML-1 to ML-5), plus the written report.

## Team

| Name | Stage 1 question | Stage 2 work |
|---|---|---|
| Devansh Vajpayee | Q1: home advantage in cards | ML-1: expected-cards model |
| Daksh | Q2: "Fergie time" added time | ML-2: referee review list |
| Khoi | Q3: crowd effect (COVID natural experiment) | ML-4: crowd size vs refereeing |
| Mahesh | Q4: referee consistency | ML-3: referee styles (clustering) |
| Burak | Q5: big-club treatment ("VARdrid") | ML-5: VAR before and after |

## Key finding 1: away teams get more cards

Away teams get more cards than home teams in all 14 leagues. The gap runs from +0.16 cards per match in Türkiye to +0.53 in Greece.

![Average cards per match, home vs away, by league](images/fig01-home-away-card-gap.png)

A gap doesn't prove bias. Away teams may simply foul more or play a different style. Khoi's crowd analysis and Daksh's cards-per-foul check try to separate these.

## Key finding 2: a short list of referees to review

We built an expected-cards model, then compared each referee with it. Each dot is one referee. Dots outside the lines have more cards than expected, or fewer.

![Funnel plot of referee excess cards against games refereed](images/fig02-referee-funnel-plot.png)

- **70 of 540** referees (with 20 or more games) fall outside the 95% limits. Chance alone would give about 27.
- **10** fall outside the stricter 99.8% limits. Chance alone would give about 1.
- Those 10 are the first referees to review.

A flag starts a review. It doesn't prove misconduct.

## Other results

- **Expected-cards model (ML-1):** the boosted model beats a league-average guess by 5.6% on the 2023–2025 seasons. A simple Poisson model is almost as good, so it's a fair choice for explaining results.
- **Referee styles (ML-3):** referees don't split into clear groups. Leagues do differ in their mix.
- **Crowd size (ML-4):** once fans are in the stands, a bigger crowd doesn't widen the home–away gap.
- **VAR (ML-5):** no clear change after VAR in penalties, red cards, the home–away gap or the big-club gap. The confidence intervals include zero.

## Data

- **Transfermarkt** match, club and referee data, from the dcaribou/transfermarkt-datasets project. This covers most questions.
- **StatsBomb open data**, from github.com/statsbomb/open-data. Used only where fouls are needed. It covers a limited set of competitions and seasons, so we don't generalise from it.

Stage 1 cleans both sources and writes four curated tables. Stage 2 builds features on top of them. The notebook includes a data dictionary and a before-and-after count for the cleaning.

## Files

- `QST1-FairGame-Measuring-Referee-Decisions-in-Football.ipynb`: the combined notebook, with outputs saved. It has 16 charts.
- `FairGame-Report.pdf`: the written report.
- `images/`: the two charts above, exported from the notebook.

## Re-running the notebook

1. Start a Dataproc cluster with PySpark and JupyterLab, in a project that can read the team's Cloud Storage bucket.
2. Open the notebook in JupyterLab.
3. Choose **Restart Kernel and Run All Cells**. The first cells load the tables once, and the rest runs from them.

The run reads the team's bucket, so you need access to it. A single-node cluster with 8 vCPUs and 64 GB memory was enough.

## Limits

- All results are associations. None of them proves cause.
- The expected-cards model includes each referee's past average, so it may absorb some of the referee effect. That makes the review list conservative.
- The VAR estimates sit close to the edge of significance, and the start dates for each league should be checked against official sources.
- StatsBomb covers only some competitions, so foul-based results are limited to those.

## AI disclosure

Claude (Anthropic) helped with the design, brainstorming and debugging of the notebooks and the write-up. Each team member's section lists their own AI use in the notebook.
