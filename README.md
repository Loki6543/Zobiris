# Zobiris live prediction panel

Updated 2026-12-11 10:09 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2580 predictions logged; 4995 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 705 | 0.253 | 0.247 | -0.022 |
| panel-logit-v3 | 1d | 1d | beats BTC | 705 | 0.254 | 0.251 | -0.014 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 705 | 0.030 | 0.051 | +0.401 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 705 | 0.167 | 0.221 | +0.246 |
| panel-logit-v3 | 1d | 1d | range widens | 705 | 0.210 | 0.250 | +0.161 |
| panel-logit-v3 | 1d | 1d | shape | 705 | 0.729 | 0.735 | +0.008 |
| panel-logit-v3 | 1d | 1d | volume rises | 705 | 0.208 | 0.251 | +0.170 |
| panel-logit-v3 | 1d | 7d | closes higher | 615 | 0.230 | 0.201 | -0.145 |
| panel-logit-v3 | 1d | 7d | beats BTC | 615 | 0.250 | 0.269 | +0.072 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 615 | 0.134 | 0.183 | +0.268 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 615 | 0.179 | 0.251 | +0.287 |
| panel-logit-v3 | 1d | 7d | range widens | 615 | 0.237 | 0.255 | +0.071 |
| panel-logit-v3 | 1d | 7d | shape | 615 | 0.789 | 0.800 | +0.014 |
| panel-logit-v3 | 1d | 7d | volume rises | 615 | 0.228 | 0.252 | +0.094 |
| panel-logit-v3 | 4h | 24h | closes higher | 1800 | 0.275 | 0.249 | -0.107 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1800 | 0.272 | 0.249 | -0.093 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1800 | 0.031 | 0.051 | +0.400 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1800 | 0.183 | 0.219 | +0.166 |
| panel-logit-v3 | 4h | 24h | range widens | 1800 | 0.234 | 0.252 | +0.071 |
| panel-logit-v3 | 4h | 24h | shape | 1800 | 0.731 | 0.736 | +0.007 |
| panel-logit-v3 | 4h | 24h | volume rises | 1800 | 0.235 | 0.252 | +0.065 |
| panel-logit-v3 | 4h | 4h | closes higher | 1815 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1815 | 0.257 | 0.250 | -0.028 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1815 | 0.009 | 0.014 | +0.337 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1815 | 0.083 | 0.102 | +0.192 |
| panel-logit-v3 | 4h | 4h | range widens | 1815 | 0.231 | 0.252 | +0.082 |
| panel-logit-v3 | 4h | 4h | shape | 1815 | 0.657 | 0.679 | +0.032 |
| panel-logit-v3 | 4h | 4h | volume rises | 1815 | 0.229 | 0.251 | +0.089 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-11 04:00 | 0.123679 | 0% | 74% | 73% | 66% | 40% | 35% | breakdown 30% |
| AVAX | 12-11 04:00 | 5.541 | 1% | 26% | 42% | 23% | 38% | 51% | range 37% |
| COMP | 12-11 04:00 | 10.77 | 1% | 45% | 52% | 66% | 28% | 52% | range 57% |
| DOGE | 12-11 04:00 | 0.0467381 | 1% | 65% | 64% | 61% | 43% | 54% | trend up 25% |
| DOT | 12-11 04:00 | 0.5271 | 2% | 52% | 67% | 62% | 32% | 37% | trend down 38% |
| ETH | 12-11 04:00 | 1432.35 | 2% | 37% | 57% | 40% | 48% | 64% | trend down 29% |
| HBAR | 12-11 04:00 | 0.04638 | 6% | 41% | 78% | 75% | 37% | 51% | trend up 28% |
| LINK | 12-11 04:00 | 6.99072 | 1% | 74% | 43% | 45% | 54% | 72% | range 29% |
| LTC | 12-11 04:00 | 36.2 | 7% | 22% | 48% | 51% | 44% | 52% | trend up 32% |
| NEAR | 12-11 04:00 | 2.55 | 1% | 68% | 55% | 37% | 67% | 71% | range 34% |
| SOL | 12-11 04:00 | 56.62 | 0% | 71% | 65% | 62% | 49% | 66% | trend up 31% |
| SUI | 12-11 04:00 | 0.5654 | 2% | 44% | 63% | 51% | 50% | 62% | range 36% |
| TON | 12-11 04:00 | 0.736 | 0% | 42% | 64% | 57% | 45% | 48% | trend down 38% |
| XRP | 12-11 04:00 | 0.77416 | 1% | 31% | 59% | 57% | 37% | 36% | trend down 34% |
| ZEC | 12-11 04:00 | 710.02 | 3% | 52% | 55% | 38% | 50% | 54% | range 30% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-10 00:00 | 0.124242 | 16% | 50% | 26% | 32% | 58% | 59% | range 47% |
| AVAX | 12-10 00:00 | 5.588 | 15% | 63% | 43% | 33% | 44% | 47% | range 32% |
| COMP | 12-10 00:00 | 10.75 | 12% | 52% | 40% | 36% | 82% | 90% | trend up 32% |
| DOGE | 12-10 00:00 | 0.0469316 | 11% | 65% | 34% | 26% | 53% | 44% | range 48% |
| DOT | 12-10 00:00 | 0.5329 | 7% | 55% | 21% | 18% | 46% | 43% | range 38% |
| ETH | 12-10 00:00 | 1447.88 | 20% | 55% | 37% | 29% | 36% | 51% | range 47% |
| HBAR | 12-10 00:00 | 0.04669 | 4% | 80% | 19% | 6% | 26% | 32% | breakdown 44% |
| LINK | 12-10 00:00 | 7.17589 | 14% | 65% | 33% | 24% | 63% | 80% | range 44% |
| LTC | 12-10 00:00 | 35.96 | 15% | 41% | 25% | 26% | 38% | 51% | range 33% |
| NEAR | 12-10 00:00 | 2.6166 | 10% | 79% | 42% | 26% | 59% | 55% | range 40% |
| SOL | 12-10 00:00 | 57.94 | 8% | 68% | 27% | 19% | 44% | 46% | range 55% |
| SUI | 12-10 00:00 | 0.5705 | 14% | 67% | 54% | 36% | 55% | 44% | range 32% |
| TON | 12-10 00:00 | 0.743 | 17% | 60% | 37% | 41% | 50% | 60% | range 47% |
| XRP | 12-10 00:00 | 0.78022 | 24% | 52% | 30% | 36% | 50% | 46% | range 38% |
| ZEC | 12-10 00:00 | 747.67 | 21% | 73% | 41% | 23% | 45% | 47% | failed breakout 30% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
