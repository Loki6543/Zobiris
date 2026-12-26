# Zobiris live prediction panel

Updated 2026-12-26 05:42 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3375 predictions logged; 6570 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 930 | 0.256 | 0.249 | -0.028 |
| panel-logit-v3 | 1d | 1d | beats BTC | 930 | 0.253 | 0.250 | -0.014 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 930 | 0.052 | 0.074 | +0.292 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 930 | 0.152 | 0.206 | +0.260 |
| panel-logit-v3 | 1d | 1d | range widens | 930 | 0.210 | 0.250 | +0.159 |
| panel-logit-v3 | 1d | 1d | shape | 930 | 0.716 | 0.727 | +0.015 |
| panel-logit-v3 | 1d | 1d | volume rises | 930 | 0.207 | 0.250 | +0.175 |
| panel-logit-v3 | 1d | 7d | closes higher | 840 | 0.249 | 0.220 | -0.130 |
| panel-logit-v3 | 1d | 7d | beats BTC | 840 | 0.258 | 0.269 | +0.040 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 840 | 0.144 | 0.194 | +0.259 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 840 | 0.191 | 0.255 | +0.249 |
| panel-logit-v3 | 1d | 7d | range widens | 840 | 0.218 | 0.252 | +0.132 |
| panel-logit-v3 | 1d | 7d | shape | 840 | 0.800 | 0.802 | +0.002 |
| panel-logit-v3 | 1d | 7d | volume rises | 840 | 0.214 | 0.246 | +0.131 |
| panel-logit-v3 | 4h | 24h | closes higher | 2355 | 0.275 | 0.250 | -0.098 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2355 | 0.269 | 0.249 | -0.079 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2355 | 0.058 | 0.080 | +0.277 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2355 | 0.160 | 0.198 | +0.193 |
| panel-logit-v3 | 4h | 24h | range widens | 2355 | 0.231 | 0.252 | +0.081 |
| panel-logit-v3 | 4h | 24h | shape | 2355 | 0.745 | 0.747 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2355 | 0.233 | 0.251 | +0.074 |
| panel-logit-v3 | 4h | 4h | closes higher | 2385 | 0.259 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2385 | 0.254 | 0.250 | -0.018 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2385 | 0.018 | 0.022 | +0.220 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2385 | 0.072 | 0.089 | +0.198 |
| panel-logit-v3 | 4h | 4h | range widens | 2385 | 0.229 | 0.251 | +0.086 |
| panel-logit-v3 | 4h | 4h | shape | 2385 | 0.662 | 0.679 | +0.026 |
| panel-logit-v3 | 4h | 4h | volume rises | 2385 | 0.222 | 0.250 | +0.111 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-26 00:00 | 0.128323 | 2% | 22% | 37% | 43% | 46% | 40% | range 62% |
| AVAX | 12-26 00:00 | 5.795 | 7% | 22% | 39% | 32% | 60% | 53% | range 37% |
| COMP | 12-26 00:00 | 10.14 | 14% | 9% | 56% | 53% | 56% | 54% | range 42% |
| DOGE | 12-26 00:00 | 0.0492634 | 8% | 20% | 49% | 60% | 50% | 51% | range 49% |
| DOT | 12-26 00:00 | 0.5508 | 11% | 28% | 45% | 50% | 63% | 56% | range 38% |
| ETH | 12-26 00:00 | 1561.4 | 13% | 13% | 27% | 35% | 55% | 55% | range 70% |
| HBAR | 12-26 00:00 | 0.04693 | 12% | 13% | 42% | 37% | 50% | 43% | range 42% |
| LINK | 12-26 00:00 | 7.83082 | 12% | 20% | 43% | 44% | 56% | 66% | range 45% |
| LTC | 12-26 00:00 | 41.67 | 7% | 24% | 54% | 61% | 52% | 52% | range 45% |
| NEAR | 12-26 00:00 | 2.2449 | 11% | 27% | 59% | 59% | 41% | 41% | range 48% |
| SOL | 12-26 00:00 | 59.92 | 8% | 16% | 27% | 38% | 36% | 45% | range 48% |
| SUI | 12-26 00:00 | 0.5783 | 7% | 27% | 54% | 54% | 41% | 39% | range 44% |
| TON | 12-26 00:00 | 0.725 | 4% | 24% | 56% | 50% | 48% | 43% | range 46% |
| XRP | 12-26 00:00 | 0.80315 | 8% | 14% | 31% | 46% | 37% | 28% | range 53% |
| ZEC | 12-26 00:00 | 799.31 | 11% | 2% | 39% | 26% | 48% | 44% | range 63% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-25 00:00 | 0.130608 | 54% | 39% | 50% | 51% | 50% | 46% | range 28% |
| AVAX | 12-25 00:00 | 5.934 | 49% | 38% | 50% | 42% | 46% | 38% | range 28% |
| COMP | 12-25 00:00 | 10.15 | 61% | 23% | 56% | 53% | 55% | 78% | range 33% |
| DOGE | 12-25 00:00 | 0.0502453 | 39% | 22% | 29% | 22% | 42% | 37% | range 49% |
| DOT | 12-25 00:00 | 0.5609 | 41% | 63% | 52% | 44% | 38% | 35% | breakdown 25% |
| ETH | 12-25 00:00 | 1587.9 | 73% | 17% | 33% | 39% | 53% | 51% | range 37% |
| HBAR | 12-25 00:00 | 0.04737 | 32% | 60% | 61% | 42% | 35% | 18% | breakdown 32% |
| LINK | 12-25 00:00 | 7.9479 | 72% | 28% | 59% | 44% | 57% | 59% | failed breakout 26% |
| LTC | 12-25 00:00 | 42.23 | 52% | 43% | 43% | 38% | 47% | 36% | range 31% |
| NEAR | 12-25 00:00 | 2.2549 | 44% | 56% | 56% | 41% | 46% | 43% | failed breakout 25% |
| SOL | 12-25 00:00 | 61.29 | 57% | 36% | 42% | 47% | 44% | 43% | range 32% |
| SUI | 12-25 00:00 | 0.5875 | 56% | 43% | 53% | 50% | 44% | 44% | failed breakout 27% |
| TON | 12-25 00:00 | 0.737 | 40% | 51% | 57% | 54% | 40% | 44% | range 32% |
| XRP | 12-25 00:00 | 0.81836 | 59% | 12% | 40% | 49% | 44% | 35% | range 42% |
| ZEC | 12-25 00:00 | 810.46 | 62% | 16% | 22% | 23% | 41% | 38% | range 33% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
