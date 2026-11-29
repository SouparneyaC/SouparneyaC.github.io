+++
title = "Crowd belief compression in a live forecasting competition"
description = "A solo entry in a World Cup 2026 forecasting competition: the workflow that took each match's questions to data, models, a market check and a submitted probability."
+++

# Crowd belief compression in a live forecasting competition

> For every match, about fifteen questions had to be matched to data, priced, checked against the market and submitted before kickoff.

## Abstract and introduction

The Jump Probability Cup was a forecasting competition on SportsPredict that ran through the 2026 World Cup. Each match opened with about fifteen questions: who wins, whether both teams score, how many corners there are, whether a named player has a shot on target. Entrants gave a probability for each, and once the match was over the platform scored it against the rest of the field in Relative Brier Points (RBP).

The work was running the whole chain for every match, from the questions to the submitted numbers, before kickoff. First the match's questions were pulled from the platform and each one was matched to the data it needed. Then that data was collected: team and player records from ESPN, event data from StatsBomb, international results back to 1872 and live prices from the Smarkets exchange. Python and R scripts turned it into probabilities, with Elo ratings and goal models for results and goals, and count models for corners, shots and cards. Each number was then set against the exchange price, to see how far it sat from what traders believed, and I decided what to submit, usually moving close to the price where the market was deep. After the match every result was recorded, and costly misses were traced to their cause. In the knockout rounds all of this fitted into about four hours a match.

I built this workflow with Claude Code, which I used for research, data discovery, market analysis and auditing, and used Python and R for the data processing, statistical modelling and backtesting. I entered alone. Through the semifinals the work covered 90 matches and 993 questions, with positive points on 70.5% of them and about +3,905 RBP in total, and I finished 41st of about 4,100 entrants. The results tables, the core models and the paper are public.[^repo]

## Data

A question is a yes or no statement about one match, and the answer to it is a probability. In Brazil against Norway one question asked whether both teams would get at least one card. Brazil had averaged 1.75 cards over four games and Norway 0.5. Treating each team's cards as an independent Poisson count gives

\[
(1-e^{-1.75})(1-e^{-0.5}) = 0.325
\]

I submitted 0.33 and the crowd's average was 0.62. It did not happen, and the question scored +59.43, my best of the tournament.

Four outside sources fed the prices.

| Source | What I took from it | Size |
|---|---|---|
| ESPN match summaries | box scores, rosters, goal, card and substitution timelines | 102 matches |
| Smarkets exchange | live prices for results, totals, cards, corners and players | up to 26 markets a match |
| StatsBomb open data | event-level base rates from the 2018 and 2022 World Cups | 128 matches |
| International results since 1872 | team ratings | about 49,000 matches |

The sources do not count the same events the same way. On matches that both cover, ESPN records about 38% more shots on target, 30% more corners, 20% fewer fouls and 27% fewer yellow cards than StatsBomb. A count from one is never averaged with a count from the other.

## Literature review

The goal models follow two papers. Dixon and Coles model each team's goals as a Poisson count and correct the four low-scoring results, which independent counts get wrong.[^dixon] Hvattum and Arntzen turn the difference between two teams' Elo ratings into win, draw and loss probabilities with an ordered logit, and find that it beats simple baselines but not bookmakers.[^hvattum] That second result is why a market price, where one existed, came before my own model.

Two other results set limits. A logistic regression needs roughly 10 to 20 outcomes for each parameter it fits, which rules out large models on a few hundred questions.[^epv] And betting markets are known to overprice long shots,[^snowberg] which is the same direction as the error I found in this crowd, though nobody here had money at stake.

## Pricing a question

Each question was routed to one of four methods, in this order of preference.

| If | The price came from |
|---|---|
| an exchange quoted the question itself | the middle of the quote, nudged little or not at all |
| the named player had a two-sided market | that market, close to raw |
| only team markets existed | Poisson rates recovered from them, then the sum, threshold or head-to-head asked for |
| nothing was quoted | my models and base rates |

Market first was a measured choice. Over 505 past matches my match-result models had a mean Brier score of 0.582 against 0.567 for bookmaker odds (p = 0.021). The Brier score is the squared gap between a probability and what happened, so lower is better. The cost of this rule is that it caps the gain on a question where the model is right and the market is wrong.

For the models, each team carries an Elo rating built only from matches played before the one being priced. The rating gap feeds a Poisson regression of goals, a Dixon-Coles correction produces a grid of scorelines, and goal totals and both-teams-to-score are read off that grid. An ordered logit prices win, draw and loss directly. Corners, shots and offsides are treated as Poisson counts, and a comparison between two teams uses the Skellam distribution, the distribution of the difference between two such counts.

On top of the methods sat written rules, each traced to a result that went wrong. No forecast is ever 0% or 100%, after an early one at 100% lost. A count question never goes below 25%, after a Haiti offsides forecast near zero lost 42.56 points. Every number was written to a review file and read back before it was sent. That step was not enough: a transcription error, a missed deadline and a mapping slip together cost more than 140 points.

## An observation about the crowd

