# Forward journal report

Scored from `journal/recommendations.csv` with prices through 2026-12-07.

Outcome of a recommendation: the symbol's return from the next session's open to the close 5 or 21 sessions later, minus SPY's return over the same window. Outcomes are averaged within each day first (symbols move together), and only days at least one horizon apart are used, so every observation is independent. Each experiment is scored on its own. Outcomes are before trading costs and taxes, and SPY's own rows are left out (against itself its excess is always zero).

## Experiment `c19ae262d0b0`

25 sessions recorded (2026-10-05 to 2026-12-03), 200 rows; code version(s) `b49dc0a0f680`, `1f0b53c4f97d`, `d5ff50f30504`.

### 5-session horizon

168 of 200 rows have a finished window.

| Label | Independent days | Mean excess vs SPY | Hit rate vs SPY | t-stat |
| --- | --- | --- | --- | --- |
| Strong buy | 7 | -1.14% | 29% | -2.65 |
| Buy | 6 | +0.63% | 50% | 1.03 |
| Neutral | 7 | +0.90% | 71% | 0.96 |

| Strategy | Bullish: days | Bullish: mean excess | Not bullish: days | Not bullish: mean excess |
| --- | --- | --- | --- | --- |
| bollinger_reversion | 7 | -1.47% | 7 | -0.36% |
| donchian_breakout | 7 | -0.66% | 7 | -0.67% |
| faber_trend | 7 | -0.33% | 7 | -1.04% |
| ma_crossover | 7 | -0.92% | 7 | +0.78% |
| rsi2_reversion | 6 | -3.05% | 7 | -0.37% |
| tsmom | 7 | -0.95% | 7 | +0.41% |
| xs_momentum | 7 | +1.03% | 7 | -1.36% |

> **Too early to conclude anything.** Some rows above rest on fewer than 60 independent observations. With so few, an average can easily be large and still be luck: a t-statistic below about 2 (or 3, given how many numbers this report shows) is no evidence of skill, and even a large one can flip as more days arrive.

### 21-session horizon

105 of 200 rows have a finished window.

| Label | Independent days | Mean excess vs SPY | Hit rate vs SPY | t-stat |
| --- | --- | --- | --- | --- |
| Strong buy | 2 | -3.07% | 50% | -0.93 |
| Buy | 2 | -1.54% | 50% | -0.60 |
| Neutral | 2 | +4.94% | 100% | 1.35 |

| Strategy | Bullish: days | Bullish: mean excess | Not bullish: days | Not bullish: mean excess |
| --- | --- | --- | --- | --- |
| bollinger_reversion | 2 | -0.20% | 2 | -1.34% |
| donchian_breakout | 2 | -2.40% | 2 | +0.97% |
| faber_trend | 2 | -1.14% | 2 | -1.07% |
| ma_crossover | 2 | -2.81% | 2 | +4.94% |
| rsi2_reversion | 2 | -1.19% | 2 | -0.58% |
| tsmom | 2 | -2.88% | 2 | +3.05% |
| xs_momentum | 2 | +3.97% | 2 | -3.98% |

> **Too early to conclude anything.** Some rows above rest on fewer than 60 independent observations. With so few, an average can easily be large and still be luck: a t-statistic below about 2 (or 3, given how many numbers this report shows) is no evidence of skill, and even a large one can flip as more days arrive.
