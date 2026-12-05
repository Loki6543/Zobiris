# Zobiris live prediction panel

Updated 2026-12-05 07:31 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2310 predictions logged; 4440 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 615 | 0.248 | 0.246 | -0.009 |
| panel-logit-v3 | 1d | 1d | beats BTC | 615 | 0.251 | 0.251 | +0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 615 | 0.034 | 0.054 | +0.375 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 615 | 0.174 | 0.239 | +0.270 |
| panel-logit-v3 | 1d | 1d | range widens | 615 | 0.216 | 0.251 | +0.136 |
| panel-logit-v3 | 1d | 1d | shape | 615 | 0.731 | 0.742 | +0.015 |
| panel-logit-v3 | 1d | 1d | volume rises | 615 | 0.211 | 0.251 | +0.158 |
| panel-logit-v3 | 1d | 7d | closes higher | 525 | 0.241 | 0.205 | -0.175 |
| panel-logit-v3 | 1d | 7d | beats BTC | 525 | 0.244 | 0.261 | +0.065 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 525 | 0.131 | 0.183 | +0.288 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 525 | 0.173 | 0.255 | +0.320 |
| panel-logit-v3 | 1d | 7d | range widens | 525 | 0.236 | 0.251 | +0.063 |
| panel-logit-v3 | 1d | 7d | shape | 525 | 0.782 | 0.793 | +0.014 |
| panel-logit-v3 | 1d | 7d | volume rises | 525 | 0.219 | 0.244 | +0.102 |
| panel-logit-v3 | 4h | 24h | closes higher | 1605 | 0.275 | 0.248 | -0.110 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1605 | 0.271 | 0.249 | -0.090 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1605 | 0.032 | 0.052 | +0.394 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1605 | 0.186 | 0.226 | +0.175 |
| panel-logit-v3 | 4h | 24h | range widens | 1605 | 0.231 | 0.252 | +0.081 |
| panel-logit-v3 | 4h | 24h | shape | 1605 | 0.734 | 0.741 | +0.009 |
| panel-logit-v3 | 4h | 24h | volume rises | 1605 | 0.233 | 0.251 | +0.074 |
| panel-logit-v3 | 4h | 4h | closes higher | 1635 | 0.257 | 0.249 | -0.032 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1635 | 0.258 | 0.250 | -0.032 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1635 | 0.010 | 0.015 | +0.313 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1635 | 0.084 | 0.113 | +0.254 |
| panel-logit-v3 | 4h | 4h | range widens | 1635 | 0.231 | 0.252 | +0.085 |
| panel-logit-v3 | 4h | 4h | shape | 1635 | 0.661 | 0.685 | +0.035 |
| panel-logit-v3 | 4h | 4h | volume rises | 1635 | 0.231 | 0.252 | +0.082 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-05 00:00 | 0.11869 | 0% | 43% | 1% | 4% | 74% | 85% | range 46% |
| AVAX | 12-05 00:00 | 5.356 | 0% | 55% | 9% | 7% | 70% | 73% | range 65% |
| COMP | 12-05 00:00 | 12.06 | 0% | 51% | 0% | 1% | 95% | 100% | failed breakout 55% |
| DOGE | 12-05 00:00 | 0.0452793 | 0% | 63% | 2% | 1% | 67% | 86% | range 72% |
| DOT | 12-05 00:00 | 0.5063 | 0% | 60% | 11% | 6% | 40% | 41% | range 68% |
| ETH | 12-05 00:00 | 1387.54 | 0% | 77% | 9% | 7% | 81% | 94% | range 75% |
| HBAR | 12-05 00:00 | 0.0439 | 0% | 68% | 7% | 10% | 42% | 50% | range 54% |
| LINK | 12-05 00:00 | 7.38939 | 0% | 82% | 2% | 5% | 70% | 91% | range 40% |
| LTC | 12-05 00:00 | 33.94 | 0% | 78% | 6% | 8% | 36% | 42% | range 63% |
| NEAR | 12-05 00:00 | 2.7673 | 4% | 66% | 28% | 8% | 88% | 90% | trend up 42% |
| SOL | 12-05 00:00 | 56.17 | 0% | 73% | 6% | 6% | 63% | 76% | range 67% |
| SUI | 12-05 00:00 | 0.5484 | 0% | 41% | 7% | 5% | 66% | 88% | range 64% |
| TON | 12-05 00:00 | 0.688 | 0% | 87% | 8% | 2% | 60% | 63% | range 36% |
| XRP | 12-05 00:00 | 0.7186 | 0% | 95% | 19% | 21% | 33% | 45% | breakdown 52% |
| ZEC | 12-05 00:00 | 844.88 | 19% | 2% | 5% | 3% | 66% | 77% | failed breakout 42% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-04 00:00 | 0.121283 | 1% | 77% | 7% | 35% | 39% | 70% | failed breakout 42% |
| AVAX | 12-04 00:00 | 5.434 | 2% | 89% | 26% | 13% | 30% | 50% | failed breakout 37% |
| COMP | 12-04 00:00 | 14.64 | 3% | 93% | 44% | 34% | 39% | 36% | failed breakout 33% |
| DOGE | 12-04 00:00 | 0.0470066 | 0% | 90% | 12% | 14% | 46% | 66% | failed breakout 36% |
| DOT | 12-04 00:00 | 0.5075 | 0% | 85% | 8% | 6% | 16% | 14% | range 50% |
| ETH | 12-04 00:00 | 1411.45 | 1% | 90% | 16% | 25% | 32% | 42% | trend down 45% |
| HBAR | 12-04 00:00 | 0.04405 | 1% | 84% | 12% | 10% | 24% | 59% | range 37% |
| LINK | 12-04 00:00 | 7.65976 | 2% | 88% | 18% | 41% | 34% | 80% | failed breakout 36% |
| LTC | 12-04 00:00 | 33.68 | 0% | 94% | 29% | 13% | 26% | 31% | breakdown 34% |
| NEAR | 12-04 00:00 | 2.9456 | 1% | 87% | 19% | 14% | 10% | 13% | range 34% |
| SOL | 12-04 00:00 | 57.55 | 0% | 87% | 13% | 29% | 23% | 31% | range 44% |
| SUI | 12-04 00:00 | 0.5552 | 0% | 88% | 23% | 4% | 25% | 14% | trend down 38% |
| TON | 12-04 00:00 | 0.688 | 1% | 94% | 34% | 40% | 60% | 73% | breakdown 34% |
| XRP | 12-04 00:00 | 0.73479 | 4% | 86% | 20% | 42% | 62% | 82% | failed breakout 60% |
| ZEC | 12-04 00:00 | 914.4 | 46% | 24% | 20% | 48% | 48% | 53% | failed breakout 64% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