The platform shows the crowd's average once a question settles. On the 864 questions where I have both numbers, the crowd's average moved with mine, but less far:

\[
\text{crowd} = 0.503 + 0.60 \times (\text{mine} - 0.5), \qquad r = 0.83
\]

At 90% on my side, the fitted crowd average is about 74%.[^paperfit]

![Crowd average against my probability for 864 questions. The fitted line has slope 0.60, flatter than the line where the two are equal](/images/research/crowd-belief/crowd-vs-mine-light.svg)

This alone does not show who was right. An average of many people will tend to be less extreme than one of them. The better test is against what happened. I grouped the 863 questions with a recorded outcome by the crowd's average and counted how often each group came true.

| Crowd's average was | Questions | Average given | Happened |
|---|---|---|---|
| under 30% | 75 | 25% | 12% |
| 30 to 40% | 180 | 35% | 27% |
| 40 to 50% | 246 | 45% | 37% |
| 50 to 60% | 235 | 54% | 56% |
| 60 to 70% | 96 | 64% | 66% |
| 70% and up | 31 | 76% | 84% |

Below 50% the crowd was too high by 8 to 13 points in every group. Above 50% it was slightly too low, by more only in the smallest group. Regressing outcomes on the crowd's average gives a slope of 1.35, where a calibrated forecaster gives 1. The same regression on my numbers gives 0.98.

![Share of questions that happened against the probability given, for the crowd's average and for my forecasts, with the line of perfect calibration](/images/research/crowd-belief/calibration-light.svg)

My own forecasts were not clean at the top. In the group at 70% and up I averaged 78% and 69% happened.

## Learned models did not help

The obvious next step was to let a model combine my number with the crowd's. I tried it on group-stage questions, with a logistic regression and with gradient boosting on 19 inputs, validated first by training on earlier matches and testing on later ones, then by holding out whole matches.

| Validation | Model | Brier score | Copying the crowd |
|---|---|---|---|
| earlier to later | logistic regression | 0.2545 | 0.2157 |
| earlier to later | gradient boosting | 0.2227 | 0.2157 |
| whole matches held out | logistic regression | 0.2569 | 0.2139 |
| whole matches held out | gradient boosting | 0.2315 | 0.2139 |

All four did worse than submitting the crowd's average. A simpler recalibration of my own numbers could not be told apart from no correction at all, and made the later matches worse. With a few hundred questions from a few dozen matches there was not enough to learn from, so every submitted probability stayed hand-built.

Narrower models for five kinds of count and timing question were tested the same way, each with its pass mark written down before fitting. Shots on target and corners passed. Cards, offsides and first substitution timing failed.

## Results

| Date, 2026 | Rank | Entrants | Standing |
|---|---|---|---|
| 27 June | 200 | 3,564 | top 5.6% |
| 29 June | 177 | 3,628 | top 4.9% |
| 10 July | 43 | 3,879 | top 1.1% |
| final | 41 | about 4,100 | top 1.0% |

The best single match was Brazil against Norway, +179.26. The worst single question was Canada to have four or more shots on target against Morocco: I submitted 0.80 against a market price of 0.577, it did not happen, and it cost 80.83 points. Going that far above a liquid market was the mistake the market-first rule exists to prevent.

## Case studies

- [France against Morocco, quarterfinal](/research/crowd-belief-compression/france-morocco/): priced with no crowd average and no market for any question when pricing began.
- [England against France, third place play-off](/research/crowd-belief-compression/england-france-bronze/): a ten-goal match, the kind the model had already been shown to handle worst.

## Limitations

The points total overstates how far ahead of the crowd's average I was. The platform does not publish its formula, and in my results the 29 forecasts within half a point of the crowd's average still earned 2.92 points each. Measured directly on 863 questions, my Brier score was 0.2164 and the crowd average's was 0.2192, a small edge.

This is one tournament and about a thousand questions, which are not independent, since the questions on one match share its events. The public tables give both probabilities for 864 of them, and the totals above stop at the semifinals. Several rules rest on one to three matches. For part of the tournament the ratings did not include World Cup results, because the history file listed those scores as missing, and I corrected knockout matches by replaying them. The work had one author and no peer review.

[^repo]: [github.com/SouparneyaC/jtc-world-cup-forecasting](https://github.com/SouparneyaC/jtc-world-cup-forecasting). Data about other entrants is not published.
[^dixon]: Dixon, M.J. and Coles, S.G., "Modelling association football scores and inefficiencies in the football betting market," *Journal of the Royal Statistical Society C*, 1997.
[^hvattum]: Hvattum, L.M. and Arntzen, H., "Using ELO ratings for match result prediction in association football," *International Journal of Forecasting*, 2010.
[^epv]: Peduzzi, P. et al., "A simulation study of the number of events per variable in logistic regression analysis," *Journal of Clinical Epidemiology*, 1996.
[^snowberg]: Snowberg, E. and Wolfers, J., "Explaining the favorite-longshot bias: is it risk-love or misperceptions?" *Journal of Political Economy*, 2010.
[^paperfit]: The paper, which uses 844 questions, reports a slope of 0.61, an intercept of 0.504 and about 75% at 90%.
