# Zobiris live prediction panel

Updated 2026-12-07 21:47 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2430 predictions logged; 4695 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 645 | 0.251 | 0.247 | -0.015 |
| panel-logit-v3 | 1d | 1d | beats BTC | 645 | 0.252 | 0.251 | -0.005 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 645 | 0.033 | 0.053 | +0.382 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 645 | 0.181 | 0.238 | +0.241 |
| panel-logit-v3 | 1d | 1d | range widens | 645 | 0.212 | 0.250 | +0.153 |
| panel-logit-v3 | 1d | 1d | shape | 645 | 0.740 | 0.744 | +0.005 |
| panel-logit-v3 | 1d | 1d | volume rises | 645 | 0.211 | 0.251 | +0.158 |
| panel-logit-v3 | 1d | 7d | closes higher | 555 | 0.237 | 0.204 | -0.164 |
| panel-logit-v3 | 1d | 7d | beats BTC | 555 | 0.248 | 0.266 | +0.067 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 555 | 0.133 | 0.183 | +0.275 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 555 | 0.175 | 0.253 | +0.308 |
| panel-logit-v3 | 1d | 7d | range widens | 555 | 0.234 | 0.253 | +0.072 |
| panel-logit-v3 | 1d | 7d | shape | 555 | 0.781 | 0.793 | +0.015 |
| panel-logit-v3 | 1d | 7d | volume rises | 555 | 0.223 | 0.247 | +0.098 |
| panel-logit-v3 | 4h | 24h | closes higher | 1710 | 0.275 | 0.249 | -0.108 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1710 | 0.273 | 0.249 | -0.095 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1710 | 0.032 | 0.052 | +0.392 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1710 | 0.190 | 0.228 | +0.166 |
| panel-logit-v3 | 4h | 24h | range widens | 1710 | 0.235 | 0.252 | +0.068 |
| panel-logit-v3 | 4h | 24h | shape | 1710 | 0.744 | 0.743 | -0.000 |
| panel-logit-v3 | 4h | 24h | volume rises | 1710 | 0.235 | 0.251 | +0.063 |
| panel-logit-v3 | 4h | 4h | closes higher | 1725 | 0.259 | 0.250 | -0.037 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1725 | 0.256 | 0.250 | -0.025 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1725 | 0.010 | 0.015 | +0.332 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1725 | 0.087 | 0.107 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1725 | 0.232 | 0.252 | +0.081 |
| panel-logit-v3 | 4h | 4h | shape | 1725 | 0.663 | 0.684 | +0.031 |
| panel-logit-v3 | 4h | 4h | volume rises | 1725 | 0.230 | 0.252 | +0.088 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-07 16:00 | 0.129332 | 2% | 4% | 28% | 41% | 65% | 50% | range 68% |
| AVAX | 12-07 16:00 | 5.642 | 2% | 7% | 40% | 26% | 44% | 43% | range 63% |
| COMP | 12-07 16:00 | 11.72 | 4% | 2% | 11% | 40% | 60% | 36% | range 91% |
| DOGE | 12-07 16:00 | 0.0490773 | 3% | 5% | 25% | 24% | 62% | 74% | range 66% |
| DOT | 12-07 16:00 | 0.523 | 3% | 14% | 35% | 49% | 41% | 40% | range 75% |
| ETH | 12-07 16:00 | 1454.01 | 2% | 13% | 51% | 45% | 55% | 45% | range 55% |
| HBAR | 12-07 16:00 | 0.04996 | 11% | 1% | 47% | 39% | 36% | 36% | range 65% |
| LINK | 12-07 16:00 | 7.48696 | 4% | 34% | 44% | 49% | 48% | 61% | range 67% |
| LTC | 12-07 16:00 | 34.74 | 7% | 9% | 45% | 56% | 60% | 61% | range 43% |
| NEAR | 12-07 16:00 | 2.8342 | 7% | 9% | 58% | 57% | 49% | 55% | range 56% |
| SOL | 12-07 16:00 | 59.52 | 2% | 24% | 41% | 52% | 45% | 59% | range 52% |
| SUI | 12-07 16:00 | 0.5885 | 2% | 7% | 42% | 38% | 43% | 56% | range 67% |
| TON | 12-07 16:00 | 0.794 | 5% | 7% | 27% | 46% | 38% | 44% | range 71% |
| XRP | 12-07 16:00 | 0.78864 | 7% | 9% | 58% | 63% | 54% | 59% | range 55% |
| ZEC | 12-07 16:00 | 735.51 | 2% | 36% | 54% | 42% | 37% | 29% | range 39% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-06 00:00 | 0.1289 | 20% | 33% | 20% | 32% | 37% | 59% | range 30% |
| AVAX | 12-06 00:00 | 5.679 | 23% | 45% | 23% | 21% | 50% | 56% | range 51% |
| COMP | 12-06 00:00 | 11.33 | 7% | 41% | 26% | 18% | 91% | 95% | trend up 73% |
| DOGE | 12-06 00:00 | 0.0490274 | 9% | 36% | 15% | 12% | 40% | 33% | range 64% |
| DOT | 12-06 00:00 | 0.5221 | 5% | 52% | 18% | 6% | 53% | 55% | range 53% |
| ETH | 12-06 00:00 | 1430.68 | 8% | 57% | 16% | 17% | 23% | 45% | range 40% |
| HBAR | 12-06 00:00 | 0.04997 | 8% | 51% | 4% | 5% | 20% | 35% | range 36% |
| LINK | 12-06 00:00 | 7.55303 | 7% | 37% | 7% | 10% | 40% | 76% | range 41% |
| LTC | 12-06 00:00 | 34.69 | 7% | 38% | 17% | 27% | 48% | 63% | range 50% |
| NEAR | 12-06 00:00 | 2.885 | 19% | 36% | 29% | 18% | 60% | 65% | range 54% |
| SOL | 12-06 00:00 | 61.14 | 15% | 34% | 8% | 18% | 46% | 60% | range 49% |
| SUI | 12-06 00:00 | 0.5865 | 4% | 41% | 17% | 9% | 33% | 35% | range 68% |
| TON | 12-06 00:00 | 0.796 | 13% | 52% | 15% | 14% | 50% | 60% | range 56% |
| XRP | 12-06 00:00 | 0.76939 | 22% | 36% | 20% | 36% | 58% | 73% | range 47% |
| ZEC | 12-06 00:00 | 817.23 | 20% | 23% | 34% | 14% | 46% | 53% | range 34% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
