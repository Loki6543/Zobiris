# Zobiris live prediction panel

Updated 2026-12-20 19:58 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3030 predictions logged; 5865 windows scored.

## Scorecard

Skill above 0 means the panel beat the base rate (how often the event happened in training). Below 20 scored windows a row is noise.

| Model | Chart | Horizon | Target | Scored | Brier | Base Brier | Skill |
|---|---|---|---|---:|---:|---:|---:|
| panel-logit-v1 | 1d | 1d | closes higher | 15 | 0.252 | 0.236 | -0.069 |
| panel-logit-v1 | 1d | 1d | beats BTC | 15 | 0.228 | 0.226 | -0.008 |
| panel-logit-v1 | 1d | 1d | new 7-day high | 15 | 0.003 | 0.027 | +0.899 |
| panel-logit-v1 | 1d | 1d | new 7-day low | 15 | 0.367 | 0.539 | +0.318 |
| panel-logit-v1 | 1d | 1d | range widens | 15 | 0.249 | 0.242 | -0.030 |
| panel-logit-v1 | 1d | 1d | shape | 15 | 0.729 | 0.698 | -0.044 |
| panel-logit-v1 | 1d | 1d | volume rises | 15 | 0.217 | 0.250 | +0.131 |
| panel-logit-v1 | 1d | 7d | closes higher | 15 | 0.177 | 0.189 | +0.063 |
| panel-logit-v1 | 1d | 7d | beats BTC | 15 | 0.203 | 0.232 | +0.128 |
| panel-logit-v1 | 1d | 7d | new 7-day high | 15 | 0.083 | 0.171 | +0.514 |
| panel-logit-v1 | 1d | 7d | new 7-day low | 15 | 0.099 | 0.255 | +0.612 |
| panel-logit-v1 | 1d | 7d | range widens | 15 | 0.187 | 0.259 | +0.281 |
| panel-logit-v1 | 1d | 7d | shape | 15 | 0.893 | 0.836 | -0.069 |
| panel-logit-v1 | 1d | 7d | volume rises | 15 | 0.190 | 0.248 | +0.234 |
| panel-logit-v1 | 4h | 24h | closes higher | 15 | 0.312 | 0.256 | -0.222 |
| panel-logit-v1 | 4h | 24h | beats BTC | 15 | 0.274 | 0.239 | -0.147 |
| panel-logit-v1 | 4h | 24h | new 7-day high | 15 | 0.002 | 0.038 | +0.939 |
| panel-logit-v1 | 4h | 24h | new 7-day low | 15 | 0.435 | 0.581 | +0.250 |
| panel-logit-v1 | 4h | 24h | range widens | 15 | 0.219 | 0.247 | +0.115 |
| panel-logit-v1 | 4h | 24h | shape | 15 | 0.782 | 0.735 | -0.064 |
| panel-logit-v1 | 4h | 24h | volume rises | 15 | 0.237 | 0.250 | +0.054 |
| panel-logit-v1 | 4h | 4h | closes higher | 15 | 0.267 | 0.253 | -0.057 |
| panel-logit-v1 | 4h | 4h | beats BTC | 15 | 0.255 | 0.237 | -0.073 |
| panel-logit-v1 | 4h | 4h | new 7-day high | 15 | 0.000 | 0.005 | +0.971 |
| panel-logit-v1 | 4h | 4h | new 7-day low | 15 | 0.008 | 0.002 | -2.312 |
| panel-logit-v1 | 4h | 4h | range widens | 15 | 0.251 | 0.237 | -0.056 |
| panel-logit-v1 | 4h | 4h | shape | 15 | 0.703 | 0.679 | -0.035 |
| panel-logit-v1 | 4h | 4h | volume rises | 15 | 0.254 | 0.243 | -0.042 |
| panel-logit-v3 | 1d | 1d | closes higher | 840 | 0.256 | 0.249 | -0.028 |
| panel-logit-v3 | 1d | 1d | beats BTC | 840 | 0.256 | 0.252 | -0.016 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 840 | 0.045 | 0.069 | +0.349 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 840 | 0.164 | 0.220 | +0.251 |
| panel-logit-v3 | 1d | 1d | range widens | 840 | 0.210 | 0.250 | +0.157 |
| panel-logit-v3 | 1d | 1d | shape | 840 | 0.723 | 0.733 | +0.014 |
| panel-logit-v3 | 1d | 1d | volume rises | 840 | 0.209 | 0.250 | +0.165 |
| panel-logit-v3 | 1d | 7d | closes higher | 750 | 0.243 | 0.211 | -0.149 |
| panel-logit-v3 | 1d | 7d | beats BTC | 750 | 0.256 | 0.272 | +0.057 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 750 | 0.126 | 0.182 | +0.308 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 750 | 0.192 | 0.255 | +0.246 |
| panel-logit-v3 | 1d | 7d | range widens | 750 | 0.212 | 0.251 | +0.154 |
| panel-logit-v3 | 1d | 7d | shape | 750 | 0.792 | 0.799 | +0.009 |
| panel-logit-v3 | 1d | 7d | volume rises | 750 | 0.205 | 0.245 | +0.161 |
| panel-logit-v3 | 4h | 24h | closes higher | 2085 | 0.275 | 0.250 | -0.102 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2085 | 0.272 | 0.250 | -0.085 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2085 | 0.049 | 0.073 | +0.333 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2085 | 0.173 | 0.211 | +0.179 |
| panel-logit-v3 | 4h | 24h | range widens | 2085 | 0.236 | 0.252 | +0.060 |
| panel-logit-v3 | 4h | 24h | shape | 2085 | 0.745 | 0.747 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2085 | 0.237 | 0.252 | +0.059 |
| panel-logit-v3 | 4h | 4h | closes higher | 2130 | 0.259 | 0.250 | -0.038 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2130 | 0.256 | 0.250 | -0.022 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2130 | 0.018 | 0.024 | +0.256 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2130 | 0.078 | 0.097 | +0.199 |
| panel-logit-v3 | 4h | 4h | range widens | 2130 | 0.231 | 0.251 | +0.082 |
| panel-logit-v3 | 4h | 4h | shape | 2130 | 0.660 | 0.680 | +0.029 |
| panel-logit-v3 | 4h | 4h | volume rises | 2130 | 0.226 | 0.251 | +0.098 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-20 12:00 | 0.132255 | 23% | 5% | 47% | 56% | 51% | 65% | range 37% |
| AVAX | 12-20 12:00 | 5.972 | 17% | 13% | 47% | 41% | 53% | 48% | range 35% |
| COMP | 12-20 12:00 | 10.07 | 3% | 27% | 54% | 63% | 52% | 56% | range 45% |
| DOGE | 12-20 12:00 | 0.0492026 | 7% | 14% | 37% | 46% | 41% | 48% | range 46% |
| DOT | 12-20 12:00 | 0.5858 | 24% | 9% | 68% | 68% | 51% | 47% | trend down 32% |
| ETH | 12-20 12:00 | 1532.51 | 8% | 5% | 28% | 38% | 39% | 36% | range 58% |
| HBAR | 12-20 12:00 | 0.04704 | 19% | 12% | 60% | 65% | 54% | 52% | range 39% |
| LINK | 12-20 12:00 | 7.89029 | 25% | 10% | 52% | 65% | 42% | 44% | range 30% |
| LTC | 12-20 12:00 | 43.68 | 49% | 2% | 59% | 68% | 47% | 35% | range 29% |
| NEAR | 12-20 12:00 | 2.3178 | 8% | 22% | 67% | 64% | 46% | 52% | range 28% |
| SOL | 12-20 12:00 | 59.95 | 16% | 8% | 54% | 65% | 39% | 49% | trend down 35% |
| SUI | 12-20 12:00 | 0.5924 | 11% | 11% | 50% | 57% | 55% | 59% | range 34% |
| TON | 12-20 12:00 | 0.756 | 6% | 12% | 57% | 60% | 42% | 36% | trend down 31% |
| XRP | 12-20 12:00 | 0.78017 | 6% | 10% | 55% | 68% | 43% | 48% | range 40% |
| ZEC | 12-20 12:00 | 670.58 | 8% | 21% | 54% | 64% | 35% | 42% | trend down 47% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-19 00:00 | 0.133517 | 78% | 17% | 44% | 51% | 38% | 44% | range 35% |
| AVAX | 12-19 00:00 | 6.14 | 70% | 14% | 38% | 43% | 42% | 45% | range 36% |
| COMP | 12-19 00:00 | 10.33 | 26% | 32% | 32% | 28% | 46% | 65% | range 46% |
| DOGE | 12-19 00:00 | 0.0501427 | 76% | 10% | 47% | 52% | 33% | 35% | range 34% |
| DOT | 12-19 00:00 | 0.5953 | 74% | 8% | 21% | 26% | 59% | 59% | range 36% |
| ETH | 12-19 00:00 | 1563.19 | 81% | 11% | 35% | 35% | 45% | 50% | range 56% |
| HBAR | 12-19 00:00 | 0.0486 | 50% | 19% | 39% | 29% | 39% | 35% | range 43% |
| LINK | 12-19 00:00 | 7.90466 | 86% | 20% | 34% | 44% | 44% | 61% | failed breakout 31% |
| LTC | 12-19 00:00 | 43.82 | 87% | 6% | 16% | 40% | 42% | 47% | failed breakout 50% |
| NEAR | 12-19 00:00 | 2.425 | 50% | 33% | 42% | 35% | 44% | 45% | range 30% |
| SOL | 12-19 00:00 | 60.25 | 77% | 12% | 25% | 38% | 39% | 48% | range 49% |
| SUI | 12-19 00:00 | 0.6098 | 71% | 24% | 43% | 55% | 40% | 41% | range 29% |
| TON | 12-19 00:00 | 0.766 | 58% | 22% | 38% | 47% | 40% | 52% | range 46% |
| XRP | 12-19 00:00 | 0.793 | 67% | 10% | 36% | 54% | 45% | 51% | range 49% |
| ZEC | 12-19 00:00 | 680.56 | 43% | 31% | 37% | 19% | 39% | 36% | range 26% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
