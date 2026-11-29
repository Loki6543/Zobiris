# Zobiris live prediction panel

Updated 2026-11-29 22:39 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2100 predictions logged; 4020 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 525 | 0.252 | 0.246 | -0.020 |
| panel-logit-v3 | 1d | 1d | beats BTC | 525 | 0.250 | 0.250 | -0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 525 | 0.026 | 0.046 | +0.436 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 525 | 0.177 | 0.239 | +0.263 |
| panel-logit-v3 | 1d | 1d | range widens | 525 | 0.206 | 0.250 | +0.174 |
| panel-logit-v3 | 1d | 1d | shape | 525 | 0.736 | 0.742 | +0.009 |
| panel-logit-v3 | 1d | 1d | volume rises | 525 | 0.206 | 0.251 | +0.178 |
| panel-logit-v3 | 1d | 7d | closes higher | 435 | 0.243 | 0.198 | -0.227 |
| panel-logit-v3 | 1d | 7d | beats BTC | 435 | 0.231 | 0.244 | +0.051 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 435 | 0.114 | 0.178 | +0.361 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 435 | 0.159 | 0.255 | +0.376 |
| panel-logit-v3 | 1d | 7d | range widens | 435 | 0.235 | 0.254 | +0.073 |
| panel-logit-v3 | 1d | 7d | shape | 435 | 0.799 | 0.802 | +0.004 |
| panel-logit-v3 | 1d | 7d | volume rises | 435 | 0.220 | 0.246 | +0.107 |
| panel-logit-v3 | 4h | 24h | closes higher | 1485 | 0.275 | 0.248 | -0.108 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1485 | 0.268 | 0.247 | -0.085 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1485 | 0.027 | 0.049 | +0.440 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1485 | 0.191 | 0.234 | +0.183 |
| panel-logit-v3 | 4h | 24h | range widens | 1485 | 0.233 | 0.252 | +0.076 |
| panel-logit-v3 | 4h | 24h | shape | 1485 | 0.727 | 0.736 | +0.012 |
| panel-logit-v3 | 4h | 24h | volume rises | 1485 | 0.232 | 0.251 | +0.076 |
| panel-logit-v3 | 4h | 4h | closes higher | 1515 | 0.260 | 0.250 | -0.039 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1515 | 0.256 | 0.249 | -0.027 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1515 | 0.008 | 0.012 | +0.294 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1515 | 0.085 | 0.111 | +0.234 |
| panel-logit-v3 | 4h | 4h | range widens | 1515 | 0.230 | 0.252 | +0.086 |
| panel-logit-v3 | 4h | 4h | shape | 1515 | 0.655 | 0.681 | +0.038 |
| panel-logit-v3 | 4h | 4h | volume rises | 1515 | 0.231 | 0.252 | +0.083 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-29 16:00 | 0.145327 | 6% | 19% | 78% | 65% | 25% | 30% | trend down 54% |
| AVAX | 11-29 16:00 | 6.487 | 3% | 15% | 61% | 46% | 35% | 39% | range 45% |
| COMP | 11-29 16:00 | 18.15 | 42% | 5% | 60% | 55% | 37% | 43% | trend down 32% |
| DOGE | 11-29 16:00 | 0.0580137 | 8% | 8% | 69% | 68% | 30% | 28% | trend down 40% |
| DOT | 11-29 16:00 | 0.6411 | 4% | 28% | 65% | 77% | 28% | 31% | trend down 40% |
| ETH | 11-29 16:00 | 1667.14 | 5% | 10% | 58% | 59% | 29% | 36% | range 53% |
| HBAR | 11-29 16:00 | 0.05271 | 13% | 7% | 66% | 58% | 36% | 36% | trend down 42% |
| LINK | 11-29 16:00 | 9.27132 | 18% | 7% | 71% | 64% | 35% | 39% | trend down 41% |
| LTC | 11-29 16:00 | 43.89 | 12% | 7% | 57% | 61% | 30% | 40% | range 36% |
| NEAR | 11-29 16:00 | 2.9984 | 6% | 11% | 51% | 56% | 28% | 29% | range 37% |
| SOL | 11-29 16:00 | 72.21 | 18% | 14% | 70% | 69% | 37% | 34% | trend down 34% |
| SUI | 11-29 16:00 | 0.6619 | 4% | 17% | 64% | 56% | 30% | 32% | trend down 51% |
| TON | 11-29 16:00 | 0.98 | 10% | 6% | 60% | 56% | 28% | 23% | trend down 40% |
| XRP | 11-29 16:00 | 0.94764 | 9% | 7% | 74% | 64% | 38% | 47% | range 44% |
| ZEC | 11-29 16:00 | 755.38 | 5% | 8% | 35% | 51% | 38% | 38% | range 58% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-28 00:00 | 0.145578 | 37% | 60% | 52% | 50% | 39% | 39% | breakdown 28% |
| AVAX | 11-28 00:00 | 6.458 | 30% | 70% | 65% | 62% | 52% | 57% | range 24% |
| COMP | 11-28 00:00 | 17.87 | 66% | 45% | 72% | 61% | 36% | 34% | breakdown 26% |
| DOGE | 11-28 00:00 | 0.0567153 | 24% | 62% | 52% | 44% | 29% | 26% | breakdown 28% |
| DOT | 11-28 00:00 | 0.6411 | 28% | 67% | 49% | 45% | 41% | 28% | breakdown 26% |
| ETH | 11-28 00:00 | 1646.06 | 36% | 63% | 64% | 60% | 46% | 53% | breakdown 30% |
| HBAR | 11-28 00:00 | 0.05227 | 29% | 57% | 49% | 37% | 44% | 32% | breakdown 29% |
| LINK | 11-28 00:00 | 9.03429 | 55% | 58% | 45% | 43% | 49% | 49% | breakdown 28% |
| LTC | 11-28 00:00 | 43.78 | 44% | 40% | 48% | 46% | 29% | 41% | range 38% |
| NEAR | 11-28 00:00 | 2.9682 | 31% | 59% | 54% | 33% | 42% | 43% | range 26% |
| SOL | 11-28 00:00 | 70.48 | 39% | 59% | 62% | 54% | 37% | 42% | range 29% |
| SUI | 11-28 00:00 | 0.6551 | 40% | 52% | 60% | 56% | 61% | 50% | range 30% |
| TON | 11-28 00:00 | 0.957 | 28% | 75% | 60% | 50% | 40% | 41% | breakdown 29% |
| XRP | 11-28 00:00 | 0.93924 | 27% | 68% | 53% | 44% | 35% | 35% | range 28% |
| ZEC | 11-28 00:00 | 719.49 | 25% | 62% | 48% | 25% | 54% | 54% | range 23% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
