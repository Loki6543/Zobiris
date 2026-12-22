# Zobiris live prediction panel

Updated 2026-12-22 11:25 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3135 predictions logged; 6090 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 870 | 0.254 | 0.248 | -0.024 |
| panel-logit-v3 | 1d | 1d | beats BTC | 870 | 0.254 | 0.251 | -0.013 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 870 | 0.046 | 0.070 | +0.343 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 870 | 0.160 | 0.215 | +0.253 |
| panel-logit-v3 | 1d | 1d | range widens | 870 | 0.212 | 0.250 | +0.152 |
| panel-logit-v3 | 1d | 1d | shape | 870 | 0.725 | 0.734 | +0.012 |
| panel-logit-v3 | 1d | 1d | volume rises | 870 | 0.209 | 0.251 | +0.166 |
| panel-logit-v3 | 1d | 7d | closes higher | 780 | 0.244 | 0.214 | -0.138 |
| panel-logit-v3 | 1d | 7d | beats BTC | 780 | 0.257 | 0.274 | +0.062 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 780 | 0.130 | 0.185 | +0.295 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 780 | 0.192 | 0.255 | +0.245 |
| panel-logit-v3 | 1d | 7d | range widens | 780 | 0.214 | 0.251 | +0.145 |
| panel-logit-v3 | 1d | 7d | shape | 780 | 0.796 | 0.800 | +0.005 |
| panel-logit-v3 | 1d | 7d | volume rises | 780 | 0.207 | 0.245 | +0.155 |
| panel-logit-v3 | 4h | 24h | closes higher | 2175 | 0.273 | 0.249 | -0.098 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2175 | 0.270 | 0.250 | -0.080 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2175 | 0.051 | 0.075 | +0.324 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2175 | 0.168 | 0.206 | +0.186 |
| panel-logit-v3 | 4h | 24h | range widens | 2175 | 0.235 | 0.252 | +0.067 |
| panel-logit-v3 | 4h | 24h | shape | 2175 | 0.745 | 0.748 | +0.004 |
| panel-logit-v3 | 4h | 24h | volume rises | 2175 | 0.236 | 0.251 | +0.061 |
| panel-logit-v3 | 4h | 4h | closes higher | 2205 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2205 | 0.255 | 0.250 | -0.019 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2205 | 0.018 | 0.024 | +0.256 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2205 | 0.076 | 0.095 | +0.198 |
| panel-logit-v3 | 4h | 4h | range widens | 2205 | 0.230 | 0.251 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 2205 | 0.661 | 0.680 | +0.028 |
| panel-logit-v3 | 4h | 4h | volume rises | 2205 | 0.225 | 0.250 | +0.102 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-22 04:00 | 0.123167 | 2% | 29% | 52% | 52% | 48% | 56% | trend down 31% |
| AVAX | 12-22 04:00 | 5.65 | 4% | 29% | 61% | 62% | 55% | 60% | trend up 28% |
| COMP | 12-22 04:00 | 9.21 | 5% | 45% | 50% | 47% | 57% | 60% | range 40% |
| DOGE | 12-22 04:00 | 0.0470059 | 4% | 32% | 59% | 65% | 40% | 54% | trend down 34% |
| DOT | 12-22 04:00 | 0.5408 | 5% | 27% | 62% | 63% | 52% | 62% | trend up 28% |
| ETH | 12-22 04:00 | 1451.46 | 3% | 31% | 41% | 51% | 51% | 46% | range 43% |
| HBAR | 12-22 04:00 | 0.04442 | 5% | 52% | 66% | 65% | 39% | 46% | range 26% |
| LINK | 12-22 04:00 | 7.52166 | 8% | 26% | 66% | 66% | 47% | 63% | trend down 34% |
| LTC | 12-22 04:00 | 41.25 | 14% | 22% | 64% | 66% | 41% | 47% | trend down 31% |
| NEAR | 12-22 04:00 | 2.0936 | 4% | 57% | 50% | 52% | 57% | 64% | failed breakout 28% |
| SOL | 12-22 04:00 | 56.96 | 5% | 26% | 53% | 56% | 43% | 64% | trend down 33% |
| SUI | 12-22 04:00 | 0.5504 | 3% | 46% | 61% | 47% | 35% | 50% | trend down 30% |
| TON | 12-22 04:00 | 0.713 | 3% | 50% | 68% | 69% | 44% | 53% | trend up 25% |
| XRP | 12-22 04:00 | 0.7416 | 3% | 50% | 54% | 62% | 36% | 49% | range 26% |
| ZEC | 12-22 04:00 | 597.33 | 4% | 64% | 56% | 51% | 51% | 60% | failed breakout 23% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-21 00:00 | 0.125871 | 35% | 44% | 35% | 34% | 36% | 34% | range 47% |
| AVAX | 12-21 00:00 | 5.727 | 34% | 60% | 47% | 28% | 52% | 56% | failed breakout 26% |
| COMP | 12-21 00:00 | 9.42 | 14% | 38% | 33% | 31% | 53% | 65% | range 38% |
| DOGE | 12-21 00:00 | 0.0477062 | 33% | 41% | 49% | 34% | 38% | 37% | range 31% |
| DOT | 12-21 00:00 | 0.5517 | 22% | 51% | 37% | 34% | 53% | 56% | range 36% |
| ETH | 12-21 00:00 | 1485.48 | 46% | 37% | 38% | 35% | 45% | 50% | range 49% |
| HBAR | 12-21 00:00 | 0.04509 | 13% | 66% | 35% | 32% | 45% | 41% | range 32% |
| LINK | 12-21 00:00 | 7.69045 | 69% | 43% | 34% | 36% | 41% | 54% | range 25% |
| LTC | 12-21 00:00 | 41.66 | 48% | 36% | 27% | 28% | 46% | 46% | range 42% |
| NEAR | 12-21 00:00 | 2.1768 | 18% | 74% | 36% | 26% | 37% | 39% | breakdown 35% |
| SOL | 12-21 00:00 | 57.97 | 28% | 43% | 29% | 31% | 36% | 38% | range 61% |
| SUI | 12-21 00:00 | 0.5595 | 30% | 58% | 40% | 35% | 47% | 44% | range 37% |
| TON | 12-21 00:00 | 0.723 | 24% | 54% | 43% | 41% | 45% | 49% | range 48% |
| XRP | 12-21 00:00 | 0.75353 | 27% | 47% | 32% | 43% | 43% | 47% | range 45% |
| ZEC | 12-21 00:00 | 608.85 | 14% | 67% | 26% | 16% | 36% | 36% | range 34% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
