# Zobiris live prediction panel

Updated 2026-11-30 21:17 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2145 predictions logged; 4125 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 540 | 0.251 | 0.246 | -0.019 |
| panel-logit-v3 | 1d | 1d | beats BTC | 540 | 0.249 | 0.249 | -0.000 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 540 | 0.025 | 0.045 | +0.441 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 540 | 0.175 | 0.236 | +0.259 |
| panel-logit-v3 | 1d | 1d | range widens | 540 | 0.204 | 0.250 | +0.184 |
| panel-logit-v3 | 1d | 1d | shape | 540 | 0.730 | 0.738 | +0.011 |
| panel-logit-v3 | 1d | 1d | volume rises | 540 | 0.203 | 0.251 | +0.190 |
| panel-logit-v3 | 1d | 7d | closes higher | 450 | 0.244 | 0.201 | -0.212 |
| panel-logit-v3 | 1d | 7d | beats BTC | 450 | 0.232 | 0.246 | +0.057 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 450 | 0.119 | 0.180 | +0.338 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 450 | 0.160 | 0.255 | +0.373 |
| panel-logit-v3 | 1d | 7d | range widens | 450 | 0.235 | 0.253 | +0.071 |
| panel-logit-v3 | 1d | 7d | shape | 450 | 0.791 | 0.799 | +0.010 |
| panel-logit-v3 | 1d | 7d | volume rises | 450 | 0.219 | 0.245 | +0.107 |
| panel-logit-v3 | 4h | 24h | closes higher | 1530 | 0.274 | 0.248 | -0.104 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1530 | 0.270 | 0.247 | -0.089 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1530 | 0.027 | 0.048 | +0.442 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1530 | 0.188 | 0.230 | +0.182 |
| panel-logit-v3 | 4h | 24h | range widens | 1530 | 0.233 | 0.252 | +0.074 |
| panel-logit-v3 | 4h | 24h | shape | 1530 | 0.723 | 0.733 | +0.014 |
| panel-logit-v3 | 4h | 24h | volume rises | 1530 | 0.232 | 0.251 | +0.079 |
| panel-logit-v3 | 4h | 4h | closes higher | 1545 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1545 | 0.257 | 0.250 | -0.028 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1545 | 0.008 | 0.011 | +0.295 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1545 | 0.084 | 0.109 | +0.233 |
| panel-logit-v3 | 4h | 4h | range widens | 1545 | 0.231 | 0.252 | +0.084 |
| panel-logit-v3 | 4h | 4h | shape | 1545 | 0.655 | 0.680 | +0.038 |
| panel-logit-v3 | 4h | 4h | volume rises | 1545 | 0.231 | 0.251 | +0.083 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-30 16:00 | 0.142303 | 2% | 38% | 73% | 69% | 25% | 34% | trend down 46% |
| AVAX | 11-30 16:00 | 6.366 | 3% | 28% | 53% | 60% | 39% | 44% | range 39% |
| COMP | 11-30 16:00 | 17.59 | 6% | 29% | 66% | 55% | 32% | 45% | range 26% |
| DOGE | 11-30 16:00 | 0.0574302 | 4% | 16% | 66% | 64% | 34% | 41% | trend down 39% |
| DOT | 11-30 16:00 | 0.6336 | 2% | 44% | 62% | 66% | 32% | 31% | trend down 46% |
| ETH | 11-30 16:00 | 1620.99 | 1% | 38% | 59% | 56% | 50% | 57% | range 39% |
| HBAR | 11-30 16:00 | 0.0502 | 2% | 46% | 56% | 59% | 28% | 28% | trend down 35% |
| LINK | 11-30 16:00 | 8.98182 | 6% | 20% | 69% | 57% | 43% | 48% | range 34% |
| LTC | 11-30 16:00 | 42.68 | 4% | 24% | 47% | 60% | 30% | 34% | trend down 35% |
| NEAR | 11-30 16:00 | 2.9273 | 3% | 27% | 57% | 52% | 40% | 43% | trend down 37% |
| SOL | 11-30 16:00 | 70.25 | 2% | 31% | 66% | 72% | 36% | 53% | range 35% |
| SUI | 11-30 16:00 | 0.644 | 2% | 22% | 51% | 54% | 43% | 50% | trend down 36% |
| TON | 11-30 16:00 | 0.945 | 1% | 37% | 62% | 57% | 28% | 29% | trend down 52% |
| XRP | 11-30 16:00 | 0.92315 | 2% | 26% | 71% | 72% | 36% | 44% | range 39% |
| ZEC | 11-30 16:00 | 762.96 | 4% | 19% | 52% | 69% | 31% | 34% | trend down 49% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-29 00:00 | 0.144225 | 36% | 59% | 50% | 52% | 33% | 38% | breakdown 27% |
| AVAX | 11-29 00:00 | 6.384 | 22% | 64% | 54% | 56% | 42% | 42% | range 29% |
| COMP | 11-29 00:00 | 17.94 | 66% | 42% | 72% | 62% | 34% | 33% | breakdown 24% |
| DOGE | 11-29 00:00 | 0.0574406 | 29% | 48% | 52% | 41% | 26% | 24% | breakdown 28% |
| DOT | 11-29 00:00 | 0.6308 | 25% | 64% | 50% | 47% | 43% | 32% | breakdown 26% |
| ETH | 11-29 00:00 | 1654.33 | 31% | 59% | 54% | 57% | 39% | 44% | breakdown 27% |
| HBAR | 11-29 00:00 | 0.0521 | 35% | 46% | 43% | 38% | 43% | 40% | range 28% |
| LINK | 11-29 00:00 | 9.14434 | 58% | 46% | 53% | 45% | 42% | 48% | breakdown 24% |
| LTC | 11-29 00:00 | 43.63 | 41% | 32% | 44% | 44% | 31% | 44% | range 33% |
| NEAR | 11-29 00:00 | 2.9586 | 39% | 56% | 60% | 40% | 44% | 46% | range 25% |
| SOL | 11-29 00:00 | 71.31 | 52% | 47% | 56% | 57% | 37% | 48% | range 31% |
| SUI | 11-29 00:00 | 0.6561 | 29% | 48% | 49% | 51% | 45% | 42% | range 39% |
| TON | 11-29 00:00 | 0.98 | 41% | 56% | 58% | 57% | 36% | 39% | range 28% |
| XRP | 11-29 00:00 | 0.93844 | 32% | 55% | 51% | 50% | 36% | 45% | range 31% |
| ZEC | 11-29 00:00 | 751.22 | 42% | 36% | 52% | 30% | 50% | 52% | range 24% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
