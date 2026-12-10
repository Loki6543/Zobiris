# Zobiris live prediction panel

Updated 2026-12-10 19:31 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2550 predictions logged; 4935 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 690 | 0.254 | 0.247 | -0.025 |
| panel-logit-v3 | 1d | 1d | beats BTC | 690 | 0.253 | 0.249 | -0.015 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 690 | 0.031 | 0.051 | +0.399 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 690 | 0.170 | 0.225 | +0.244 |
| panel-logit-v3 | 1d | 1d | range widens | 690 | 0.210 | 0.250 | +0.159 |
| panel-logit-v3 | 1d | 1d | shape | 690 | 0.728 | 0.734 | +0.009 |
| panel-logit-v3 | 1d | 1d | volume rises | 690 | 0.209 | 0.251 | +0.168 |
| panel-logit-v3 | 1d | 7d | closes higher | 600 | 0.233 | 0.202 | -0.156 |
| panel-logit-v3 | 1d | 7d | beats BTC | 600 | 0.250 | 0.271 | +0.074 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 600 | 0.137 | 0.183 | +0.256 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 600 | 0.180 | 0.252 | +0.283 |
| panel-logit-v3 | 1d | 7d | range widens | 600 | 0.233 | 0.254 | +0.085 |
| panel-logit-v3 | 1d | 7d | shape | 600 | 0.789 | 0.799 | +0.012 |
| panel-logit-v3 | 1d | 7d | volume rises | 600 | 0.225 | 0.250 | +0.102 |
| panel-logit-v3 | 4h | 24h | closes higher | 1785 | 0.276 | 0.249 | -0.110 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1785 | 0.272 | 0.249 | -0.093 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1785 | 0.031 | 0.051 | +0.401 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1785 | 0.184 | 0.221 | +0.165 |
| panel-logit-v3 | 4h | 24h | range widens | 1785 | 0.233 | 0.252 | +0.073 |
| panel-logit-v3 | 4h | 24h | shape | 1785 | 0.732 | 0.736 | +0.006 |
| panel-logit-v3 | 4h | 24h | volume rises | 1785 | 0.235 | 0.251 | +0.066 |
| panel-logit-v3 | 4h | 4h | closes higher | 1800 | 0.258 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1800 | 0.257 | 0.250 | -0.028 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1800 | 0.009 | 0.014 | +0.336 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1800 | 0.083 | 0.103 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1800 | 0.231 | 0.252 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 1800 | 0.657 | 0.680 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1800 | 0.229 | 0.251 | +0.089 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-10 12:00 | 0.127928 | 2% | 42% | 76% | 69% | 40% | 57% | trend down 28% |
| AVAX | 12-10 12:00 | 5.646 | 3% | 29% | 46% | 39% | 36% | 53% | range 34% |
| COMP | 12-10 12:00 | 10.8 | 1% | 64% | 47% | 64% | 36% | 54% | range 50% |
| DOGE | 12-10 12:00 | 0.047559 | 1% | 71% | 78% | 73% | 38% | 50% | trend down 24% |
| DOT | 12-10 12:00 | 0.5374 | 3% | 46% | 71% | 66% | 40% | 45% | trend up 29% |
| ETH | 12-10 12:00 | 1455.6 | 2% | 34% | 65% | 59% | 41% | 53% | trend up 31% |
| HBAR | 12-10 12:00 | 0.04774 | 12% | 37% | 70% | 70% | 31% | 45% | trend down 28% |
| LINK | 12-10 12:00 | 7.2807 | 1% | 64% | 58% | 62% | 34% | 64% | range 26% |
| LTC | 12-10 12:00 | 35.58 | 6% | 37% | 68% | 69% | 48% | 51% | trend up 29% |
| NEAR | 12-10 12:00 | 2.6899 | 3% | 66% | 63% | 53% | 54% | 60% | trend up 27% |
| SOL | 12-10 12:00 | 59 | 1% | 64% | 73% | 75% | 49% | 68% | trend up 25% |
| SUI | 12-10 12:00 | 0.5896 | 3% | 27% | 76% | 73% | 54% | 67% | trend up 31% |
| TON | 12-10 12:00 | 0.744 | 0% | 65% | 77% | 75% | 28% | 33% | trend down 52% |
| XRP | 12-10 12:00 | 0.7965 | 1% | 25% | 64% | 64% | 34% | 38% | trend down 31% |
| ZEC | 12-10 12:00 | 760.44 | 6% | 24% | 50% | 40% | 36% | 44% | range 31% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-09 00:00 | 0.130573 | 38% | 23% | 26% | 29% | 48% | 56% | range 55% |
| AVAX | 12-09 00:00 | 5.779 | 24% | 32% | 30% | 28% | 43% | 46% | range 64% |
| COMP | 12-09 00:00 | 11.12 | 23% | 12% | 22% | 17% | 92% | 96% | trend up 65% |
| DOGE | 12-09 00:00 | 0.04939 | 24% | 30% | 28% | 18% | 41% | 33% | range 67% |
| DOT | 12-09 00:00 | 0.5381 | 16% | 32% | 22% | 21% | 58% | 61% | range 48% |
| ETH | 12-09 00:00 | 1510.03 | 34% | 21% | 14% | 24% | 32% | 41% | range 64% |
| HBAR | 12-09 00:00 | 0.04887 | 22% | 40% | 14% | 10% | 32% | 36% | breakdown 33% |
| LINK | 12-09 00:00 | 7.55942 | 23% | 25% | 15% | 15% | 52% | 72% | range 60% |
| LTC | 12-09 00:00 | 35.89 | 17% | 16% | 14% | 20% | 55% | 69% | range 68% |
| NEAR | 12-09 00:00 | 2.8096 | 33% | 41% | 41% | 27% | 64% | 61% | range 48% |
| SOL | 12-09 00:00 | 62.34 | 23% | 25% | 10% | 13% | 46% | 55% | range 57% |
| SUI | 12-09 00:00 | 0.6003 | 25% | 35% | 34% | 36% | 46% | 42% | range 51% |
| TON | 12-09 00:00 | 0.784 | 30% | 30% | 20% | 31% | 56% | 60% | range 59% |
| XRP | 12-09 00:00 | 0.81523 | 43% | 18% | 24% | 32% | 54% | 57% | range 57% |
| ZEC | 12-09 00:00 | 795.08 | 39% | 26% | 41% | 16% | 45% | 52% | range 29% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
