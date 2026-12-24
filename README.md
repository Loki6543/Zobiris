# Zobiris live prediction panel

Updated 2026-12-24 11:23 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3255 predictions logged; 6330 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 2265 | 0.274 | 0.250 | -0.096 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2265 | 0.270 | 0.250 | -0.080 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2265 | 0.055 | 0.077 | +0.290 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2265 | 0.165 | 0.203 | +0.190 |
| panel-logit-v3 | 4h | 24h | range widens | 2265 | 0.232 | 0.252 | +0.077 |
| panel-logit-v3 | 4h | 24h | shape | 2265 | 0.746 | 0.748 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2265 | 0.234 | 0.251 | +0.070 |
| panel-logit-v3 | 4h | 4h | closes higher | 2295 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2295 | 0.255 | 0.250 | -0.019 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2295 | 0.017 | 0.023 | +0.236 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2295 | 0.074 | 0.092 | +0.196 |
| panel-logit-v3 | 4h | 4h | range widens | 2295 | 0.229 | 0.251 | +0.087 |
| panel-logit-v3 | 4h | 4h | shape | 2295 | 0.660 | 0.679 | +0.029 |
| panel-logit-v3 | 4h | 4h | volume rises | 2295 | 0.224 | 0.250 | +0.105 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-24 04:00 | 0.12888 | 9% | 8% | 34% | 34% | 33% | 32% | range 56% |
| AVAX | 12-24 04:00 | 5.916 | 28% | 6% | 45% | 45% | 48% | 55% | range 36% |
| COMP | 12-24 04:00 | 9.96 | 23% | 8% | 35% | 45% | 58% | 67% | range 55% |
| DOGE | 12-24 04:00 | 0.0501053 | 24% | 6% | 38% | 28% | 29% | 41% | range 46% |
| DOT | 12-24 04:00 | 0.561 | 35% | 6% | 54% | 57% | 50% | 53% | range 38% |
| ETH | 12-24 04:00 | 1552.1 | 36% | 4% | 45% | 48% | 37% | 33% | range 44% |
| HBAR | 12-24 04:00 | 0.0463 | 22% | 9% | 39% | 34% | 45% | 51% | range 36% |
| LINK | 12-24 04:00 | 7.81283 | 39% | 10% | 66% | 61% | 50% | 64% | trend down 33% |
| LTC | 12-24 04:00 | 42.3 | 21% | 12% | 64% | 62% | 48% | 53% | trend up 26% |
| NEAR | 12-24 04:00 | 2.2357 | 13% | 14% | 43% | 39% | 36% | 43% | range 48% |
| SOL | 12-24 04:00 | 59.72 | 34% | 6% | 47% | 40% | 30% | 40% | range 34% |
| SUI | 12-24 04:00 | 0.5742 | 12% | 13% | 57% | 46% | 36% | 42% | range 35% |
| TON | 12-24 04:00 | 0.728 | 4% | 17% | 47% | 46% | 46% | 55% | range 42% |
| XRP | 12-24 04:00 | 0.78903 | 19% | 5% | 36% | 45% | 26% | 26% | range 40% |
| ZEC | 12-24 04:00 | 725.93 | 37% | 2% | 16% | 12% | 36% | 41% | range 79% |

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
