# Zobiris live prediction panel

Updated 2026-12-22 19:13 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3150 predictions logged; 6120 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 2190 | 0.273 | 0.248 | -0.099 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2190 | 0.270 | 0.250 | -0.081 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2190 | 0.051 | 0.075 | +0.324 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2190 | 0.167 | 0.205 | +0.185 |
| panel-logit-v3 | 4h | 24h | range widens | 2190 | 0.235 | 0.252 | +0.064 |
| panel-logit-v3 | 4h | 24h | shape | 2190 | 0.745 | 0.747 | +0.004 |
| panel-logit-v3 | 4h | 24h | volume rises | 2190 | 0.236 | 0.251 | +0.060 |
| panel-logit-v3 | 4h | 4h | closes higher | 2220 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2220 | 0.255 | 0.250 | -0.019 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2220 | 0.018 | 0.024 | +0.257 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2220 | 0.075 | 0.094 | +0.196 |
| panel-logit-v3 | 4h | 4h | range widens | 2220 | 0.230 | 0.251 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 2220 | 0.661 | 0.680 | +0.028 |
| panel-logit-v3 | 4h | 4h | volume rises | 2220 | 0.225 | 0.250 | +0.101 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-22 12:00 | 0.124044 | 6% | 19% | 61% | 65% | 48% | 51% | trend down 33% |
| AVAX | 12-22 12:00 | 5.615 | 7% | 24% | 58% | 68% | 57% | 50% | trend up 27% |
| COMP | 12-22 12:00 | 9.23 | 8% | 32% | 39% | 46% | 54% | 56% | range 43% |
| DOGE | 12-22 12:00 | 0.0476506 | 8% | 17% | 64% | 64% | 31% | 46% | trend down 40% |
| DOT | 12-22 12:00 | 0.5246 | 3% | 29% | 53% | 58% | 58% | 59% | range 32% |
| ETH | 12-22 12:00 | 1474.27 | 10% | 15% | 49% | 58% | 38% | 38% | range 36% |
| HBAR | 12-22 12:00 | 0.04443 | 6% | 41% | 65% | 69% | 40% | 48% | range 28% |
| LINK | 12-22 12:00 | 7.58078 | 11% | 18% | 74% | 69% | 38% | 51% | trend down 45% |
| LTC | 12-22 12:00 | 42.18 | 22% | 10% | 64% | 68% | 40% | 39% | trend down 31% |
| NEAR | 12-22 12:00 | 2.1042 | 3% | 45% | 55% | 57% | 48% | 55% | trend up 27% |
| SOL | 12-22 12:00 | 57.61 | 14% | 17% | 60% | 58% | 37% | 52% | trend down 35% |
| SUI | 12-22 12:00 | 0.5543 | 4% | 34% | 58% | 42% | 30% | 40% | trend down 38% |
| TON | 12-22 12:00 | 0.716 | 4% | 33% | 68% | 68% | 48% | 53% | trend up 28% |
| XRP | 12-22 12:00 | 0.74416 | 8% | 35% | 63% | 71% | 39% | 55% | trend down 26% |
| ZEC | 12-22 12:00 | 611 | 8% | 32% | 64% | 61% | 42% | 46% | range 29% |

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
