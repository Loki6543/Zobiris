# Zobiris live prediction panel

Updated 2026-12-19 19:46 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2955 predictions logged; 5715 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 825 | 0.255 | 0.248 | -0.026 |
| panel-logit-v3 | 1d | 1d | beats BTC | 825 | 0.256 | 0.252 | -0.016 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 825 | 0.040 | 0.060 | +0.338 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 825 | 0.167 | 0.223 | +0.249 |
| panel-logit-v3 | 1d | 1d | range widens | 825 | 0.211 | 0.250 | +0.156 |
| panel-logit-v3 | 1d | 1d | shape | 825 | 0.722 | 0.732 | +0.014 |
| panel-logit-v3 | 1d | 1d | volume rises | 825 | 0.210 | 0.251 | +0.163 |
| panel-logit-v3 | 1d | 7d | closes higher | 735 | 0.241 | 0.209 | -0.154 |
| panel-logit-v3 | 1d | 7d | beats BTC | 735 | 0.256 | 0.270 | +0.054 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 735 | 0.124 | 0.181 | +0.312 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 735 | 0.191 | 0.255 | +0.251 |
| panel-logit-v3 | 1d | 7d | range widens | 735 | 0.211 | 0.251 | +0.158 |
| panel-logit-v3 | 1d | 7d | shape | 735 | 0.789 | 0.798 | +0.012 |
| panel-logit-v3 | 1d | 7d | volume rises | 735 | 0.208 | 0.246 | +0.155 |
| panel-logit-v3 | 4h | 24h | closes higher | 2025 | 0.277 | 0.250 | -0.105 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2025 | 0.271 | 0.250 | -0.084 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2025 | 0.044 | 0.065 | +0.322 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2025 | 0.178 | 0.216 | +0.174 |
| panel-logit-v3 | 4h | 24h | range widens | 2025 | 0.237 | 0.252 | +0.058 |
| panel-logit-v3 | 4h | 24h | shape | 2025 | 0.742 | 0.745 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2025 | 0.238 | 0.251 | +0.055 |
| panel-logit-v3 | 4h | 4h | closes higher | 2070 | 0.259 | 0.250 | -0.038 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2070 | 0.256 | 0.250 | -0.021 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2070 | 0.017 | 0.023 | +0.270 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2070 | 0.080 | 0.100 | +0.198 |
| panel-logit-v3 | 4h | 4h | range widens | 2070 | 0.232 | 0.251 | +0.078 |
| panel-logit-v3 | 4h | 4h | shape | 2070 | 0.662 | 0.683 | +0.030 |
| panel-logit-v3 | 4h | 4h | volume rises | 2070 | 0.227 | 0.251 | +0.095 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-19 12:00 | 0.134115 | 31% | 4% | 42% | 34% | 45% | 43% | range 43% |
| AVAX | 12-19 12:00 | 6.128 | 28% | 5% | 55% | 41% | 52% | 50% | range 35% |
| COMP | 12-19 12:00 | 10.45 | 9% | 16% | 51% | 52% | 53% | 58% | range 54% |
| DOGE | 12-19 12:00 | 0.05028 | 47% | 2% | 42% | 44% | 32% | 34% | range 50% |
| DOT | 12-19 12:00 | 0.5933 | 41% | 3% | 57% | 44% | 40% | 34% | range 62% |
| ETH | 12-19 12:00 | 1562.19 | 28% | 2% | 27% | 32% | 33% | 25% | range 53% |
| HBAR | 12-19 12:00 | 0.04835 | 27% | 6% | 47% | 49% | 60% | 55% | range 39% |
| LINK | 12-19 12:00 | 7.95932 | 63% | 3% | 47% | 46% | 50% | 38% | range 36% |
| LTC | 12-19 12:00 | 43.22 | 56% | 2% | 46% | 37% | 60% | 55% | range 39% |
| NEAR | 12-19 12:00 | 2.3772 | 7% | 16% | 60% | 59% | 33% | 41% | range 47% |
| SOL | 12-19 12:00 | 60.27 | 33% | 3% | 30% | 30% | 19% | 32% | trend down 45% |
| SUI | 12-19 12:00 | 0.6016 | 29% | 12% | 43% | 47% | 41% | 42% | range 36% |
| TON | 12-19 12:00 | 0.763 | 13% | 4% | 45% | 49% | 36% | 36% | range 42% |
| XRP | 12-19 12:00 | 0.79726 | 13% | 2% | 34% | 35% | 36% | 26% | range 54% |
| ZEC | 12-19 12:00 | 665.96 | 6% | 16% | 62% | 45% | 38% | 39% | range 37% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-18 00:00 | 0.131105 | 71% | 14% | 38% | 51% | 34% | 41% | range 43% |
| AVAX | 12-18 00:00 | 6.057 | 66% | 13% | 30% | 43% | 37% | 40% | range 40% |
| COMP | 12-18 00:00 | 10.41 | 25% | 29% | 34% | 29% | 45% | 68% | range 49% |
| DOGE | 12-18 00:00 | 0.0478896 | 61% | 16% | 45% | 48% | 32% | 37% | range 43% |
| DOT | 12-18 00:00 | 0.5833 | 60% | 10% | 18% | 20% | 55% | 53% | range 44% |
| ETH | 12-18 00:00 | 1514.6 | 68% | 11% | 25% | 36% | 41% | 51% | range 56% |
| HBAR | 12-18 00:00 | 0.04759 | 45% | 21% | 36% | 32% | 36% | 37% | range 46% |
| LINK | 12-18 00:00 | 7.83499 | 88% | 14% | 28% | 51% | 42% | 57% | failed breakout 41% |
| LTC | 12-18 00:00 | 41.75 | 65% | 10% | 15% | 34% | 41% | 52% | range 38% |
| NEAR | 12-18 00:00 | 2.3527 | 50% | 39% | 45% | 42% | 57% | 57% | failed breakout 33% |
| SOL | 12-18 00:00 | 57.69 | 55% | 23% | 29% | 35% | 34% | 44% | range 56% |
| SUI | 12-18 00:00 | 0.5899 | 71% | 28% | 48% | 62% | 39% | 40% | failed breakout 31% |
| TON | 12-18 00:00 | 0.75 | 44% | 34% | 39% | 44% | 38% | 51% | range 44% |
| XRP | 12-18 00:00 | 0.77011 | 51% | 18% | 35% | 50% | 43% | 51% | range 55% |
| ZEC | 12-18 00:00 | 674.44 | 44% | 32% | 39% | 21% | 38% | 36% | range 25% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
