# Zobiris live prediction panel

Updated 2026-12-18 20:29 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2895 predictions logged; 5610 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 810 | 0.254 | 0.248 | -0.026 |
| panel-logit-v3 | 1d | 1d | beats BTC | 810 | 0.256 | 0.252 | -0.016 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 810 | 0.037 | 0.057 | +0.354 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 810 | 0.169 | 0.226 | +0.249 |
| panel-logit-v3 | 1d | 1d | range widens | 810 | 0.212 | 0.250 | +0.150 |
| panel-logit-v3 | 1d | 1d | shape | 810 | 0.722 | 0.732 | +0.013 |
| panel-logit-v3 | 1d | 1d | volume rises | 810 | 0.210 | 0.251 | +0.164 |
| panel-logit-v3 | 1d | 7d | closes higher | 720 | 0.239 | 0.207 | -0.154 |
| panel-logit-v3 | 1d | 7d | beats BTC | 720 | 0.255 | 0.269 | +0.054 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 720 | 0.123 | 0.180 | +0.317 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 720 | 0.192 | 0.254 | +0.244 |
| panel-logit-v3 | 1d | 7d | range widens | 720 | 0.212 | 0.251 | +0.155 |
| panel-logit-v3 | 1d | 7d | shape | 720 | 0.789 | 0.798 | +0.012 |
| panel-logit-v3 | 1d | 7d | volume rises | 720 | 0.209 | 0.246 | +0.151 |
| panel-logit-v3 | 4h | 24h | closes higher | 1995 | 0.275 | 0.250 | -0.103 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1995 | 0.271 | 0.250 | -0.084 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1995 | 0.037 | 0.057 | +0.351 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1995 | 0.180 | 0.218 | +0.173 |
| panel-logit-v3 | 4h | 24h | range widens | 1995 | 0.236 | 0.252 | +0.061 |
| panel-logit-v3 | 4h | 24h | shape | 1995 | 0.737 | 0.740 | +0.004 |
| panel-logit-v3 | 4h | 24h | volume rises | 1995 | 0.237 | 0.252 | +0.058 |
| panel-logit-v3 | 4h | 4h | closes higher | 2025 | 0.259 | 0.250 | -0.037 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2025 | 0.256 | 0.250 | -0.023 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2025 | 0.011 | 0.016 | +0.291 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2025 | 0.082 | 0.102 | +0.197 |
| panel-logit-v3 | 4h | 4h | range widens | 2025 | 0.232 | 0.252 | +0.077 |
| panel-logit-v3 | 4h | 4h | shape | 2025 | 0.662 | 0.683 | +0.030 |
| panel-logit-v3 | 4h | 4h | volume rises | 2025 | 0.228 | 0.251 | +0.091 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-18 16:00 | 0.129791 | 23% | 8% | 53% | 41% | 32% | 48% | range 36% |
| AVAX | 12-18 16:00 | 6.011 | 25% | 5% | 51% | 42% | 43% | 58% | trend down 40% |
| COMP | 12-18 16:00 | 10.35 | 5% | 21% | 41% | 52% | 48% | 57% | range 40% |
| DOGE | 12-18 16:00 | 0.0474628 | 19% | 6% | 48% | 52% | 33% | 44% | range 44% |
| DOT | 12-18 16:00 | 0.5812 | 37% | 4% | 64% | 61% | 41% | 51% | range 39% |
| ETH | 12-18 16:00 | 1498 | 24% | 4% | 30% | 34% | 26% | 28% | range 47% |
| HBAR | 12-18 16:00 | 0.04751 | 29% | 11% | 59% | 66% | 52% | 61% | range 32% |
| LINK | 12-18 16:00 | 7.76537 | 60% | 3% | 37% | 46% | 40% | 48% | range 35% |
| LTC | 12-18 16:00 | 41.65 | 54% | 3% | 57% | 68% | 47% | 60% | range 44% |
| NEAR | 12-18 16:00 | 2.3482 | 12% | 16% | 47% | 52% | 31% | 39% | range 48% |
| SOL | 12-18 16:00 | 57.61 | 23% | 7% | 29% | 32% | 25% | 47% | range 40% |
| SUI | 12-18 16:00 | 0.5846 | 20% | 6% | 46% | 45% | 36% | 40% | range 40% |
| TON | 12-18 16:00 | 0.756 | 9% | 7% | 44% | 45% | 35% | 44% | range 39% |
| XRP | 12-18 16:00 | 0.77143 | 8% | 10% | 39% | 47% | 26% | 44% | range 48% |
| ZEC | 12-18 16:00 | 664.13 | 12% | 12% | 49% | 42% | 34% | 42% | range 46% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-17 00:00 | 0.126852 | 63% | 22% | 40% | 59% | 36% | 50% | range 36% |
| AVAX | 12-17 00:00 | 5.9 | 51% | 22% | 39% | 46% | 38% | 48% | range 43% |
| COMP | 12-17 00:00 | 10.56 | 29% | 46% | 43% | 26% | 47% | 67% | range 41% |
| DOGE | 12-17 00:00 | 0.045592 | 30% | 38% | 38% | 41% | 36% | 41% | range 45% |
| DOT | 12-17 00:00 | 0.5699 | 42% | 14% | 20% | 30% | 43% | 49% | range 47% |
| ETH | 12-17 00:00 | 1435.42 | 48% | 30% | 33% | 38% | 42% | 57% | range 53% |
| HBAR | 12-17 00:00 | 0.04705 | 44% | 28% | 34% | 33% | 38% | 41% | range 41% |
| LINK | 12-17 00:00 | 7.44615 | 73% | 28% | 30% | 51% | 36% | 60% | failed breakout 32% |
| LTC | 12-17 00:00 | 41 | 66% | 10% | 19% | 44% | 39% | 51% | range 36% |
| NEAR | 12-17 00:00 | 2.2324 | 27% | 54% | 41% | 32% | 70% | 72% | range 37% |
| SOL | 12-17 00:00 | 56.04 | 31% | 44% | 38% | 34% | 33% | 42% | range 52% |
| SUI | 12-17 00:00 | 0.5581 | 34% | 36% | 40% | 46% | 37% | 41% | range 42% |
| TON | 12-17 00:00 | 0.755 | 48% | 31% | 37% | 44% | 38% | 47% | range 47% |
| XRP | 12-17 00:00 | 0.76127 | 44% | 25% | 34% | 47% | 48% | 52% | range 53% |
| ZEC | 12-17 00:00 | 656.27 | 31% | 45% | 42% | 22% | 43% | 42% | range 26% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
