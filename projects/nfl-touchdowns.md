# NFL touchdown probability model

[Back to portfolio](../README.md) · [View the notebook and saved results](../notebooks/nfl_touchdown_model.ipynb)

Can a player’s recent workload predict a touchdown better than the historical scoring rate for his position? I used nflverse data from 2016–2025 to estimate the probability that a quarterback, running back, wide receiver, or tight end scores at least one rushing or receiving touchdown in a regular-season game where he plays an offensive snap.

## What I tested

I built features from earlier appearances, including targets, receiving yards, and offensive snap share. For each test season from 2021 through 2025, I used earlier seasons to fit models and select a forecast on validation data. I evaluated those forecasts against a position-only baseline and examined calibration, feature importance, and performance for rookies and veterans.

## Results

Across 33,214 test player-games, the annually selected model scored **0.12144** on Brier score, compared with **0.13537** for the position baseline. Lower scores mean more accurate probabilities. The selected approach improved on the baseline in all five seasons. Receiving yards over the previous 12 appearances were the most influential input in the notebook’s permutation check.

The notebook also tests neural-network width and early stopping. Those follow-up experiments reuse previously inspected seasons. The final section illustrates how to compare pregame probabilities with American odds. Its saved prices are a historical example.

## Run the analysis

Open the notebook in Colab to view the saved figures and tables. To rerun the historical analysis, run sections 1–8 in order. Set `USE_GOOGLE_DRIVE=False` for temporary storage. The first run downloads ten seasons of data.

For the optional section 9 demo, choose an upcoming regular-season game date in the season after the research sample and supply your own `ODDS_API_KEY` in Colab Secrets. The saved demo uses November 30, 2026.
