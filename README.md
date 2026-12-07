# CFP-Prediction
---

## Background

A single bracket prediction hides how uncertain a tournament really is. In a 12-team playoff, one upset in the first round changes every matchup after it. Rather than picking one outcome, this project simulates the entire playoff many times and reports how often each team advances.

## Research Question

How likely is each team in the 2026 College Football Playoff to reach each round and win the national championship, given its strength relative to its opponents?

## Data and Methods

- **Team strength:** Adjusted Efficiency Margin (AdjEM), which is adjusted offensive efficiency minus adjusted defensive efficiency, taken from CollegeFootballRatings' 2026 Efficiency Tiers
- **Game probabilities:** A logistic function of the rating difference between two teams:

$$P(\text{Team 1 wins}) = \frac{1}{1 + e^{-\left(\frac{EM_1 - EM_2 + \tau}{\sigma}\right)}}$$

- **Scale parameter (σ = 6.488):** Calibrated so that the average AdjEM gap across eight expected first-round and quarterfinal matchups corresponds to the historical rate at which favorites win (74% of regular-season games since 2018)
- **Home-field advantage (τ = 0.780):** Calibrated from the historical 53% home-team win rate and applied only to first-round games, where the higher seed hosts. Quarterfinals, semifinals, and the championship are treated as neutral-site games.
- **Simulation:** 100,000 simulations of the full bracket, advancing winners round by round and recording how often each team reaches each stage
- **Software:** R

## Key Findings

- Georgia had the highest championship probability at 55.1%, followed by Notre Dame at 25.8% and Texas at 7.3%.
- Georgia and Notre Dame were also the most likely finalists, with 73.6% and 60.7% chances of reaching the championship game.
- Championship probability rose steeply with AdjEM. Georgia's rating advantage translated into a far larger edge in title odds than in any single game, because it had to keep winning across several rounds.
- The most probable bracket produced a Georgia over Notre Dame championship game.

## Limitations

The σ and τ parameters come from aggregate historical win-rate benchmarks rather than coefficients fit to game-level data, and the model has not yet been validated against actual outcomes. It also ignores injuries, player availability, coaching changes, and weather. Future versions could estimate the parameters from historical game-level data and evaluate predictive accuracy against real results.

## Skills Demonstrated

Probability modeling, logistic model calibration, Monte Carlo simulation, sports analytics, data visualization in R, technical writing
