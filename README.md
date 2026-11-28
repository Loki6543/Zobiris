# Zobiris live prediction panel

Updated 2026-11-28 16:49 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2040 predictions logged; 3900 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 510 | 0.252 | 0.247 | -0.021 |
| panel-logit-v3 | 1d | 1d | beats BTC | 510 | 0.251 | 0.251 | +0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 510 | 0.025 | 0.044 | +0.422 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 510 | 0.181 | 0.245 | +0.261 |
| panel-logit-v3 | 1d | 1d | range widens | 510 | 0.207 | 0.250 | +0.173 |
| panel-logit-v3 | 1d | 1d | shape | 510 | 0.738 | 0.744 | +0.009 |
| panel-logit-v3 | 1d | 1d | volume rises | 510 | 0.208 | 0.251 | +0.170 |
| panel-logit-v3 | 1d | 7d | closes higher | 420 | 0.240 | 0.194 | -0.238 |
| panel-logit-v3 | 1d | 7d | beats BTC | 420 | 0.229 | 0.240 | +0.046 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 420 | 0.110 | 0.176 | +0.376 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 420 | 0.157 | 0.254 | +0.382 |
| panel-logit-v3 | 1d | 7d | range widens | 420 | 0.236 | 0.254 | +0.070 |
| panel-logit-v3 | 1d | 7d | shape | 420 | 0.805 | 0.804 | -0.002 |
| panel-logit-v3 | 1d | 7d | volume rises | 420 | 0.220 | 0.247 | +0.110 |
| panel-logit-v3 | 4h | 24h | closes higher | 1440 | 0.277 | 0.248 | -0.115 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1440 | 0.270 | 0.248 | -0.091 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1440 | 0.027 | 0.049 | +0.444 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1440 | 0.196 | 0.240 | +0.182 |
| panel-logit-v3 | 4h | 24h | range widens | 1440 | 0.234 | 0.252 | +0.072 |
| panel-logit-v3 | 4h | 24h | shape | 1440 | 0.729 | 0.737 | +0.010 |
| panel-logit-v3 | 4h | 24h | volume rises | 1440 | 0.234 | 0.251 | +0.070 |
| panel-logit-v3 | 4h | 4h | closes higher | 1470 | 0.260 | 0.250 | -0.042 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1470 | 0.257 | 0.249 | -0.029 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1470 | 0.009 | 0.012 | +0.288 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1470 | 0.087 | 0.114 | +0.235 |
| panel-logit-v3 | 4h | 4h | range widens | 1470 | 0.228 | 0.252 | +0.096 |
| panel-logit-v3 | 4h | 4h | shape | 1470 | 0.657 | 0.682 | +0.037 |
| panel-logit-v3 | 4h | 4h | volume rises | 1470 | 0.230 | 0.252 | +0.086 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-28 12:00 | 0.145208 | 1% | 28% | 48% | 45% | 37% | 28% | range 57% |
| AVAX | 11-28 12:00 | 6.45 | 2% | 33% | 60% | 40% | 45% | 38% | range 56% |
| COMP | 11-28 12:00 | 17.86 | 8% | 14% | 59% | 56% | 40% | 50% | range 38% |
| DOGE | 11-28 12:00 | 0.0563967 | 5% | 17% | 58% | 54% | 41% | 42% | range 44% |
| DOT | 11-28 12:00 | 0.6401 | 1% | 42% | 50% | 47% | 29% | 31% | range 54% |
| ETH | 11-28 12:00 | 1649.64 | 2% | 22% | 63% | 51% | 55% | 62% | range 55% |
| HBAR | 11-28 12:00 | 0.05236 | 2% | 24% | 44% | 43% | 37% | 44% | range 43% |
| LINK | 11-28 12:00 | 9.1375 | 11% | 17% | 57% | 50% | 49% | 47% | range 52% |
| LTC | 11-28 12:00 | 44.03 | 10% | 9% | 42% | 35% | 24% | 35% | range 50% |
| NEAR | 11-28 12:00 | 2.9603 | 2% | 28% | 52% | 45% | 37% | 40% | range 43% |
| SOL | 11-28 12:00 | 70.64 | 5% | 30% | 69% | 65% | 53% | 55% | range 49% |
| SUI | 11-28 12:00 | 0.66 | 2% | 28% | 60% | 49% | 40% | 47% | range 46% |
| TON | 11-28 12:00 | 0.965 | 3% | 18% | 57% | 48% | 24% | 25% | trend down 44% |
| XRP | 11-28 12:00 | 0.94141 | 2% | 12% | 60% | 57% | 45% | 46% | range 66% |
| ZEC | 11-28 12:00 | 721.81 | 2% | 23% | 57% | 46% | 54% | 50% | range 55% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-27 00:00 | 0.14825 | 49% | 46% | 51% | 59% | 37% | 42% | failed breakout 24% |
| AVAX | 11-27 00:00 | 6.607 | 35% | 43% | 59% | 64% | 43% | 46% | range 32% |
| COMP | 11-27 00:00 | 18.17 | 81% | 24% | 71% | 66% | 40% | 41% | failed breakout 30% |
| DOGE | 11-27 00:00 | 0.0576808 | 25% | 50% | 36% | 44% | 27% | 28% | breakdown 26% |
| DOT | 11-27 00:00 | 0.6685 | 37% | 46% | 45% | 50% | 37% | 30% | failed breakout 22% |
| ETH | 11-27 00:00 | 1661.03 | 40% | 49% | 43% | 53% | 48% | 46% | range 27% |
| HBAR | 11-27 00:00 | 0.05397 | 46% | 43% | 52% | 41% | 37% | 33% | breakdown 29% |
| LINK | 11-27 00:00 | 9.36803 | 68% | 32% | 47% | 53% | 43% | 45% | breakdown 29% |
| LTC | 11-27 00:00 | 45.16 | 68% | 22% | 46% | 61% | 25% | 37% | range 30% |
| NEAR | 11-27 00:00 | 3.0175 | 47% | 45% | 54% | 36% | 44% | 48% | range 26% |
| SOL | 11-27 00:00 | 71.61 | 57% | 46% | 56% | 66% | 40% | 52% | failed breakout 26% |
| SUI | 11-27 00:00 | 0.6728 | 39% | 39% | 49% | 52% | 44% | 37% | range 32% |
| TON | 11-27 00:00 | 0.977 | 46% | 55% | 61% | 57% | 34% | 37% | range 31% |
| XRP | 11-27 00:00 | 0.94804 | 38% | 38% | 49% | 59% | 33% | 47% | range 30% |
| ZEC | 11-27 00:00 | 734.33 | 42% | 41% | 41% | 33% | 55% | 56% | failed breakout 33% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
