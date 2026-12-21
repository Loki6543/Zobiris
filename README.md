# Zobiris live prediction panel

Updated 2026-12-21 17:51 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3090 predictions logged; 6000 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 855 | 0.255 | 0.248 | -0.027 |
| panel-logit-v3 | 1d | 1d | beats BTC | 855 | 0.255 | 0.252 | -0.015 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 855 | 0.047 | 0.071 | +0.345 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 855 | 0.162 | 0.217 | +0.252 |
| panel-logit-v3 | 1d | 1d | range widens | 855 | 0.212 | 0.250 | +0.153 |
| panel-logit-v3 | 1d | 1d | shape | 855 | 0.722 | 0.733 | +0.015 |
| panel-logit-v3 | 1d | 1d | volume rises | 855 | 0.209 | 0.250 | +0.164 |
| panel-logit-v3 | 1d | 7d | closes higher | 765 | 0.243 | 0.213 | -0.142 |
| panel-logit-v3 | 1d | 7d | beats BTC | 765 | 0.256 | 0.273 | +0.061 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 765 | 0.127 | 0.184 | +0.307 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 765 | 0.194 | 0.255 | +0.240 |
| panel-logit-v3 | 1d | 7d | range widens | 765 | 0.214 | 0.251 | +0.148 |
| panel-logit-v3 | 1d | 7d | shape | 765 | 0.795 | 0.800 | +0.006 |
| panel-logit-v3 | 1d | 7d | volume rises | 765 | 0.205 | 0.245 | +0.161 |
| panel-logit-v3 | 4h | 24h | closes higher | 2145 | 0.274 | 0.249 | -0.100 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2145 | 0.271 | 0.250 | -0.083 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2145 | 0.051 | 0.076 | +0.327 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2145 | 0.169 | 0.208 | +0.184 |
| panel-logit-v3 | 4h | 24h | range widens | 2145 | 0.235 | 0.252 | +0.065 |
| panel-logit-v3 | 4h | 24h | shape | 2145 | 0.745 | 0.748 | +0.004 |
| panel-logit-v3 | 4h | 24h | volume rises | 2145 | 0.237 | 0.252 | +0.059 |
| panel-logit-v3 | 4h | 4h | closes higher | 2175 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2175 | 0.255 | 0.250 | -0.019 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2175 | 0.018 | 0.024 | +0.256 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2175 | 0.076 | 0.095 | +0.199 |
| panel-logit-v3 | 4h | 4h | range widens | 2175 | 0.230 | 0.251 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 2175 | 0.661 | 0.681 | +0.029 |
| panel-logit-v3 | 4h | 4h | volume rises | 2175 | 0.225 | 0.251 | +0.101 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-21 12:00 | 0.126256 | 10% | 14% | 46% | 53% | 62% | 65% | trend up 27% |
| AVAX | 12-21 12:00 | 5.759 | 9% | 18% | 59% | 59% | 65% | 53% | trend up 32% |
| COMP | 12-21 12:00 | 9.3 | 3% | 45% | 39% | 46% | 62% | 57% | range 46% |
| DOGE | 12-21 12:00 | 0.0477719 | 8% | 25% | 56% | 45% | 38% | 47% | range 26% |
| DOT | 12-21 12:00 | 0.5498 | 5% | 25% | 60% | 65% | 54% | 52% | range 37% |
| ETH | 12-21 12:00 | 1480.1 | 4% | 20% | 50% | 51% | 46% | 44% | range 48% |
| HBAR | 12-21 12:00 | 0.04495 | 6% | 40% | 68% | 64% | 45% | 45% | range 33% |
| LINK | 12-21 12:00 | 7.69815 | 14% | 18% | 72% | 73% | 46% | 50% | range 34% |
| LTC | 12-21 12:00 | 41.58 | 14% | 17% | 66% | 62% | 36% | 32% | trend down 29% |
| NEAR | 12-21 12:00 | 2.2223 | 4% | 38% | 64% | 60% | 46% | 53% | trend up 26% |
| SOL | 12-21 12:00 | 57.72 | 11% | 16% | 61% | 56% | 53% | 64% | range 30% |
| SUI | 12-21 12:00 | 0.5663 | 5% | 39% | 56% | 46% | 46% | 49% | range 30% |
| TON | 12-21 12:00 | 0.724 | 4% | 33% | 58% | 63% | 42% | 46% | range 26% |
| XRP | 12-21 12:00 | 0.7489 | 3% | 43% | 63% | 69% | 44% | 54% | range 29% |
| ZEC | 12-21 12:00 | 625.66 | 5% | 53% | 54% | 64% | 53% | 52% | range 22% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-20 00:00 | 0.132403 | 57% | 21% | 33% | 42% | 39% | 39% | range 43% |
| AVAX | 12-20 00:00 | 5.98 | 51% | 30% | 33% | 32% | 50% | 47% | range 30% |
| COMP | 12-20 00:00 | 9.87 | 17% | 45% | 33% | 26% | 46% | 59% | range 46% |
| DOGE | 12-20 00:00 | 0.0487999 | 46% | 25% | 40% | 38% | 38% | 38% | range 34% |
| DOT | 12-20 00:00 | 0.5822 | 41% | 22% | 23% | 23% | 53% | 51% | range 36% |
| ETH | 12-20 00:00 | 1540.48 | 52% | 15% | 21% | 26% | 46% | 45% | range 64% |
| HBAR | 12-20 00:00 | 0.04725 | 24% | 41% | 35% | 26% | 40% | 33% | range 39% |
| LINK | 12-20 00:00 | 7.86123 | 73% | 26% | 30% | 36% | 42% | 57% | range 29% |
| LTC | 12-20 00:00 | 43.28 | 65% | 14% | 16% | 27% | 44% | 49% | range 37% |
| NEAR | 12-20 00:00 | 2.316 | 27% | 57% | 36% | 26% | 39% | 38% | breakdown 26% |
| SOL | 12-20 00:00 | 59.45 | 38% | 28% | 29% | 31% | 33% | 39% | range 63% |
| SUI | 12-20 00:00 | 0.5847 | 49% | 43% | 42% | 45% | 45% | 41% | range 29% |
| TON | 12-20 00:00 | 0.757 | 42% | 35% | 44% | 43% | 40% | 50% | range 46% |
| XRP | 12-20 00:00 | 0.77777 | 38% | 27% | 33% | 38% | 40% | 44% | range 53% |
| ZEC | 12-20 00:00 | 667.62 | 33% | 40% | 37% | 19% | 41% | 39% | range 31% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
