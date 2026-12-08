# Zobiris live prediction panel

Updated 2026-12-08 10:50 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2460 predictions logged; 4755 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 660 | 0.251 | 0.247 | -0.014 |
| panel-logit-v3 | 1d | 1d | beats BTC | 660 | 0.253 | 0.250 | -0.010 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 660 | 0.032 | 0.053 | +0.387 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 660 | 0.177 | 0.234 | +0.242 |
| panel-logit-v3 | 1d | 1d | range widens | 660 | 0.209 | 0.250 | +0.162 |
| panel-logit-v3 | 1d | 1d | shape | 660 | 0.734 | 0.739 | +0.008 |
| panel-logit-v3 | 1d | 1d | volume rises | 660 | 0.209 | 0.251 | +0.166 |
| panel-logit-v3 | 1d | 7d | closes higher | 570 | 0.235 | 0.203 | -0.157 |
| panel-logit-v3 | 1d | 7d | beats BTC | 570 | 0.251 | 0.269 | +0.067 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 570 | 0.134 | 0.184 | +0.270 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 570 | 0.179 | 0.253 | +0.291 |
| panel-logit-v3 | 1d | 7d | range widens | 570 | 0.234 | 0.253 | +0.075 |
| panel-logit-v3 | 1d | 7d | shape | 570 | 0.783 | 0.795 | +0.015 |
| panel-logit-v3 | 1d | 7d | volume rises | 570 | 0.222 | 0.248 | +0.104 |
| panel-logit-v3 | 4h | 24h | closes higher | 1725 | 0.275 | 0.248 | -0.107 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1725 | 0.272 | 0.249 | -0.095 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1725 | 0.032 | 0.052 | +0.393 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1725 | 0.189 | 0.227 | +0.167 |
| panel-logit-v3 | 4h | 24h | range widens | 1725 | 0.234 | 0.252 | +0.071 |
| panel-logit-v3 | 4h | 24h | shape | 1725 | 0.740 | 0.741 | +0.002 |
| panel-logit-v3 | 4h | 24h | volume rises | 1725 | 0.235 | 0.251 | +0.065 |
| panel-logit-v3 | 4h | 4h | closes higher | 1740 | 0.259 | 0.250 | -0.037 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1740 | 0.256 | 0.250 | -0.026 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1740 | 0.010 | 0.015 | +0.333 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1740 | 0.086 | 0.107 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1740 | 0.232 | 0.252 | +0.080 |
| panel-logit-v3 | 4h | 4h | shape | 1740 | 0.659 | 0.682 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1740 | 0.230 | 0.252 | +0.087 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-08 04:00 | 0.12897 | 2% | 14% | 68% | 69% | 39% | 49% | range 44% |
| AVAX | 12-08 04:00 | 5.678 | 2% | 12% | 55% | 51% | 31% | 41% | range 44% |
| COMP | 12-08 04:00 | 11.41 | 2% | 13% | 20% | 37% | 59% | 42% | range 88% |
| DOGE | 12-08 04:00 | 0.0487422 | 2% | 17% | 59% | 45% | 36% | 54% | range 56% |
| DOT | 12-08 04:00 | 0.5319 | 3% | 26% | 64% | 71% | 34% | 39% | range 42% |
| ETH | 12-08 04:00 | 1441.28 | 1% | 21% | 61% | 57% | 48% | 52% | range 44% |
| HBAR | 12-08 04:00 | 0.04877 | 2% | 5% | 31% | 34% | 28% | 24% | range 77% |
| LINK | 12-08 04:00 | 7.41117 | 2% | 43% | 63% | 62% | 43% | 58% | range 57% |
| LTC | 12-08 04:00 | 35.69 | 7% | 13% | 61% | 68% | 51% | 46% | trend up 35% |
| NEAR | 12-08 04:00 | 2.9362 | 11% | 11% | 64% | 59% | 44% | 48% | range 52% |
| SOL | 12-08 04:00 | 59.48 | 2% | 25% | 60% | 56% | 39% | 51% | range 36% |
| SUI | 12-08 04:00 | 0.5908 | 2% | 14% | 68% | 54% | 37% | 49% | range 49% |
| TON | 12-08 04:00 | 0.794 | 0% | 13% | 27% | 46% | 49% | 25% | range 57% |
| XRP | 12-08 04:00 | 0.79057 | 3% | 12% | 65% | 64% | 50% | 50% | range 50% |
| ZEC | 12-08 04:00 | 764.36 | 4% | 19% | 70% | 58% | 28% | 29% | range 36% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-07 00:00 | 0.129195 | 19% | 27% | 19% | 21% | 51% | 55% | range 46% |
| AVAX | 12-07 00:00 | 5.569 | 14% | 47% | 25% | 16% | 62% | 52% | range 63% |
| COMP | 12-07 00:00 | 11.58 | 17% | 24% | 24% | 20% | 92% | 95% | trend up 70% |
| DOGE | 12-07 00:00 | 0.0485689 | 10% | 39% | 17% | 10% | 45% | 29% | range 62% |
| DOT | 12-07 00:00 | 0.5274 | 8% | 36% | 16% | 7% | 59% | 54% | range 48% |
| ETH | 12-07 00:00 | 1442.16 | 10% | 42% | 12% | 11% | 32% | 38% | range 63% |
| HBAR | 12-07 00:00 | 0.04901 | 13% | 58% | 10% | 6% | 26% | 32% | breakdown 41% |
| LINK | 12-07 00:00 | 7.41762 | 9% | 39% | 12% | 8% | 56% | 76% | range 64% |
| LTC | 12-07 00:00 | 35.02 | 9% | 23% | 16% | 23% | 58% | 67% | range 51% |
| NEAR | 12-07 00:00 | 2.9294 | 23% | 26% | 34% | 21% | 48% | 53% | range 55% |
| SOL | 12-07 00:00 | 59.09 | 10% | 49% | 10% | 14% | 51% | 61% | range 56% |
| SUI | 12-07 00:00 | 0.5889 | 6% | 35% | 21% | 13% | 39% | 36% | range 62% |
| TON | 12-07 00:00 | 0.792 | 20% | 43% | 29% | 31% | 47% | 59% | range 47% |
| XRP | 12-07 00:00 | 0.78688 | 30% | 20% | 21% | 35% | 58% | 70% | range 44% |
| ZEC | 12-07 00:00 | 740.37 | 11% | 48% | 30% | 8% | 51% | 61% | range 37% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
