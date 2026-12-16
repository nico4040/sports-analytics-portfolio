# Nicholas Koch
### Sports analytics · Predictive modeling · Sports economics

I graduated from Berry College in December 2026 with a B.S. with Honors and a double major in Data Analytics and Economics. I use Python, R, and Power BI to study player performance and fan demand. I’m looking for opportunities in sports analytics, data science, and business intelligence.

[LinkedIn](https://www.linkedin.com/in/nicholas-koch-3a70501bb/) · [Published research](https://doi.org/10.1177/15586235261499115)

## Selected projects

| Project | Question | Work demonstrated |
| --- | --- | --- |
| [NFL touchdown model](projects/nfl-touchdowns.md) | How likely is a player to score a rushing or receiving touchdown? | Data preparation, lagged usage features, model comparison, calibration, and walk-forward evaluation |
| [NHL points model](projects/nhl-points.md) | How likely is a skater to record at least one point? | API data collection, rolling features, ensemble modeling, chronological evaluation, and reporting |
| [MLB home run model](projects/mlb-home-runs.md) | How likely is a starting hitter to homer? | Statcast features, pitcher matchups, regularized regression, calibration, and lineup-aware reporting |
| [Pirates attendance research](projects/pirates-attendance.md) | How are star players and promotions associated with attendance? | Sports economics, regression analysis, and communicating business implications |

## Featured: NFL touchdown probabilities

I tested whether recent workload helps predict player touchdowns. Across 33,214 player-games in five held-out seasons, the annually selected model improved Brier score by 10.3% over a position-only baseline. The notebook includes saved results, rookie and veteran comparisons, and a pregame odds example.

[Explore the Power BI dashboard](power-bi/NFL_Touchdowns/) · [Read the project](projects/nfl-touchdowns.md) · [View the notebook](notebooks/nfl_touchdown_model.ipynb)

![NFL touchdown forecast results](power-bi/NFL_Touchdowns/results.svg)

## Background

- **Honors thesis:** I defended *Three Essays on Baseball Economics*, covering MLB draft and signing decisions, Pittsburgh Pirates attendance, and Pride Nights across MLB.
- **Publication:** I coauthored a study of Pirates attendance with E. Frank Stephenson in the *International Journal of Sport Finance*.
- **Leadership:** I supervised game operations for Berry Athletics and played on the men’s tennis team.
- **Tools:** Python, R, Power BI, and Microsoft Excel.

## Running the projects

Download a notebook and open it in Google Colab with a CPU runtime. Read its settings before running all cells. Google Drive storage preserves downloaded data and forecast history between sessions. Optional odds comparisons require your own `ODDS_API_KEY` in Colab Secrets.

The notebooks contain the implementation; project pages explain the approach and limitations. The NFL notebook includes the tables and figures from the final project run.
