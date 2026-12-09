# Zobiris live prediction panel

Updated 2026-12-09 11:07 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2505 predictions logged; 4845 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 675 | 0.251 | 0.247 | -0.015 |
| panel-logit-v3 | 1d | 1d | beats BTC | 675 | 0.254 | 0.250 | -0.014 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 675 | 0.032 | 0.052 | +0.393 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 675 | 0.173 | 0.229 | +0.244 |
| panel-logit-v3 | 1d | 1d | range widens | 675 | 0.212 | 0.250 | +0.152 |
| panel-logit-v3 | 1d | 1d | shape | 675 | 0.728 | 0.735 | +0.009 |
| panel-logit-v3 | 1d | 1d | volume rises | 675 | 0.209 | 0.251 | +0.164 |
| panel-logit-v3 | 1d | 7d | closes higher | 585 | 0.234 | 0.203 | -0.155 |
| panel-logit-v3 | 1d | 7d | beats BTC | 585 | 0.251 | 0.270 | +0.071 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 585 | 0.136 | 0.184 | +0.259 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 585 | 0.182 | 0.252 | +0.280 |
| panel-logit-v3 | 1d | 7d | range widens | 585 | 0.234 | 0.254 | +0.079 |
| panel-logit-v3 | 1d | 7d | shape | 585 | 0.786 | 0.797 | +0.014 |
| panel-logit-v3 | 1d | 7d | volume rises | 585 | 0.223 | 0.249 | +0.104 |
| panel-logit-v3 | 4h | 24h | closes higher | 1755 | 0.275 | 0.248 | -0.107 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1755 | 0.272 | 0.249 | -0.093 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1755 | 0.031 | 0.052 | +0.397 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1755 | 0.186 | 0.223 | +0.168 |
| panel-logit-v3 | 4h | 24h | range widens | 1755 | 0.235 | 0.252 | +0.068 |
| panel-logit-v3 | 4h | 24h | shape | 1755 | 0.733 | 0.737 | +0.006 |
| panel-logit-v3 | 4h | 24h | volume rises | 1755 | 0.236 | 0.252 | +0.063 |
| panel-logit-v3 | 4h | 4h | closes higher | 1770 | 0.259 | 0.250 | -0.038 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1770 | 0.256 | 0.250 | -0.026 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1770 | 0.010 | 0.014 | +0.335 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1770 | 0.085 | 0.105 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1770 | 0.231 | 0.252 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 1770 | 0.658 | 0.681 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1770 | 0.230 | 0.251 | +0.085 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-09 04:00 | 0.128314 | 3% | 25% | 73% | 71% | 32% | 45% | range 32% |
| AVAX | 12-09 04:00 | 5.682 | 2% | 15% | 64% | 51% | 26% | 36% | range 42% |
| COMP | 12-09 04:00 | 10.99 | 3% | 54% | 38% | 56% | 46% | 58% | range 43% |
| DOGE | 12-09 04:00 | 0.0487172 | 4% | 31% | 78% | 68% | 28% | 41% | range 32% |
| DOT | 12-09 04:00 | 0.516 | 1% | 42% | 73% | 57% | 29% | 38% | trend down 36% |
| ETH | 12-09 04:00 | 1437.24 | 3% | 16% | 60% | 58% | 36% | 41% | range 34% |
| HBAR | 12-09 04:00 | 0.04744 | 8% | 21% | 75% | 65% | 23% | 29% | range 40% |
| LINK | 12-09 04:00 | 7.25369 | 2% | 46% | 71% | 71% | 35% | 55% | range 40% |
| LTC | 12-09 04:00 | 34.9 | 4% | 23% | 73% | 73% | 46% | 49% | trend down 29% |
| NEAR | 12-09 04:00 | 2.8595 | 9% | 18% | 71% | 53% | 62% | 68% | range 39% |
| SOL | 12-09 04:00 | 60.27 | 4% | 23% | 61% | 55% | 37% | 40% | trend down 33% |
| SUI | 12-09 04:00 | 0.5873 | 1% | 17% | 77% | 66% | 35% | 48% | range 45% |
| TON | 12-09 04:00 | 0.755 | 1% | 57% | 40% | 38% | 50% | 53% | trend up 31% |
| XRP | 12-09 04:00 | 0.79675 | 4% | 10% | 61% | 59% | 42% | 42% | range 45% |
| ZEC | 12-09 04:00 | 768.5 | 8% | 11% | 58% | 56% | 23% | 27% | range 42% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-08 00:00 | 0.127561 | 22% | 34% | 24% | 25% | 56% | 56% | range 52% |
| AVAX | 12-08 00:00 | 5.676 | 26% | 38% | 34% | 29% | 58% | 49% | range 59% |
| COMP | 12-08 00:00 | 11.18 | 21% | 16% | 19% | 16% | 92% | 94% | trend up 60% |
| DOGE | 12-08 00:00 | 0.0485164 | 18% | 36% | 25% | 15% | 41% | 26% | range 58% |
| DOT | 12-08 00:00 | 0.5249 | 7% | 50% | 22% | 10% | 63% | 60% | range 38% |
| ETH | 12-08 00:00 | 1428.13 | 15% | 37% | 16% | 15% | 30% | 38% | range 63% |
| HBAR | 12-08 00:00 | 0.04762 | 5% | 73% | 7% | 3% | 26% | 30% | breakdown 46% |
| LINK | 12-08 00:00 | 7.26598 | 11% | 40% | 15% | 10% | 60% | 77% | range 66% |
| LTC | 12-08 00:00 | 34.95 | 11% | 25% | 17% | 17% | 62% | 71% | range 61% |
| NEAR | 12-08 00:00 | 2.9325 | 34% | 32% | 43% | 27% | 61% | 64% | range 47% |
| SOL | 12-08 00:00 | 59.68 | 16% | 44% | 15% | 15% | 45% | 56% | range 49% |
| SUI | 12-08 00:00 | 0.5914 | 13% | 36% | 31% | 18% | 51% | 44% | range 63% |
| TON | 12-08 00:00 | 0.755 | 14% | 54% | 26% | 28% | 57% | 64% | range 48% |
| XRP | 12-08 00:00 | 0.78881 | 26% | 29% | 22% | 24% | 55% | 58% | range 46% |
| ZEC | 12-08 00:00 | 769.37 | 32% | 39% | 43% | 14% | 51% | 59% | range 27% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
