# Zobiris live prediction panel

Updated 2026-12-10 02:54 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2535 predictions logged; 4905 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 1770 | 0.275 | 0.248 | -0.106 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1770 | 0.271 | 0.248 | -0.092 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1770 | 0.031 | 0.051 | +0.399 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1770 | 0.185 | 0.222 | +0.168 |
| panel-logit-v3 | 4h | 24h | range widens | 1770 | 0.234 | 0.252 | +0.070 |
| panel-logit-v3 | 4h | 24h | shape | 1770 | 0.731 | 0.736 | +0.006 |
| panel-logit-v3 | 4h | 24h | volume rises | 1770 | 0.236 | 0.252 | +0.063 |
| panel-logit-v3 | 4h | 4h | closes higher | 1785 | 0.259 | 0.250 | -0.037 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1785 | 0.256 | 0.250 | -0.025 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1785 | 0.009 | 0.014 | +0.336 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1785 | 0.084 | 0.104 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1785 | 0.231 | 0.252 | +0.082 |
| panel-logit-v3 | 4h | 4h | shape | 1785 | 0.657 | 0.679 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1785 | 0.229 | 0.252 | +0.089 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-09 20:00 | 0.130573 | 10% | 14% | 70% | 60% | 40% | 49% | trend down 36% |
| AVAX | 12-09 20:00 | 5.779 | 6% | 7% | 55% | 36% | 35% | 46% | trend down 40% |
| COMP | 12-09 20:00 | 11.12 | 5% | 32% | 46% | 61% | 38% | 54% | range 55% |
| DOGE | 12-09 20:00 | 0.04939 | 7% | 22% | 65% | 64% | 29% | 34% | trend down 33% |
| DOT | 12-09 20:00 | 0.5381 | 9% | 15% | 48% | 34% | 48% | 56% | trend down 31% |
| ETH | 12-09 20:00 | 1510.03 | 17% | 6% | 56% | 59% | 25% | 23% | trend down 41% |
| HBAR | 12-09 20:00 | 0.04887 | 31% | 6% | 72% | 69% | 24% | 28% | trend down 38% |
| LINK | 12-09 20:00 | 7.55942 | 9% | 17% | 54% | 60% | 27% | 51% | trend down 42% |
| LTC | 12-09 20:00 | 35.89 | 9% | 15% | 75% | 75% | 51% | 46% | trend up 29% |
| NEAR | 12-09 20:00 | 2.8096 | 10% | 16% | 60% | 49% | 57% | 57% | trend up 30% |
| SOL | 12-09 20:00 | 62.34 | 12% | 13% | 49% | 47% | 41% | 37% | trend down 37% |
| SUI | 12-09 20:00 | 0.6003 | 8% | 11% | 56% | 43% | 43% | 53% | range 38% |
| TON | 12-09 20:00 | 0.784 | 3% | 18% | 72% | 77% | 39% | 37% | trend down 29% |
| XRP | 12-09 20:00 | 0.81523 | 17% | 9% | 59% | 64% | 46% | 54% | range 33% |
| ZEC | 12-09 20:00 | 795.08 | 21% | 5% | 44% | 46% | 27% | 27% | range 52% |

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
