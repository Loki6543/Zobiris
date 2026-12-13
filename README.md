# Zobiris live prediction panel

Updated 2026-12-13 13:14 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2655 predictions logged; 5145 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 735 | 0.253 | 0.247 | -0.024 |
| panel-logit-v3 | 1d | 1d | beats BTC | 735 | 0.253 | 0.250 | -0.013 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 735 | 0.032 | 0.052 | +0.382 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 735 | 0.164 | 0.216 | +0.243 |
| panel-logit-v3 | 1d | 1d | range widens | 735 | 0.213 | 0.249 | +0.148 |
| panel-logit-v3 | 1d | 1d | shape | 735 | 0.719 | 0.727 | +0.011 |
| panel-logit-v3 | 1d | 1d | volume rises | 735 | 0.208 | 0.251 | +0.169 |
| panel-logit-v3 | 1d | 7d | closes higher | 645 | 0.235 | 0.206 | -0.140 |
| panel-logit-v3 | 1d | 7d | beats BTC | 645 | 0.252 | 0.267 | +0.057 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 645 | 0.131 | 0.183 | +0.284 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 645 | 0.190 | 0.252 | +0.247 |
| panel-logit-v3 | 1d | 7d | range widens | 645 | 0.229 | 0.254 | +0.098 |
| panel-logit-v3 | 1d | 7d | shape | 645 | 0.795 | 0.801 | +0.008 |
| panel-logit-v3 | 1d | 7d | volume rises | 645 | 0.228 | 0.251 | +0.092 |
| panel-logit-v3 | 4h | 24h | closes higher | 1845 | 0.275 | 0.249 | -0.105 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1845 | 0.272 | 0.249 | -0.092 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1845 | 0.031 | 0.051 | +0.394 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1845 | 0.183 | 0.216 | +0.154 |
| panel-logit-v3 | 4h | 24h | range widens | 1845 | 0.235 | 0.252 | +0.065 |
| panel-logit-v3 | 4h | 24h | shape | 1845 | 0.731 | 0.736 | +0.007 |
| panel-logit-v3 | 4h | 24h | volume rises | 1845 | 0.236 | 0.252 | +0.063 |
| panel-logit-v3 | 4h | 4h | closes higher | 1860 | 0.258 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1860 | 0.256 | 0.250 | -0.026 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1860 | 0.010 | 0.014 | +0.325 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1860 | 0.081 | 0.101 | +0.190 |
| panel-logit-v3 | 4h | 4h | range widens | 1860 | 0.231 | 0.252 | +0.081 |
| panel-logit-v3 | 4h | 4h | shape | 1860 | 0.656 | 0.678 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1860 | 0.230 | 0.251 | +0.086 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-13 08:00 | 0.123734 | 1% | 37% | 71% | 66% | 29% | 22% | range 40% |
| AVAX | 12-13 08:00 | 5.842 | 6% | 8% | 66% | 48% | 32% | 38% | range 40% |
| COMP | 12-13 08:00 | 11.55 | 9% | 10% | 74% | 65% | 30% | 42% | range 41% |
| DOGE | 12-13 08:00 | 0.048075 | 3% | 29% | 66% | 80% | 41% | 33% | trend down 39% |
| DOT | 12-13 08:00 | 0.5517 | 12% | 12% | 59% | 77% | 34% | 41% | trend down 41% |
| ETH | 12-13 08:00 | 1474.36 | 3% | 14% | 66% | 72% | 47% | 49% | range 47% |
| HBAR | 12-13 08:00 | 0.04747 | 5% | 24% | 65% | 77% | 44% | 38% | range 31% |
| LINK | 12-13 08:00 | 7.21122 | 2% | 18% | 69% | 76% | 36% | 44% | range 42% |
| LTC | 12-13 08:00 | 40.16 | 41% | 1% | 52% | 62% | 42% | 44% | range 43% |
| NEAR | 12-13 08:00 | 2.4927 | 3% | 44% | 46% | 46% | 51% | 54% | range 42% |
| SOL | 12-13 08:00 | 57.44 | 2% | 35% | 64% | 74% | 35% | 40% | range 34% |
| SUI | 12-13 08:00 | 0.583 | 3% | 21% | 74% | 78% | 34% | 27% | range 46% |
| TON | 12-13 08:00 | 0.772 | 0% | 14% | 76% | 79% | 40% | 31% | range 33% |
| XRP | 12-13 08:00 | 0.782 | 2% | 19% | 74% | 76% | 33% | 31% | trend down 38% |
| ZEC | 12-13 08:00 | 718.82 | 2% | 28% | 81% | 75% | 57% | 52% | trend up 36% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-12 00:00 | 0.123395 | 30% | 54% | 38% | 36% | 52% | 52% | range 38% |
| AVAX | 12-12 00:00 | 5.718 | 27% | 41% | 50% | 42% | 32% | 44% | range 39% |
| COMP | 12-12 00:00 | 11.53 | 35% | 13% | 25% | 30% | 51% | 62% | range 37% |
| DOGE | 12-12 00:00 | 0.0475649 | 37% | 40% | 48% | 28% | 48% | 44% | range 45% |
| DOT | 12-12 00:00 | 0.5383 | 26% | 24% | 14% | 12% | 55% | 52% | range 46% |
| ETH | 12-12 00:00 | 1457.51 | 55% | 33% | 48% | 32% | 48% | 61% | range 44% |
| HBAR | 12-12 00:00 | 0.04691 | 11% | 77% | 35% | 28% | 41% | 33% | breakdown 37% |
| LINK | 12-12 00:00 | 7.12587 | 37% | 48% | 45% | 26% | 59% | 80% | range 39% |
| LTC | 12-12 00:00 | 39.85 | 69% | 14% | 28% | 42% | 23% | 44% | range 44% |
| NEAR | 12-12 00:00 | 2.4728 | 15% | 63% | 39% | 19% | 63% | 62% | range 38% |
| SOL | 12-12 00:00 | 57.08 | 18% | 70% | 46% | 21% | 33% | 48% | range 50% |
| SUI | 12-12 00:00 | 0.5781 | 37% | 51% | 57% | 48% | 52% | 57% | range 50% |
| TON | 12-12 00:00 | 0.785 | 36% | 19% | 22% | 27% | 45% | 55% | range 55% |
| XRP | 12-12 00:00 | 0.77718 | 30% | 52% | 36% | 22% | 48% | 36% | range 46% |
| ZEC | 12-12 00:00 | 713.91 | 22% | 63% | 40% | 17% | 44% | 41% | breakdown 29% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
