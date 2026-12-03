# Zobiris live prediction panel

Updated 2026-12-03 18:04 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2235 predictions logged; 4320 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 585 | 0.250 | 0.247 | -0.014 |
| panel-logit-v3 | 1d | 1d | beats BTC | 585 | 0.250 | 0.250 | -0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 585 | 0.032 | 0.052 | +0.389 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 585 | 0.163 | 0.221 | +0.263 |
| panel-logit-v3 | 1d | 1d | range widens | 585 | 0.208 | 0.250 | +0.169 |
| panel-logit-v3 | 1d | 1d | shape | 585 | 0.724 | 0.733 | +0.012 |
| panel-logit-v3 | 1d | 1d | volume rises | 585 | 0.206 | 0.251 | +0.181 |
| panel-logit-v3 | 1d | 7d | closes higher | 495 | 0.245 | 0.207 | -0.187 |
| panel-logit-v3 | 1d | 7d | beats BTC | 495 | 0.239 | 0.255 | +0.060 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 495 | 0.125 | 0.182 | +0.313 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 495 | 0.166 | 0.256 | +0.350 |
| panel-logit-v3 | 1d | 7d | range widens | 495 | 0.234 | 0.251 | +0.068 |
| panel-logit-v3 | 1d | 7d | shape | 495 | 0.780 | 0.792 | +0.016 |
| panel-logit-v3 | 1d | 7d | volume rises | 495 | 0.218 | 0.242 | +0.102 |
| panel-logit-v3 | 4h | 24h | closes higher | 1590 | 0.275 | 0.248 | -0.107 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1590 | 0.271 | 0.249 | -0.092 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1590 | 0.032 | 0.052 | +0.388 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1590 | 0.188 | 0.227 | +0.174 |
| panel-logit-v3 | 4h | 24h | range widens | 1590 | 0.233 | 0.252 | +0.074 |
| panel-logit-v3 | 4h | 24h | shape | 1590 | 0.731 | 0.740 | +0.012 |
| panel-logit-v3 | 4h | 24h | volume rises | 1590 | 0.231 | 0.251 | +0.078 |
| panel-logit-v3 | 4h | 4h | closes higher | 1590 | 0.258 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1590 | 0.257 | 0.250 | -0.028 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1590 | 0.010 | 0.013 | +0.254 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1590 | 0.082 | 0.106 | +0.233 |
| panel-logit-v3 | 4h | 4h | range widens | 1590 | 0.231 | 0.252 | +0.086 |
| panel-logit-v3 | 4h | 4h | shape | 1590 | 0.656 | 0.682 | +0.037 |
| panel-logit-v3 | 4h | 4h | volume rises | 1590 | 0.231 | 0.252 | +0.083 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-03 12:00 | 0.142413 | 4% | 9% | 7% | 13% | 67% | 70% | failed breakout 27% |
| AVAX | 12-03 12:00 | 6.305 | 3% | 5% | 6% | 16% | 46% | 35% | range 41% |
| COMP | 12-03 12:00 | 18.03 | 18% | 6% | 20% | 31% | 70% | 68% | range 38% |
| DOGE | 12-03 12:00 | 0.0566811 | 5% | 5% | 6% | 7% | 47% | 47% | range 68% |
| DOT | 12-03 12:00 | 0.6594 | 14% | 1% | 7% | 8% | 51% | 59% | range 68% |
| ETH | 12-03 12:00 | 1610.56 | 4% | 8% | 5% | 6% | 73% | 82% | range 81% |
| HBAR | 12-03 12:00 | 0.05212 | 16% | 3% | 5% | 9% | 31% | 22% | range 44% |
| LINK | 12-03 12:00 | 8.7512 | 9% | 15% | 12% | 22% | 66% | 79% | range 36% |
| LTC | 12-03 12:00 | 40.66 | 5% | 15% | 12% | 8% | 44% | 39% | range 41% |
| NEAR | 12-03 12:00 | 3.5115 | 86% | 2% | 4% | 19% | 73% | 67% | failed breakout 61% |
| SOL | 12-03 12:00 | 68.08 | 10% | 4% | 4% | 4% | 64% | 61% | range 68% |
| SUI | 12-03 12:00 | 0.6549 | 9% | 2% | 3% | 10% | 65% | 72% | range 56% |
| TON | 12-03 12:00 | 0.892 | 2% | 18% | 12% | 14% | 56% | 68% | trend up 38% |
| XRP | 12-03 12:00 | 0.88912 | 3% | 39% | 12% | 20% | 50% | 65% | range 38% |
| ZEC | 12-03 12:00 | 885.75 | 53% | 0% | 2% | 6% | 43% | 40% | range 46% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-02 00:00 | 0.143566 | 35% | 73% | 64% | 55% | 40% | 44% | breakdown 37% |
| AVAX | 12-02 00:00 | 6.367 | 28% | 75% | 68% | 57% | 49% | 53% | breakdown 29% |
| COMP | 12-02 00:00 | 17.95 | 54% | 56% | 66% | 51% | 43% | 35% | breakdown 28% |
| DOGE | 12-02 00:00 | 0.0577168 | 25% | 67% | 51% | 39% | 38% | 34% | breakdown 31% |
| DOT | 12-02 00:00 | 0.6583 | 32% | 57% | 56% | 48% | 42% | 37% | breakdown 29% |
| ETH | 12-02 00:00 | 1645.02 | 35% | 56% | 55% | 55% | 44% | 55% | breakdown 26% |
| HBAR | 12-02 00:00 | 0.04991 | 20% | 73% | 44% | 44% | 51% | 43% | breakdown 36% |
| LINK | 12-02 00:00 | 8.84059 | 37% | 73% | 64% | 38% | 50% | 55% | breakdown 36% |
| LTC | 12-02 00:00 | 41.63 | 20% | 73% | 55% | 36% | 41% | 50% | range 35% |
| NEAR | 12-02 00:00 | 3.1401 | 36% | 44% | 48% | 37% | 46% | 47% | range 28% |
| SOL | 12-02 00:00 | 70.47 | 39% | 66% | 69% | 56% | 48% | 48% | range 30% |
| SUI | 12-02 00:00 | 0.6577 | 37% | 57% | 57% | 52% | 52% | 44% | range 36% |
| TON | 12-02 00:00 | 0.928 | 13% | 79% | 47% | 42% | 40% | 42% | range 30% |
| XRP | 12-02 00:00 | 0.92613 | 30% | 77% | 63% | 56% | 43% | 44% | breakdown 36% |
| ZEC | 12-02 00:00 | 769.13 | 40% | 50% | 50% | 36% | 50% | 55% | failed breakout 30% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
