# NFL touchdown forecasts | Power BI

Can recent player usage improve on the historical touchdown rate for a player's position? Across 33,214 player-games, the model selected before each test season lowered Brier score by 10.3%. It improved on the baseline in every season. The biggest relative gain was 11.3% in 2023, when boosted trees were selected.

![Five-season forecast evaluation](results.svg)

## Explore the results

- **Browser:** Download [Preview.html](Preview.html) and open it locally. Select any season to update the totals and table. This self-contained companion uses the same data as the Power BI report.
- **Power BI Desktop:** Extract the project or clone the repository. Keep both Touchdowns folders alongside [Touchdowns.pbip](Touchdowns.pbip). Open the PBIP in a current Windows version of Power BI Desktop with project support enabled. Choose Home → Refresh to load the embedded Power Query table. Use the Season filter to explore individual years. Save a copy as PBIX if desired.
- **Validation:** The report definitions were checked against Microsoft's JSON schemas and totals were compared with the original notebook. Desktop rendering and refresh remain unverified.

## What the model predicts

A positive outcome means a quarterback, running back, wide receiver or tight end scored at least one rushing or receiving touchdown in a regular-season game with an offensive snap. Passing touchdowns alone do not count. The model uses earlier games to measure workload, including targets, receiving yards and snap share.

The validation season immediately preceding each test season determined the model choice. For example, the 2025 random forest was selected using 2024 results. Each model competed against a baseline using historical scoring by position. This estimates performance on future games for players who participate. It does not forecast playing time or guarantee future results.

## Data and calculations

[Notebook and saved results](https://github.com/nico4040/sports-analytics-portfolio/blob/90df052095d8d8a5703fabecc4b131db6384fbb5/notebooks/nfl_touchdown_model.ipynb) · [Five-season data](seasons.csv) · [DAX and Power Query](Touchdowns.SemanticModel/model.bim)

The data come from nflverse through my Python notebook. For each test year, take the position baseline and the row marked Selected in the full results table. Check that both rows have the same player-game count. The CSV, Power Query table and HTML contain snapshots of those five pairs, rounded to five decimal places. Refresh reloads these stored values. It does not retrain the models or fetch new games.

Brier score is mean squared probability error. Log loss penalizes confident misses more heavily. Lower is better for both. The DAX measures weight each season's score by player-games before calculating relative improvement as (baseline − selected) / baseline. A 10.3% reduction in Brier score does not mean 10.3% more touchdowns were predicted correctly.
