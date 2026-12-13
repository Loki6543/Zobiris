# Zobiris live prediction panel

Updated 2026-12-12 23:59 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2625 predictions logged; 5085 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 720 | 0.253 | 0.247 | -0.023 |
| panel-logit-v3 | 1d | 1d | beats BTC | 720 | 0.254 | 0.251 | -0.013 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 720 | 0.031 | 0.051 | +0.392 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 720 | 0.166 | 0.219 | +0.241 |
| panel-logit-v3 | 1d | 1d | range widens | 720 | 0.212 | 0.250 | +0.150 |
| panel-logit-v3 | 1d | 1d | shape | 720 | 0.726 | 0.731 | +0.007 |
| panel-logit-v3 | 1d | 1d | volume rises | 720 | 0.208 | 0.251 | +0.172 |
| panel-logit-v3 | 1d | 7d | closes higher | 630 | 0.233 | 0.204 | -0.142 |
| panel-logit-v3 | 1d | 7d | beats BTC | 630 | 0.252 | 0.270 | +0.068 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 630 | 0.133 | 0.183 | +0.274 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 630 | 0.182 | 0.251 | +0.276 |
| panel-logit-v3 | 1d | 7d | range widens | 630 | 0.234 | 0.254 | +0.082 |
| panel-logit-v3 | 1d | 7d | shape | 630 | 0.792 | 0.801 | +0.011 |
| panel-logit-v3 | 1d | 7d | volume rises | 630 | 0.230 | 0.252 | +0.085 |
| panel-logit-v3 | 4h | 24h | closes higher | 1830 | 0.275 | 0.249 | -0.106 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1830 | 0.272 | 0.249 | -0.094 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1830 | 0.031 | 0.051 | +0.398 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1830 | 0.184 | 0.217 | +0.153 |
| panel-logit-v3 | 4h | 24h | range widens | 1830 | 0.235 | 0.252 | +0.066 |
| panel-logit-v3 | 4h | 24h | shape | 1830 | 0.732 | 0.737 | +0.007 |
| panel-logit-v3 | 4h | 24h | volume rises | 1830 | 0.236 | 0.252 | +0.063 |
| panel-logit-v3 | 4h | 4h | closes higher | 1845 | 0.259 | 0.250 | -0.036 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1845 | 0.257 | 0.250 | -0.027 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1845 | 0.010 | 0.014 | +0.327 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1845 | 0.082 | 0.101 | +0.189 |
| panel-logit-v3 | 4h | 4h | range widens | 1845 | 0.232 | 0.252 | +0.081 |
| panel-logit-v3 | 4h | 4h | shape | 1845 | 0.657 | 0.679 | +0.032 |
| panel-logit-v3 | 4h | 4h | volume rises | 1845 | 0.229 | 0.251 | +0.087 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-12 16:00 | 0.12416 | 2% | 35% | 69% | 52% | 28% | 34% | trend down 44% |
| AVAX | 12-12 16:00 | 5.74 | 5% | 7% | 44% | 25% | 39% | 49% | trend down 45% |
| COMP | 12-12 16:00 | 11.43 | 6% | 10% | 57% | 53% | 35% | 56% | range 57% |
| DOGE | 12-12 16:00 | 0.0477275 | 5% | 15% | 68% | 75% | 31% | 31% | trend down 42% |
| DOT | 12-12 16:00 | 0.5404 | 8% | 17% | 53% | 63% | 27% | 35% | trend down 42% |
| ETH | 12-12 16:00 | 1463.12 | 6% | 8% | 52% | 56% | 44% | 48% | range 59% |
| HBAR | 12-12 16:00 | 0.04709 | 9% | 11% | 55% | 58% | 47% | 47% | range 57% |
| LINK | 12-12 16:00 | 7.17492 | 4% | 16% | 42% | 45% | 41% | 54% | range 49% |
| LTC | 12-12 16:00 | 39.76 | 66% | 1% | 44% | 56% | 47% | 55% | range 55% |
| NEAR | 12-12 16:00 | 2.5032 | 3% | 38% | 51% | 54% | 48% | 49% | range 46% |
| SOL | 12-12 16:00 | 57.64 | 5% | 20% | 61% | 66% | 40% | 46% | range 36% |
| SUI | 12-12 16:00 | 0.5807 | 6% | 15% | 61% | 60% | 30% | 36% | range 42% |
| TON | 12-12 16:00 | 0.773 | 2% | 10% | 62% | 56% | 31% | 36% | range 40% |
| XRP | 12-12 16:00 | 0.78158 | 3% | 10% | 62% | 65% | 25% | 29% | range 48% |
| ZEC | 12-12 16:00 | 724.91 | 4% | 23% | 58% | 51% | 40% | 43% | range 42% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-11 00:00 | 0.12512 | 38% | 32% | 32% | 48% | 48% | 48% | range 43% |
| AVAX | 12-11 00:00 | 5.677 | 35% | 36% | 48% | 45% | 29% | 46% | range 39% |
| COMP | 12-11 00:00 | 11.97 | 35% | 17% | 32% | 50% | 57% | 71% | failed breakout 37% |
| DOGE | 12-11 00:00 | 0.0472931 | 28% | 35% | 43% | 36% | 36% | 34% | range 43% |
| DOT | 12-11 00:00 | 0.543 | 34% | 17% | 17% | 21% | 46% | 47% | range 44% |
| ETH | 12-11 00:00 | 1448.8 | 40% | 34% | 32% | 31% | 36% | 53% | range 41% |
| HBAR | 12-11 00:00 | 0.04668 | 13% | 58% | 32% | 16% | 31% | 34% | breakdown 37% |
| LINK | 12-11 00:00 | 7.22735 | 29% | 42% | 38% | 37% | 46% | 67% | range 36% |
| LTC | 12-11 00:00 | 38.66 | 53% | 14% | 20% | 42% | 25% | 41% | range 42% |
| NEAR | 12-11 00:00 | 2.5648 | 15% | 69% | 42% | 25% | 52% | 53% | range 42% |
| SOL | 12-11 00:00 | 57.29 | 18% | 58% | 29% | 25% | 32% | 41% | range 53% |
| SUI | 12-11 00:00 | 0.5772 | 39% | 48% | 55% | 54% | 45% | 43% | failed breakout 32% |
| TON | 12-11 00:00 | 0.782 | 58% | 19% | 34% | 48% | 47% | 58% | range 44% |
| XRP | 12-11 00:00 | 0.77409 | 29% | 32% | 28% | 40% | 40% | 41% | range 49% |
| ZEC | 12-11 00:00 | 716.7 | 16% | 70% | 32% | 15% | 39% | 38% | breakdown 26% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
