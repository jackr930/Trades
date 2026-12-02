# Forward journal report

Scored from `journal/recommendations.csv` with prices through 2026-12-01.

Outcome of a recommendation: the symbol's return from the next session's open to the close 5 or 21 sessions later, minus SPY's return over the same window. Outcomes are averaged within each day first (symbols move together), and only days at least one horizon apart are used, so every observation is independent. Each experiment is scored on its own. Outcomes are before trading costs and taxes, and SPY's own rows are left out (against itself its excess is always zero).

## Experiment `c19ae262d0b0`

24 sessions recorded (2026-10-05 to 2026-11-27), 192 rows; code version(s) `b49dc0a0f680`, `1f0b53c4f97d`, `d5ff50f30504`.

### 5-session horizon

154 of 192 rows have a finished window.

| Label | Independent days | Mean excess vs SPY | Hit rate vs SPY | t-stat |
| --- | --- | --- | --- | --- |
| Strong buy | 6 | -0.86% | 33% | -2.22 |
| Buy | 6 | +0.63% | 50% | 1.03 |
| Neutral | 6 | +1.62% | 83% | 2.23 |

| Strategy | Bullish: days | Bullish: mean excess | Not bullish: days | Not bullish: mean excess |
| --- | --- | --- | --- | --- |
| bollinger_reversion | 6 | -1.33% | 6 | +0.34% |
| donchian_breakout | 6 | +0.06% | 6 | -0.34% |
| faber_trend | 6 | +0.08% | 6 | -0.65% |
| ma_crossover | 6 | -0.61% | 6 | +1.62% |
| rsi2_reversion | 5 | -3.49% | 6 | +0.12% |
| tsmom | 6 | -0.63% | 6 | +1.04% |
| xs_momentum | 6 | +1.69% | 6 | -1.08% |

> **Too early to conclude anything.** Some rows above rest on fewer than 60 independent observations. With so few, an average can easily be large and still be luck: a t-statistic below about 2 (or 3, given how many numbers this report shows) is no evidence of skill, and even a large one can flip as more days arrive.

### 21-session horizon

77 of 192 rows have a finished window.

| Label | Independent days | Mean excess vs SPY | Hit rate vs SPY | t-stat |
| --- | --- | --- | --- | --- |
| Strong buy | 1 | +0.21% | 100% | – |
| Buy | 1 | +1.05% | 100% | – |
| Neutral | 1 | +8.61% | 100% | – |

| Strategy | Bullish: days | Bullish: mean excess | Not bullish: days | Not bullish: mean excess |
| --- | --- | --- | --- | --- |
| bollinger_reversion | 1 | +6.62% | 1 | -0.50% |
| donchian_breakout | 1 | -3.60% | 1 | +8.38% |
| faber_trend | 1 | +0.35% | 1 | +8.61% |
| ma_crossover | 1 | +0.35% | 1 | +8.61% |
| rsi2_reversion | 1 | +4.64% | 1 | +1.01% |
| tsmom | 1 | +0.21% | 1 | +4.83% |
| xs_momentum | 1 | +7.42% | 1 | -0.82% |

> **Too early to conclude anything.** Some rows above rest on fewer than 60 independent observations. With so few, an average can easily be large and still be luck: a t-statistic below about 2 (or 3, given how many numbers this report shows) is no evidence of skill, and even a large one can flip as more days arrive.
