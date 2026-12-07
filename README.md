# Which Grand Slam Is Hardest to Win?

SDS 365 Sports Analytics final project: Kate Liu, Claire Roberts, Joey Vo, Disha Raj

Using 4,978 men's Grand Slam main-draw matches (2016 to June 2026), we model whether the higher-ranked player wins with logistic regression (ranking, Slam, round, fatigue, weather and a ranking × Slam interaction) and rank the Slams by difficulty. The US Open comes out hardest, followed by Wimbledon, Roland Garros and the Australian Open.

## Files
- `grand_slam_code.Rmd` — all code for the project; knit it to reproduce every table and figure in the report.
- `grand_slam_code.html` — the knitted output.
- `data_raw/` — inputs, saved locally:
  - `atp_matches_2010.csv` … `atp_matches_2026.csv`: Jeff Sackmann's tennis_atp match files (fork: github.com/Kadantte/tennis_atp, through June 2026). 2016–2026 are the analysis sample; 2010–2015 only warm up the Elo ratings.
  - `weather_part1-4.txt`: Open-Meteo historical daily weather for each tournament (T = max temperature °C, H = mean relative humidity %, P = precipitation mm, W = max wind km/h).

## Run it
```r
install.packages(c("tidyverse", "sandwich", "lmtest", "pROC", "knitr", "kableExtra", "rmarkdown"))
rmarkdown::render("grand_slam_code.Rmd")
```
The Elo section takes a few minutes the first time and is cached afterwards.
