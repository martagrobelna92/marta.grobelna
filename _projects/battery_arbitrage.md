---
layout: page
title: Battery Arbitrage
description: Forecasting German day-ahead electricity prices and scheduling a battery against the forecast
img: assets/img/battery_card.png
importance: 3
category: free time
# Uncomment once the repository is public:
# github: https://github.com/martagrobelna92/battery-arbitrage
---

_Work in progress_

## The question

Electricity prices in Germany change a lot within a single day. In summer, solar power pushes them down around midday, and they climb again in the evening. A battery can earn money from this gap by charging when power is cheap and discharging when it is expensive. However, its schedule has to be fixed the day before, when the prices are not known yet. This project asks: how well can the prices be forecast, and how much money is a better forecast worth?

{% include figure.liquid loading="eager" path="assets/img/battery_price_shape.png" alt="Average electricity price by hour of the day, for summer and winter" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Average day-ahead price by hour, November 2024 to October 2026. Data: Bundesnetzagentur | SMARD.de
</div>

## Forecasting the prices

The forecasts use two years of hourly market data. For each day, a model sees only what is known before that day's auction: past prices, the official forecasts of electricity demand and of wind and solar generation, and the calendar. Every method was tested on each day from May to October 2026, and the models were retrained weekly. Their settings were chosen on earlier data.

| Method                                     | Mean absolute error (EUR/MWh) |
| :----------------------------------------- | ----------------------------: |
| Same hour last week                        |                          46.4 |
| Same hour yesterday                        |                          35.2 |
| Linear regression, recent data weighted up |                          19.8 |
| Gradient boosting                          |                          19.1 |

Both models reduce the error of the better simple rule, yesterday's prices, by about 45%. A Diebold-Mariano test confirms that this improvement is statistically significant. The small lead of gradient boosting over linear regression is not: it could be chance.

{% include figure.liquid loading="eager" path="assets/img/battery_forecast_week.png" alt="Actual prices and two forecasts for one week in June 2026" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    One week of the test period. Data: Bundesnetzagentur | SMARD.de
</div>

The week above also shows a weakness. On Sunday, 14 June, gradient boosting forecast a price of about −200 EUR/MWh, while the actual price was only slightly negative. The model had recently seen two extreme days, a Sunday and a public holiday, and expected the same again. Both models also forecast too low on average, because prices rose during 2026.

## Next steps

- **Battery scheduling.** A mixed-integer linear program decides when a battery with 1 MW of power and 2 MWh of storage charges and discharges.
- **The value of a forecast.** Each forecast is turned into a schedule and paid at the actual prices, to compare the earnings with those of a perfect forecast.
- **Guarantees against forecast errors.** The battery plays a game against an opponent that picks unfavorable prices within realistic limits. This connects the project to my research on [sequential decision-making]({{ '/projects/stochastic_games/' | relative_url }}).

## Technologies

Python, pandas, scikit-learn, statsmodels, CVXPY, HiGHS, pytest, Claude Code
