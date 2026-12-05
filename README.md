# Zobiris live prediction panel

Updated 2026-12-05 17:06 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2325 predictions logged; 4470 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 1620 | 0.276 | 0.248 | -0.114 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1620 | 0.271 | 0.249 | -0.091 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1620 | 0.032 | 0.052 | +0.396 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1620 | 0.189 | 0.230 | +0.177 |
| panel-logit-v3 | 4h | 24h | range widens | 1620 | 0.236 | 0.252 | +0.062 |
| panel-logit-v3 | 4h | 24h | shape | 1620 | 0.738 | 0.742 | +0.006 |
| panel-logit-v3 | 4h | 24h | volume rises | 1620 | 0.237 | 0.251 | +0.056 |
| panel-logit-v3 | 4h | 4h | closes higher | 1650 | 0.258 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1650 | 0.257 | 0.250 | -0.029 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1650 | 0.010 | 0.015 | +0.315 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1650 | 0.086 | 0.112 | +0.227 |
| panel-logit-v3 | 4h | 4h | range widens | 1650 | 0.229 | 0.252 | +0.090 |
| panel-logit-v3 | 4h | 4h | shape | 1650 | 0.663 | 0.685 | +0.032 |
| panel-logit-v3 | 4h | 4h | volume rises | 1650 | 0.230 | 0.252 | +0.087 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-05 12:00 | 0.116427 | 0% | 55% | 2% | 6% | 66% | 90% | range 42% |
| AVAX | 12-05 12:00 | 5.137 | 0% | 73% | 12% | 9% | 64% | 80% | range 49% |
| COMP | 12-05 12:00 | 11.61 | 0% | 89% | 4% | 1% | 99% | 91% | range 40% |
| DOGE | 12-05 12:00 | 0.0422094 | 0% | 88% | 3% | 2% | 73% | 87% | range 41% |
| DOT | 12-05 12:00 | 0.4778 | 0% | 71% | 22% | 18% | 58% | 58% | range 46% |
| ETH | 12-05 12:00 | 1286.51 | 0% | 94% | 11% | 11% | 73% | 95% | range 54% |
| HBAR | 12-05 12:00 | 0.04444 | 1% | 59% | 16% | 29% | 28% | 54% | range 35% |
| LINK | 12-05 12:00 | 6.95921 | 0% | 92% | 5% | 12% | 76% | 94% | range 34% |
| LTC | 12-05 12:00 | 31.4 | 0% | 96% | 7% | 10% | 42% | 52% | range 44% |
| NEAR | 12-05 12:00 | 2.5717 | 1% | 87% | 39% | 14% | 83% | 85% | breakdown 34% |
| SOL | 12-05 12:00 | 54.08 | 0% | 89% | 22% | 22% | 52% | 73% | range 42% |
| SUI | 12-05 12:00 | 0.5281 | 0% | 71% | 12% | 10% | 69% | 94% | range 54% |
| TON | 12-05 12:00 | 0.724 | 0% | 48% | 4% | 7% | 28% | 69% | range 40% |
| XRP | 12-05 12:00 | 0.70934 | 0% | 92% | 42% | 54% | 26% | 61% | breakdown 44% |
| ZEC | 12-05 12:00 | 772.87 | 20% | 8% | 19% | 7% | 60% | 81% | failed breakout 64% |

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
