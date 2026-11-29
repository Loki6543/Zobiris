# Zobiris live prediction panel

Updated 2026-11-29 13:15 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2085 predictions logged; 3990 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 525 | 0.252 | 0.246 | -0.020 |
| panel-logit-v3 | 1d | 1d | beats BTC | 525 | 0.250 | 0.250 | -0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 525 | 0.026 | 0.046 | +0.436 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 525 | 0.177 | 0.239 | +0.263 |
| panel-logit-v3 | 1d | 1d | range widens | 525 | 0.206 | 0.250 | +0.174 |
| panel-logit-v3 | 1d | 1d | shape | 525 | 0.736 | 0.742 | +0.009 |
| panel-logit-v3 | 1d | 1d | volume rises | 525 | 0.206 | 0.251 | +0.178 |
| panel-logit-v3 | 1d | 7d | closes higher | 435 | 0.243 | 0.198 | -0.227 |
| panel-logit-v3 | 1d | 7d | beats BTC | 435 | 0.231 | 0.244 | +0.051 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 435 | 0.114 | 0.178 | +0.361 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 435 | 0.159 | 0.255 | +0.376 |
| panel-logit-v3 | 1d | 7d | range widens | 435 | 0.235 | 0.254 | +0.073 |
| panel-logit-v3 | 1d | 7d | shape | 435 | 0.799 | 0.802 | +0.004 |
| panel-logit-v3 | 1d | 7d | volume rises | 435 | 0.220 | 0.246 | +0.107 |
| panel-logit-v3 | 4h | 24h | closes higher | 1470 | 0.274 | 0.248 | -0.108 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1470 | 0.269 | 0.247 | -0.086 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1470 | 0.028 | 0.049 | +0.437 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1470 | 0.192 | 0.236 | +0.184 |
| panel-logit-v3 | 4h | 24h | range widens | 1470 | 0.233 | 0.252 | +0.075 |
| panel-logit-v3 | 4h | 24h | shape | 1470 | 0.729 | 0.737 | +0.011 |
| panel-logit-v3 | 4h | 24h | volume rises | 1470 | 0.232 | 0.251 | +0.077 |
| panel-logit-v3 | 4h | 4h | closes higher | 1500 | 0.259 | 0.250 | -0.037 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1500 | 0.256 | 0.249 | -0.026 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1500 | 0.008 | 0.012 | +0.292 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1500 | 0.086 | 0.112 | +0.235 |
| panel-logit-v3 | 4h | 4h | range widens | 1500 | 0.229 | 0.252 | +0.089 |
| panel-logit-v3 | 4h | 4h | shape | 1500 | 0.654 | 0.679 | +0.037 |
| panel-logit-v3 | 4h | 4h | volume rises | 1500 | 0.230 | 0.252 | +0.085 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-29 08:00 | 0.142126 | 2% | 41% | 66% | 64% | 38% | 37% | trend down 38% |
| AVAX | 11-29 08:00 | 6.327 | 2% | 35% | 65% | 54% | 54% | 47% | range 29% |
| COMP | 11-29 08:00 | 17.64 | 8% | 22% | 57% | 55% | 36% | 50% | trend down 31% |
| DOGE | 11-29 08:00 | 0.0560764 | 3% | 20% | 55% | 60% | 37% | 32% | trend down 36% |
| DOT | 11-29 08:00 | 0.6278 | 1% | 44% | 55% | 60% | 31% | 33% | range 43% |
| ETH | 11-29 08:00 | 1636.62 | 2% | 20% | 69% | 66% | 36% | 42% | range 49% |
| HBAR | 11-29 08:00 | 0.05134 | 3% | 42% | 68% | 64% | 32% | 32% | trend down 33% |
| LINK | 11-29 08:00 | 9.14978 | 10% | 14% | 57% | 61% | 37% | 41% | trend down 37% |
| LTC | 11-29 08:00 | 42.92 | 4% | 20% | 53% | 56% | 26% | 41% | trend down 40% |
| NEAR | 11-29 08:00 | 2.9111 | 3% | 26% | 53% | 60% | 39% | 32% | trend down 36% |
| SOL | 11-29 08:00 | 70.44 | 12% | 29% | 67% | 66% | 48% | 44% | trend down 32% |
| SUI | 11-29 08:00 | 0.646 | 2% | 50% | 58% | 45% | 36% | 42% | trend down 30% |
| TON | 11-29 08:00 | 0.944 | 5% | 24% | 63% | 60% | 43% | 41% | trend down 33% |
| XRP | 11-29 08:00 | 0.9263 | 4% | 22% | 76% | 76% | 47% | 54% | range 36% |
| ZEC | 11-29 08:00 | 717.52 | 2% | 20% | 46% | 49% | 47% | 47% | range 43% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-28 00:00 | 0.145578 | 37% | 60% | 52% | 50% | 39% | 39% | breakdown 28% |
| AVAX | 11-28 00:00 | 6.458 | 30% | 70% | 65% | 62% | 52% | 57% | range 24% |
| COMP | 11-28 00:00 | 17.87 | 66% | 45% | 72% | 61% | 36% | 34% | breakdown 26% |
| DOGE | 11-28 00:00 | 0.0567153 | 24% | 62% | 52% | 44% | 29% | 26% | breakdown 28% |
| DOT | 11-28 00:00 | 0.6411 | 28% | 67% | 49% | 45% | 41% | 28% | breakdown 26% |
| ETH | 11-28 00:00 | 1646.06 | 36% | 63% | 64% | 60% | 46% | 53% | breakdown 30% |
| HBAR | 11-28 00:00 | 0.05227 | 29% | 57% | 49% | 37% | 44% | 32% | breakdown 29% |
| LINK | 11-28 00:00 | 9.03429 | 55% | 58% | 45% | 43% | 49% | 49% | breakdown 28% |
| LTC | 11-28 00:00 | 43.78 | 44% | 40% | 48% | 46% | 29% | 41% | range 38% |
| NEAR | 11-28 00:00 | 2.9682 | 31% | 59% | 54% | 33% | 42% | 43% | range 26% |
| SOL | 11-28 00:00 | 70.48 | 39% | 59% | 62% | 54% | 37% | 42% | range 29% |
| SUI | 11-28 00:00 | 0.6551 | 40% | 52% | 60% | 56% | 61% | 50% | range 30% |
| TON | 11-28 00:00 | 0.957 | 28% | 75% | 60% | 50% | 40% | 41% | breakdown 29% |
| XRP | 11-28 00:00 | 0.93924 | 27% | 68% | 53% | 44% | 35% | 35% | range 28% |
| ZEC | 11-28 00:00 | 719.49 | 25% | 62% | 48% | 25% | 54% | 54% | range 23% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
