# Zobiris live prediction panel

Updated 2026-12-23 18:57 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3210 predictions logged; 6240 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 885 | 0.255 | 0.248 | -0.027 |
| panel-logit-v3 | 1d | 1d | beats BTC | 885 | 0.254 | 0.251 | -0.013 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 885 | 0.049 | 0.073 | +0.322 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 885 | 0.160 | 0.214 | +0.255 |
| panel-logit-v3 | 1d | 1d | range widens | 885 | 0.212 | 0.250 | +0.153 |
| panel-logit-v3 | 1d | 1d | shape | 885 | 0.728 | 0.736 | +0.011 |
| panel-logit-v3 | 1d | 1d | volume rises | 885 | 0.209 | 0.251 | +0.167 |
| panel-logit-v3 | 1d | 7d | closes higher | 795 | 0.245 | 0.217 | -0.133 |
| panel-logit-v3 | 1d | 7d | beats BTC | 795 | 0.257 | 0.274 | +0.060 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 795 | 0.135 | 0.187 | +0.275 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 795 | 0.191 | 0.255 | +0.250 |
| panel-logit-v3 | 1d | 7d | range widens | 795 | 0.215 | 0.251 | +0.143 |
| panel-logit-v3 | 1d | 7d | shape | 795 | 0.799 | 0.801 | +0.003 |
| panel-logit-v3 | 1d | 7d | volume rises | 795 | 0.209 | 0.245 | +0.148 |
| panel-logit-v3 | 4h | 24h | closes higher | 2235 | 0.274 | 0.249 | -0.097 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2235 | 0.270 | 0.249 | -0.081 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2235 | 0.054 | 0.078 | +0.304 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2235 | 0.167 | 0.205 | +0.188 |
| panel-logit-v3 | 4h | 24h | range widens | 2235 | 0.234 | 0.252 | +0.069 |
| panel-logit-v3 | 4h | 24h | shape | 2235 | 0.747 | 0.750 | +0.004 |
| panel-logit-v3 | 4h | 24h | volume rises | 2235 | 0.235 | 0.251 | +0.064 |
| panel-logit-v3 | 4h | 4h | closes higher | 2265 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2265 | 0.255 | 0.250 | -0.020 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2265 | 0.018 | 0.023 | +0.236 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2265 | 0.075 | 0.094 | +0.196 |
| panel-logit-v3 | 4h | 4h | range widens | 2265 | 0.229 | 0.251 | +0.087 |
| panel-logit-v3 | 4h | 4h | shape | 2265 | 0.660 | 0.680 | +0.030 |
| panel-logit-v3 | 4h | 4h | volume rises | 2265 | 0.224 | 0.250 | +0.104 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-23 12:00 | 0.125346 | 9% | 15% | 26% | 21% | 43% | 58% | range 32% |
| AVAX | 12-23 12:00 | 5.641 | 10% | 17% | 31% | 34% | 51% | 64% | range 38% |
| COMP | 12-23 12:00 | 9.62 | 19% | 14% | 54% | 45% | 57% | 71% | range 48% |
| DOGE | 12-23 12:00 | 0.0485955 | 14% | 10% | 22% | 20% | 32% | 43% | range 40% |
| DOT | 12-23 12:00 | 0.5421 | 14% | 12% | 48% | 30% | 62% | 71% | trend up 32% |
| ETH | 12-23 12:00 | 1499.14 | 14% | 10% | 28% | 41% | 44% | 40% | range 46% |
| HBAR | 12-23 12:00 | 0.0446 | 8% | 34% | 40% | 42% | 41% | 53% | range 33% |
| LINK | 12-23 12:00 | 7.61659 | 14% | 13% | 39% | 29% | 37% | 58% | trend down 40% |
| LTC | 12-23 12:00 | 41.6 | 12% | 24% | 61% | 63% | 52% | 56% | range 22% |
| NEAR | 12-23 12:00 | 2.1371 | 12% | 31% | 31% | 25% | 41% | 53% | range 30% |
| SOL | 12-23 12:00 | 58.44 | 15% | 16% | 28% | 27% | 30% | 51% | trend down 37% |
| SUI | 12-23 12:00 | 0.5603 | 7% | 17% | 48% | 39% | 37% | 52% | trend down 40% |
| TON | 12-23 12:00 | 0.718 | 4% | 36% | 66% | 61% | 38% | 53% | range 27% |
| XRP | 12-23 12:00 | 0.76101 | 8% | 15% | 23% | 28% | 29% | 35% | range 36% |
| ZEC | 12-23 12:00 | 692.9 | 40% | 4% | 7% | 9% | 39% | 62% | range 43% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-22 00:00 | 0.130148 | 62% | 17% | 34% | 33% | 39% | 43% | range 48% |
| AVAX | 12-22 00:00 | 5.813 | 37% | 26% | 36% | 27% | 41% | 44% | range 49% |
| COMP | 12-22 00:00 | 9.67 | 29% | 14% | 29% | 31% | 57% | 73% | range 52% |
| DOGE | 12-22 00:00 | 0.0511975 | 68% | 11% | 38% | 39% | 35% | 38% | range 38% |
| DOT | 12-22 00:00 | 0.5584 | 34% | 28% | 30% | 37% | 46% | 58% | range 53% |
| ETH | 12-22 00:00 | 1544.5 | 66% | 14% | 20% | 32% | 48% | 56% | range 51% |
| HBAR | 12-22 00:00 | 0.04646 | 26% | 38% | 33% | 38% | 41% | 36% | range 42% |
| LINK | 12-22 00:00 | 7.8732 | 77% | 20% | 32% | 33% | 43% | 62% | range 32% |
| LTC | 12-22 00:00 | 42.51 | 61% | 14% | 23% | 25% | 55% | 52% | range 47% |
| NEAR | 12-22 00:00 | 2.2387 | 39% | 39% | 34% | 28% | 42% | 45% | range 37% |
| SOL | 12-22 00:00 | 60.32 | 48% | 19% | 14% | 23% | 41% | 47% | range 53% |
| SUI | 12-22 00:00 | 0.577 | 53% | 38% | 34% | 40% | 41% | 44% | range 40% |
| TON | 12-22 00:00 | 0.744 | 51% | 25% | 35% | 42% | 43% | 48% | range 54% |
| XRP | 12-22 00:00 | 0.77849 | 47% | 16% | 24% | 35% | 46% | 51% | range 67% |
| ZEC | 12-22 00:00 | 781.07 | 58% | 5% | 13% | 30% | 38% | 48% | trend up 30% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
