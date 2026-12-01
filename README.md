# Zobiris live prediction panel

Updated 2026-12-01 15:56 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2175 predictions logged; 4185 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 555 | 0.252 | 0.247 | -0.020 |
| panel-logit-v3 | 1d | 1d | beats BTC | 555 | 0.251 | 0.251 | -0.002 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 555 | 0.025 | 0.045 | +0.440 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 555 | 0.171 | 0.231 | +0.260 |
| panel-logit-v3 | 1d | 1d | range widens | 555 | 0.206 | 0.250 | +0.174 |
| panel-logit-v3 | 1d | 1d | shape | 555 | 0.727 | 0.736 | +0.012 |
| panel-logit-v3 | 1d | 1d | volume rises | 555 | 0.204 | 0.251 | +0.188 |
| panel-logit-v3 | 1d | 7d | closes higher | 465 | 0.244 | 0.203 | -0.204 |
| panel-logit-v3 | 1d | 7d | beats BTC | 465 | 0.234 | 0.250 | +0.064 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 465 | 0.122 | 0.180 | +0.324 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 465 | 0.160 | 0.255 | +0.373 |
| panel-logit-v3 | 1d | 7d | range widens | 465 | 0.233 | 0.252 | +0.075 |
| panel-logit-v3 | 1d | 7d | shape | 465 | 0.785 | 0.796 | +0.013 |
| panel-logit-v3 | 1d | 7d | volume rises | 465 | 0.218 | 0.244 | +0.105 |
| panel-logit-v3 | 4h | 24h | closes higher | 1545 | 0.275 | 0.248 | -0.110 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1545 | 0.271 | 0.248 | -0.093 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1545 | 0.027 | 0.048 | +0.434 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1545 | 0.187 | 0.229 | +0.183 |
| panel-logit-v3 | 4h | 24h | range widens | 1545 | 0.233 | 0.252 | +0.074 |
| panel-logit-v3 | 4h | 24h | shape | 1545 | 0.725 | 0.735 | +0.013 |
| panel-logit-v3 | 4h | 24h | volume rises | 1545 | 0.231 | 0.251 | +0.080 |
| panel-logit-v3 | 4h | 4h | closes higher | 1560 | 0.259 | 0.250 | -0.038 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1560 | 0.257 | 0.250 | -0.028 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1560 | 0.009 | 0.012 | +0.278 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1560 | 0.083 | 0.108 | +0.232 |
| panel-logit-v3 | 4h | 4h | range widens | 1560 | 0.231 | 0.252 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 1560 | 0.657 | 0.682 | +0.038 |
| panel-logit-v3 | 4h | 4h | volume rises | 1560 | 0.232 | 0.252 | +0.079 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-01 08:00 | 0.151015 | 22% | 8% | 80% | 72% | 35% | 45% | trend down 48% |
| AVAX | 12-01 08:00 | 6.634 | 7% | 5% | 62% | 48% | 36% | 45% | trend down 50% |
| COMP | 12-01 08:00 | 18.29 | 55% | 3% | 63% | 57% | 44% | 58% | trend down 28% |
| DOGE | 12-01 08:00 | 0.0593123 | 12% | 6% | 66% | 62% | 40% | 44% | trend down 37% |
| DOT | 12-01 08:00 | 0.6754 | 16% | 6% | 59% | 62% | 41% | 42% | trend down 39% |
| ETH | 12-01 08:00 | 1707.45 | 14% | 5% | 50% | 56% | 29% | 39% | range 37% |
| HBAR | 12-01 08:00 | 0.05272 | 9% | 7% | 60% | 50% | 28% | 30% | trend down 47% |
| LINK | 12-01 08:00 | 9.269 | 16% | 8% | 66% | 62% | 42% | 57% | trend down 44% |
| LTC | 12-01 08:00 | 43.69 | 16% | 8% | 62% | 66% | 30% | 32% | range 35% |
| NEAR | 12-01 08:00 | 3.2683 | 29% | 4% | 44% | 44% | 27% | 34% | range 35% |
| SOL | 12-01 08:00 | 73.55 | 38% | 4% | 58% | 55% | 40% | 43% | trend down 33% |
| SUI | 12-01 08:00 | 0.6809 | 11% | 4% | 66% | 49% | 39% | 39% | trend down 52% |
| TON | 12-01 08:00 | 1 | 46% | 3% | 33% | 46% | 39% | 32% | trend up 29% |
| XRP | 12-01 08:00 | 0.95517 | 18% | 5% | 62% | 56% | 39% | 47% | trend down 40% |
| ZEC | 12-01 08:00 | 841.84 | 18% | 4% | 38% | 52% | 38% | 38% | trend down 37% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 11-30 00:00 | 0.147139 | 56% | 48% | 62% | 60% | 38% | 40% | breakdown 29% |
| AVAX | 11-30 00:00 | 6.582 | 40% | 49% | 60% | 58% | 35% | 37% | failed breakout 26% |
| COMP | 11-30 00:00 | 17.95 | 64% | 33% | 66% | 63% | 39% | 37% | failed breakout 22% |
| DOGE | 11-30 00:00 | 0.0592394 | 41% | 31% | 46% | 55% | 34% | 24% | range 30% |
| DOT | 11-30 00:00 | 0.6598 | 44% | 43% | 58% | 59% | 41% | 35% | breakdown 27% |
| ETH | 11-30 00:00 | 1663.45 | 36% | 55% | 55% | 57% | 36% | 45% | breakdown 26% |
| HBAR | 11-30 00:00 | 0.05186 | 37% | 45% | 44% | 42% | 40% | 40% | range 29% |
| LINK | 11-30 00:00 | 9.20805 | 48% | 38% | 45% | 40% | 44% | 47% | range 24% |
| LTC | 11-30 00:00 | 43.85 | 41% | 33% | 42% | 50% | 31% | 40% | range 26% |
| NEAR | 11-30 00:00 | 3.137 | 68% | 29% | 57% | 56% | 39% | 41% | failed breakout 28% |
| SOL | 11-30 00:00 | 72.48 | 61% | 33% | 51% | 59% | 41% | 46% | range 29% |
| SUI | 11-30 00:00 | 0.6696 | 49% | 45% | 55% | 62% | 44% | 38% | range 30% |
| TON | 11-30 00:00 | 0.981 | 37% | 61% | 66% | 59% | 28% | 37% | trend down 28% |
| XRP | 11-30 00:00 | 0.94189 | 41% | 46% | 53% | 60% | 42% | 52% | range 28% |
| ZEC | 11-30 00:00 | 843.44 | 74% | 13% | 48% | 46% | 48% | 51% | failed breakout 38% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
