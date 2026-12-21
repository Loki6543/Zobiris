# Zobiris live prediction panel

Updated 2026-12-21 05:21 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3075 predictions logged; 5955 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 2115 | 0.275 | 0.250 | -0.102 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2115 | 0.271 | 0.250 | -0.084 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2115 | 0.051 | 0.075 | +0.330 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2115 | 0.171 | 0.209 | +0.182 |
| panel-logit-v3 | 4h | 24h | range widens | 2115 | 0.236 | 0.252 | +0.062 |
| panel-logit-v3 | 4h | 24h | shape | 2115 | 0.744 | 0.746 | +0.003 |
| panel-logit-v3 | 4h | 24h | volume rises | 2115 | 0.237 | 0.252 | +0.059 |
| panel-logit-v3 | 4h | 4h | closes higher | 2160 | 0.259 | 0.250 | -0.036 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2160 | 0.255 | 0.250 | -0.020 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2160 | 0.018 | 0.024 | +0.255 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2160 | 0.077 | 0.096 | +0.199 |
| panel-logit-v3 | 4h | 4h | range widens | 2160 | 0.230 | 0.251 | +0.086 |
| panel-logit-v3 | 4h | 4h | shape | 2160 | 0.661 | 0.681 | +0.029 |
| panel-logit-v3 | 4h | 4h | volume rises | 2160 | 0.225 | 0.251 | +0.102 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-21 00:00 | 0.130514 | 9% | 9% | 58% | 55% | 47% | 54% | range 36% |
| AVAX | 12-21 00:00 | 5.913 | 11% | 14% | 60% | 53% | 55% | 51% | trend down 30% |
| COMP | 12-21 00:00 | 9.89 | 5% | 41% | 57% | 61% | 45% | 48% | range 37% |
| DOGE | 12-21 00:00 | 0.0480737 | 6% | 21% | 43% | 37% | 36% | 44% | range 34% |
| DOT | 12-21 00:00 | 0.5787 | 14% | 11% | 61% | 58% | 42% | 42% | range 41% |
| ETH | 12-21 00:00 | 1503.48 | 5% | 14% | 37% | 44% | 45% | 39% | range 52% |
| HBAR | 12-21 00:00 | 0.0468 | 10% | 21% | 66% | 64% | 41% | 41% | range 37% |
| LINK | 12-21 00:00 | 7.78624 | 13% | 13% | 58% | 57% | 48% | 49% | range 35% |
| LTC | 12-21 00:00 | 42.72 | 17% | 9% | 70% | 69% | 43% | 38% | trend down 28% |
| NEAR | 12-21 00:00 | 2.316 | 8% | 15% | 74% | 70% | 59% | 62% | trend up 42% |
| SOL | 12-21 00:00 | 58.94 | 12% | 12% | 62% | 61% | 42% | 55% | trend down 36% |
| SUI | 12-21 00:00 | 0.5823 | 7% | 22% | 53% | 42% | 44% | 50% | range 33% |
| TON | 12-21 00:00 | 0.757 | 6% | 9% | 56% | 66% | 34% | 28% | trend down 43% |
| XRP | 12-21 00:00 | 0.76535 | 3% | 26% | 63% | 67% | 39% | 39% | range 38% |
| ZEC | 12-21 00:00 | 658.07 | 7% | 30% | 75% | 68% | 43% | 44% | trend down 27% |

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
