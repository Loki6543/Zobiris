# Zobiris live prediction panel

Updated 2026-12-18 14:57 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2880 predictions logged; 5580 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 1980 | 0.275 | 0.250 | -0.103 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1980 | 0.271 | 0.250 | -0.083 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1980 | 0.036 | 0.057 | +0.358 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1980 | 0.181 | 0.218 | +0.172 |
| panel-logit-v3 | 4h | 24h | range widens | 1980 | 0.236 | 0.252 | +0.061 |
| panel-logit-v3 | 4h | 24h | shape | 1980 | 0.737 | 0.741 | +0.005 |
| panel-logit-v3 | 4h | 24h | volume rises | 1980 | 0.237 | 0.251 | +0.057 |
| panel-logit-v3 | 4h | 4h | closes higher | 2010 | 0.259 | 0.250 | -0.036 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2010 | 0.256 | 0.250 | -0.022 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2010 | 0.011 | 0.016 | +0.296 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2010 | 0.082 | 0.102 | +0.197 |
| panel-logit-v3 | 4h | 4h | range widens | 2010 | 0.233 | 0.252 | +0.075 |
| panel-logit-v3 | 4h | 4h | shape | 2010 | 0.660 | 0.681 | +0.031 |
| panel-logit-v3 | 4h | 4h | volume rises | 2010 | 0.228 | 0.251 | +0.090 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-18 08:00 | 0.126374 | 6% | 17% | 54% | 42% | 38% | 44% | range 41% |
| AVAX | 12-18 08:00 | 5.866 | 10% | 13% | 55% | 41% | 49% | 61% | trend down 39% |
| COMP | 12-18 08:00 | 10.15 | 3% | 44% | 42% | 49% | 49% | 49% | range 40% |
| DOGE | 12-18 08:00 | 0.0458066 | 7% | 18% | 43% | 37% | 34% | 40% | range 45% |
| DOT | 12-18 08:00 | 0.5633 | 13% | 15% | 60% | 52% | 38% | 46% | range 36% |
| ETH | 12-18 08:00 | 1438.73 | 7% | 11% | 28% | 26% | 39% | 41% | range 52% |
| HBAR | 12-18 08:00 | 0.04648 | 13% | 28% | 54% | 54% | 48% | 56% | range 31% |
| LINK | 12-18 08:00 | 7.56903 | 46% | 6% | 45% | 49% | 43% | 48% | range 39% |
| LTC | 12-18 08:00 | 40.65 | 31% | 4% | 45% | 38% | 40% | 53% | range 53% |
| NEAR | 12-18 08:00 | 2.2409 | 5% | 53% | 54% | 51% | 43% | 48% | range 38% |
| SOL | 12-18 08:00 | 55.25 | 3% | 23% | 50% | 40% | 41% | 61% | range 47% |
| SUI | 12-18 08:00 | 0.56 | 9% | 25% | 53% | 42% | 40% | 43% | range 40% |
| TON | 12-18 08:00 | 0.736 | 4% | 22% | 56% | 55% | 34% | 48% | trend down 34% |
| XRP | 12-18 08:00 | 0.75928 | 3% | 18% | 42% | 45% | 30% | 38% | range 48% |
| ZEC | 12-18 08:00 | 640.1 | 5% | 23% | 65% | 33% | 46% | 51% | range 48% |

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
