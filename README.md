# Zobiris live prediction panel

Updated 2026-12-19 22:58 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2970 predictions logged; 5745 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 2040 | 0.278 | 0.251 | -0.108 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2040 | 0.271 | 0.250 | -0.084 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2040 | 0.046 | 0.069 | +0.324 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2040 | 0.177 | 0.215 | +0.175 |
| panel-logit-v3 | 4h | 24h | range widens | 2040 | 0.237 | 0.252 | +0.057 |
| panel-logit-v3 | 4h | 24h | shape | 2040 | 0.743 | 0.745 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2040 | 0.238 | 0.251 | +0.055 |
| panel-logit-v3 | 4h | 4h | closes higher | 2085 | 0.259 | 0.250 | -0.038 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2085 | 0.256 | 0.250 | -0.021 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2085 | 0.017 | 0.023 | +0.267 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2085 | 0.079 | 0.099 | +0.198 |
| panel-logit-v3 | 4h | 4h | range widens | 2085 | 0.231 | 0.252 | +0.080 |
| panel-logit-v3 | 4h | 4h | shape | 2085 | 0.662 | 0.682 | +0.029 |
| panel-logit-v3 | 4h | 4h | volume rises | 2085 | 0.227 | 0.251 | +0.096 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-19 16:00 | 0.133183 | 24% | 4% | 40% | 36% | 48% | 48% | range 48% |
| AVAX | 12-19 16:00 | 6.106 | 35% | 5% | 51% | 40% | 52% | 52% | range 32% |
| COMP | 12-19 16:00 | 10.18 | 4% | 27% | 46% | 51% | 58% | 59% | range 54% |
| DOGE | 12-19 16:00 | 0.049787 | 32% | 4% | 41% | 52% | 34% | 36% | range 47% |
| DOT | 12-19 16:00 | 0.5919 | 49% | 4% | 63% | 55% | 52% | 50% | range 40% |
| ETH | 12-19 16:00 | 1542.79 | 28% | 4% | 36% | 40% | 39% | 32% | range 53% |
| HBAR | 12-19 16:00 | 0.04816 | 26% | 8% | 46% | 50% | 63% | 57% | range 46% |
| LINK | 12-19 16:00 | 7.85761 | 46% | 5% | 40% | 42% | 54% | 48% | range 42% |
| LTC | 12-19 16:00 | 43.65 | 70% | 3% | 53% | 61% | 59% | 54% | range 31% |
| NEAR | 12-19 16:00 | 2.3886 | 10% | 9% | 66% | 69% | 46% | 48% | range 33% |
| SOL | 12-19 16:00 | 59.85 | 28% | 4% | 28% | 30% | 26% | 44% | trend down 41% |
| SUI | 12-19 16:00 | 0.6018 | 27% | 10% | 40% | 36% | 44% | 47% | range 35% |
| TON | 12-19 16:00 | 0.766 | 13% | 3% | 35% | 46% | 34% | 32% | range 48% |
| XRP | 12-19 16:00 | 0.79019 | 11% | 4% | 39% | 50% | 34% | 36% | range 52% |
| ZEC | 12-19 16:00 | 674.71 | 16% | 10% | 60% | 51% | 40% | 37% | range 35% |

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
