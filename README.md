# Zobiris live prediction panel

Updated 2026-12-24 00:13 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3240 predictions logged; 6300 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 900 | 0.255 | 0.248 | -0.026 |
| panel-logit-v3 | 1d | 1d | beats BTC | 900 | 0.254 | 0.251 | -0.012 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 900 | 0.050 | 0.072 | +0.307 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 900 | 0.157 | 0.211 | +0.257 |
| panel-logit-v3 | 1d | 1d | range widens | 900 | 0.210 | 0.250 | +0.161 |
| panel-logit-v3 | 1d | 1d | shape | 900 | 0.723 | 0.733 | +0.014 |
| panel-logit-v3 | 1d | 1d | volume rises | 900 | 0.207 | 0.251 | +0.173 |
| panel-logit-v3 | 1d | 7d | closes higher | 810 | 0.247 | 0.218 | -0.131 |
| panel-logit-v3 | 1d | 7d | beats BTC | 810 | 0.258 | 0.273 | +0.055 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 810 | 0.141 | 0.189 | +0.252 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 810 | 0.193 | 0.255 | +0.244 |
| panel-logit-v3 | 1d | 7d | range widens | 810 | 0.217 | 0.251 | +0.137 |
| panel-logit-v3 | 1d | 7d | shape | 810 | 0.800 | 0.802 | +0.003 |
| panel-logit-v3 | 1d | 7d | volume rises | 810 | 0.212 | 0.246 | +0.138 |
| panel-logit-v3 | 4h | 24h | closes higher | 2250 | 0.273 | 0.249 | -0.094 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2250 | 0.270 | 0.250 | -0.081 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2250 | 0.055 | 0.078 | +0.293 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2250 | 0.166 | 0.204 | +0.189 |
| panel-logit-v3 | 4h | 24h | range widens | 2250 | 0.233 | 0.252 | +0.074 |
| panel-logit-v3 | 4h | 24h | shape | 2250 | 0.747 | 0.749 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2250 | 0.235 | 0.251 | +0.066 |
| panel-logit-v3 | 4h | 4h | closes higher | 2280 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2280 | 0.255 | 0.250 | -0.019 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2280 | 0.018 | 0.023 | +0.236 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2280 | 0.075 | 0.093 | +0.196 |
| panel-logit-v3 | 4h | 4h | range widens | 2280 | 0.229 | 0.251 | +0.088 |
| panel-logit-v3 | 4h | 4h | shape | 2280 | 0.661 | 0.681 | +0.029 |
| panel-logit-v3 | 4h | 4h | volume rises | 2280 | 0.224 | 0.250 | +0.104 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-23 20:00 | 0.127367 | 7% | 10% | 49% | 50% | 36% | 41% | range 44% |
| AVAX | 12-23 20:00 | 5.84 | 22% | 8% | 49% | 54% | 50% | 56% | range 35% |
| COMP | 12-23 20:00 | 9.92 | 25% | 12% | 50% | 53% | 52% | 63% | range 40% |
| DOGE | 12-23 20:00 | 0.0497267 | 20% | 10% | 41% | 44% | 36% | 50% | trend down 35% |
| DOT | 12-23 20:00 | 0.5586 | 32% | 6% | 66% | 71% | 53% | 54% | trend up 29% |
| ETH | 12-23 20:00 | 1524.42 | 15% | 8% | 55% | 59% | 42% | 33% | range 39% |
| HBAR | 12-23 20:00 | 0.04558 | 18% | 24% | 55% | 54% | 41% | 50% | trend down 29% |
| LINK | 12-23 20:00 | 7.70539 | 27% | 13% | 74% | 71% | 46% | 57% | trend down 35% |
| LTC | 12-23 20:00 | 42.27 | 19% | 15% | 71% | 66% | 50% | 50% | trend up 23% |
| NEAR | 12-23 20:00 | 2.212 | 16% | 21% | 62% | 61% | 42% | 47% | range 31% |
| SOL | 12-23 20:00 | 59.16 | 25% | 10% | 50% | 46% | 39% | 50% | trend down 34% |
| SUI | 12-23 20:00 | 0.5728 | 11% | 14% | 61% | 49% | 33% | 41% | trend down 38% |
| TON | 12-23 20:00 | 0.723 | 3% | 33% | 64% | 58% | 42% | 50% | range 28% |
| XRP | 12-23 20:00 | 0.77427 | 14% | 9% | 51% | 59% | 28% | 33% | range 40% |
| ZEC | 12-23 20:00 | 711.92 | 22% | 6% | 31% | 23% | 44% | 53% | range 60% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-23 00:00 | 0.127367 | 41% | 37% | 38% | 31% | 43% | 38% | range 54% |
| AVAX | 12-23 00:00 | 5.84 | 37% | 31% | 35% | 30% | 41% | 36% | range 45% |
| COMP | 12-23 00:00 | 9.92 | 35% | 18% | 34% | 38% | 51% | 69% | range 44% |
| DOGE | 12-23 00:00 | 0.0497267 | 49% | 27% | 44% | 36% | 36% | 36% | range 32% |
| DOT | 12-23 00:00 | 0.5586 | 36% | 39% | 38% | 32% | 54% | 51% | range 45% |
| ETH | 12-23 00:00 | 1524.42 | 63% | 21% | 32% | 34% | 46% | 56% | range 52% |
| HBAR | 12-23 00:00 | 0.04558 | 23% | 53% | 45% | 47% | 46% | 38% | range 31% |
| LINK | 12-23 00:00 | 7.70539 | 74% | 40% | 50% | 39% | 54% | 64% | range 25% |
| LTC | 12-23 00:00 | 42.27 | 54% | 27% | 27% | 25% | 54% | 50% | range 44% |
| NEAR | 12-23 00:00 | 2.212 | 33% | 60% | 47% | 30% | 36% | 39% | range 30% |
| SOL | 12-23 00:00 | 59.16 | 40% | 39% | 34% | 32% | 44% | 45% | range 52% |
| SUI | 12-23 00:00 | 0.5728 | 54% | 52% | 44% | 46% | 43% | 39% | range 29% |
| TON | 12-23 00:00 | 0.723 | 25% | 52% | 42% | 45% | 43% | 47% | range 52% |
| XRP | 12-23 00:00 | 0.77427 | 38% | 31% | 32% | 42% | 43% | 40% | range 56% |
| ZEC | 12-23 00:00 | 711.92 | 40% | 35% | 25% | 22% | 39% | 42% | range 35% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
