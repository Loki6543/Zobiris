# Zobiris live prediction panel

Updated 2026-12-04 20:43 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2280 predictions logged; 4395 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 600 | 0.250 | 0.246 | -0.013 |
| panel-logit-v3 | 1d | 1d | beats BTC | 600 | 0.251 | 0.251 | +0.002 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 600 | 0.034 | 0.053 | +0.366 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 600 | 0.169 | 0.230 | +0.265 |
| panel-logit-v3 | 1d | 1d | range widens | 600 | 0.208 | 0.250 | +0.170 |
| panel-logit-v3 | 1d | 1d | shape | 600 | 0.728 | 0.737 | +0.012 |
| panel-logit-v3 | 1d | 1d | volume rises | 600 | 0.207 | 0.251 | +0.176 |
| panel-logit-v3 | 1d | 7d | closes higher | 510 | 0.244 | 0.206 | -0.183 |
| panel-logit-v3 | 1d | 7d | beats BTC | 510 | 0.242 | 0.258 | +0.064 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 510 | 0.128 | 0.183 | +0.299 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 510 | 0.168 | 0.255 | +0.341 |
| panel-logit-v3 | 1d | 7d | range widens | 510 | 0.235 | 0.251 | +0.062 |
| panel-logit-v3 | 1d | 7d | shape | 510 | 0.781 | 0.793 | +0.015 |
| panel-logit-v3 | 1d | 7d | volume rises | 510 | 0.219 | 0.243 | +0.098 |
| panel-logit-v3 | 4h | 24h | closes higher | 1605 | 0.275 | 0.248 | -0.110 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1605 | 0.271 | 0.249 | -0.090 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1605 | 0.032 | 0.052 | +0.394 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1605 | 0.186 | 0.226 | +0.175 |
| panel-logit-v3 | 4h | 24h | range widens | 1605 | 0.231 | 0.252 | +0.081 |
| panel-logit-v3 | 4h | 24h | shape | 1605 | 0.734 | 0.741 | +0.009 |
| panel-logit-v3 | 4h | 24h | volume rises | 1605 | 0.233 | 0.251 | +0.074 |
| panel-logit-v3 | 4h | 4h | closes higher | 1620 | 0.258 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1620 | 0.258 | 0.250 | -0.031 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1620 | 0.010 | 0.014 | +0.302 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1620 | 0.081 | 0.106 | +0.236 |
| panel-logit-v3 | 4h | 4h | range widens | 1620 | 0.230 | 0.252 | +0.089 |
| panel-logit-v3 | 4h | 4h | shape | 1620 | 0.657 | 0.682 | +0.037 |
| panel-logit-v3 | 4h | 4h | volume rises | 1620 | 0.230 | 0.252 | +0.088 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-04 16:00 | 0.134768 | 0% | 44% | 20% | 30% | 54% | 69% | range 39% |
| AVAX | 12-04 16:00 | 5.932 | 1% | 35% | 21% | 21% | 58% | 56% | range 58% |
| COMP | 12-04 16:00 | 17.09 | 2% | 49% | 33% | 56% | 68% | 61% | range 33% |
| DOGE | 12-04 16:00 | 0.053938 | 1% | 27% | 21% | 21% | 42% | 61% | range 66% |
| DOT | 12-04 16:00 | 0.5737 | 1% | 44% | 25% | 17% | 47% | 60% | range 47% |
| ETH | 12-04 16:00 | 1546.16 | 1% | 34% | 22% | 14% | 73% | 76% | range 57% |
| HBAR | 12-04 16:00 | 0.04678 | 1% | 56% | 9% | 16% | 42% | 41% | range 41% |
| LINK | 12-04 16:00 | 8.2198 | 5% | 57% | 14% | 27% | 67% | 83% | range 47% |
| LTC | 12-04 16:00 | 37.95 | 2% | 68% | 24% | 38% | 52% | 66% | range 41% |
| NEAR | 12-04 16:00 | 3.2003 | 50% | 18% | 40% | 31% | 80% | 78% | failed breakout 36% |
| SOL | 12-04 16:00 | 62.04 | 0% | 62% | 14% | 22% | 53% | 66% | range 44% |
| SUI | 12-04 16:00 | 0.6074 | 1% | 24% | 25% | 28% | 57% | 77% | range 57% |
| TON | 12-04 16:00 | 0.793 | 0% | 88% | 32% | 12% | 60% | 69% | trend up 35% |
| XRP | 12-04 16:00 | 0.77389 | 0% | 96% | 28% | 42% | 46% | 53% | breakdown 64% |
| ZEC | 12-04 16:00 | 944.67 | 77% | 0% | 19% | 20% | 55% | 48% | range 36% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-03 00:00 | 0.140517 | 11% | 65% | 28% | 57% | 32% | 48% | failed breakout 36% |
| AVAX | 12-03 00:00 | 6.225 | 11% | 65% | 34% | 31% | 34% | 36% | breakdown 32% |
| COMP | 12-03 00:00 | 17.77 | 39% | 68% | 59% | 59% | 32% | 32% | failed breakout 37% |
| DOGE | 12-03 00:00 | 0.0562829 | 8% | 70% | 40% | 40% | 28% | 39% | breakdown 34% |
| DOT | 12-03 00:00 | 0.6383 | 5% | 59% | 22% | 21% | 17% | 14% | range 31% |
| ETH | 12-03 00:00 | 1611.36 | 9% | 55% | 18% | 36% | 32% | 41% | trend down 38% |
| HBAR | 12-03 00:00 | 0.04992 | 10% | 75% | 29% | 26% | 21% | 44% | breakdown 35% |
| LINK | 12-03 00:00 | 8.58917 | 15% | 78% | 37% | 47% | 37% | 61% | failed breakout 26% |
| LTC | 12-03 00:00 | 40.04 | 7% | 84% | 47% | 33% | 24% | 28% | breakdown 40% |
| NEAR | 12-03 00:00 | 3.4813 | 34% | 25% | 27% | 53% | 27% | 27% | range 25% |
| SOL | 12-03 00:00 | 68.65 | 8% | 59% | 26% | 48% | 18% | 23% | range 35% |
| SUI | 12-03 00:00 | 0.6493 | 6% | 66% | 36% | 27% | 24% | 15% | trend down 30% |
| TON | 12-03 00:00 | 0.865 | 6% | 89% | 51% | 50% | 48% | 53% | failed breakout 31% |
| XRP | 12-03 00:00 | 0.84927 | 14% | 86% | 46% | 63% | 55% | 65% | failed breakout 40% |
| ZEC | 12-03 00:00 | 943.35 | 72% | 5% | 16% | 45% | 56% | 66% | failed breakout 65% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
