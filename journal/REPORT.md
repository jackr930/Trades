# Forward journal report

Scored from `journal/recommendations.csv` with prices through 2026-12-10.

Outcome of a recommendation: the symbol's return from the next session's open to the close 5 or 21 sessions later, minus SPY's return over the same window. Outcomes are averaged within each day first (symbols move together), and only days at least one horizon apart are used, so every observation is independent. Each experiment is scored on its own. Outcomes are before trading costs and taxes, and SPY's own rows are left out (against itself its excess is always zero).

## Experiment `c19ae262d0b0`

25 sessions recorded (2026-10-05 to 2026-12-03), 200 rows; code version(s) `b49dc0a0f680`, `1f0b53c4f97d`, `d5ff50f30504`.

### 5-session horizon

175 of 200 rows have a finished window.

| Label | Independent days | Mean excess vs SPY | Hit rate vs SPY | t-stat |
| --- | --- | --- | --- | --- |
| Strong buy | 8 | -0.86% | 38% | -1.86 |
| Buy | 7 | +0.53% | 43% | 1.00 |
| Neutral | 8 | +0.79% | 62% | 0.97 |

| Strategy | Bullish: days | Bullish: mean excess | Not bullish: days | Not bullish: mean excess |
| --- | --- | --- | --- | --- |
| bollinger_reversion | 8 | -1.40% | 8 | +0.02% |
| donchian_breakout | 8 | -0.36% | 8 | -0.54% |
| faber_trend | 8 | -0.16% | 8 | -0.91% |
| ma_crossover | 8 | -0.70% | 8 | +0.71% |
| rsi2_reversion | 7 | -2.44% | 8 | -0.29% |
| tsmom | 8 | -0.72% | 8 | +0.36% |
| xs_momentum | 8 | +1.23% | 8 | -1.22% |

> **Too early to conclude anything.** Some rows above rest on fewer than 60 independent observations. With so few, an average can easily be large and still be luck: a t-statistic below about 2 (or 3, given how many numbers this report shows) is no evidence of skill, and even a large one can flip as more days arrive.

### 21-session horizon

126 of 200 rows have a finished window.

| Label | Independent days | Mean excess vs SPY | Hit rate vs SPY | t-stat |
| --- | --- | --- | --- | --- |
| Strong buy | 2 | -3.07% | 50% | -0.93 |
| Buy | 2 | -1.54% | 50% | -0.60 |
| Neutral | 2 | +5.14% | 100% | 1.48 |

| Strategy | Bullish: days | Bullish: mean excess | Not bullish: days | Not bullish: mean excess |
| --- | --- | --- | --- | --- |
| bollinger_reversion | 2 | -0.20% | 2 | -1.28% |
| donchian_breakout | 2 | -2.31% | 2 | +0.97% |
| faber_trend | 2 | -1.14% | 2 | -0.97% |
| ma_crossover | 2 | -2.81% | 2 | +5.14% |
| rsi2_reversion | 2 | -1.19% | 2 | -0.52% |
| tsmom | 2 | -2.88% | 2 | +3.25% |
| xs_momentum | 2 | +3.97% | 2 | -3.94% |

> **Too early to conclude anything.** Some rows above rest on fewer than 60 independent observations. With so few, an average can easily be large and still be luck: a t-statistic below about 2 (or 3, given how many numbers this report shows) is no evidence of skill, and even a large one can flip as more days arrive.
