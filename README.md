# Zobiris live prediction panel

Updated 2026-12-25 15:39 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3330 predictions logged; 6465 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 915 | 0.256 | 0.249 | -0.028 |
| panel-logit-v3 | 1d | 1d | beats BTC | 915 | 0.254 | 0.250 | -0.013 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 915 | 0.051 | 0.073 | +0.301 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 915 | 0.155 | 0.209 | +0.258 |
| panel-logit-v3 | 1d | 1d | range widens | 915 | 0.211 | 0.250 | +0.156 |
| panel-logit-v3 | 1d | 1d | shape | 915 | 0.722 | 0.732 | +0.013 |
| panel-logit-v3 | 1d | 1d | volume rises | 915 | 0.208 | 0.251 | +0.170 |
| panel-logit-v3 | 1d | 7d | closes higher | 825 | 0.248 | 0.220 | -0.129 |
| panel-logit-v3 | 1d | 7d | beats BTC | 825 | 0.258 | 0.271 | +0.047 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 825 | 0.143 | 0.191 | +0.250 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 825 | 0.192 | 0.255 | +0.247 |
| panel-logit-v3 | 1d | 7d | range widens | 825 | 0.218 | 0.251 | +0.134 |
| panel-logit-v3 | 1d | 7d | shape | 825 | 0.800 | 0.802 | +0.002 |
| panel-logit-v3 | 1d | 7d | volume rises | 825 | 0.213 | 0.246 | +0.135 |
| panel-logit-v3 | 4h | 24h | closes higher | 2310 | 0.275 | 0.251 | -0.098 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2310 | 0.269 | 0.249 | -0.080 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2310 | 0.056 | 0.078 | +0.281 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2310 | 0.162 | 0.201 | +0.191 |
| panel-logit-v3 | 4h | 24h | range widens | 2310 | 0.233 | 0.252 | +0.075 |
| panel-logit-v3 | 4h | 24h | shape | 2310 | 0.749 | 0.750 | +0.001 |
| panel-logit-v3 | 4h | 24h | volume rises | 2310 | 0.234 | 0.251 | +0.068 |
| panel-logit-v3 | 4h | 4h | closes higher | 2355 | 0.259 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2355 | 0.255 | 0.250 | -0.018 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2355 | 0.017 | 0.022 | +0.222 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2355 | 0.072 | 0.090 | +0.197 |
| panel-logit-v3 | 4h | 4h | range widens | 2355 | 0.229 | 0.251 | +0.086 |
| panel-logit-v3 | 4h | 4h | shape | 2355 | 0.660 | 0.679 | +0.028 |
| panel-logit-v3 | 4h | 4h | volume rises | 2355 | 0.222 | 0.250 | +0.111 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-25 08:00 | 0.132882 | 15% | 11% | 32% | 34% | 34% | 30% | range 44% |
| AVAX | 12-25 08:00 | 6.015 | 19% | 8% | 37% | 40% | 45% | 44% | range 46% |
| COMP | 12-25 08:00 | 10.25 | 32% | 4% | 34% | 44% | 65% | 66% | range 47% |
| DOGE | 12-25 08:00 | 0.0509382 | 32% | 5% | 22% | 18% | 36% | 33% | range 56% |
| DOT | 12-25 08:00 | 0.576 | 44% | 5% | 44% | 50% | 64% | 60% | range 43% |
| ETH | 12-25 08:00 | 1609.21 | 56% | 2% | 30% | 35% | 36% | 33% | range 47% |
| HBAR | 12-25 08:00 | 0.04821 | 30% | 5% | 40% | 41% | 58% | 51% | range 28% |
| LINK | 12-25 08:00 | 8.00954 | 44% | 6% | 38% | 43% | 54% | 59% | range 34% |
| LTC | 12-25 08:00 | 42.38 | 18% | 14% | 32% | 29% | 54% | 53% | range 35% |
| NEAR | 12-25 08:00 | 2.2715 | 15% | 16% | 46% | 51% | 35% | 37% | range 52% |
| SOL | 12-25 08:00 | 62.35 | 55% | 3% | 31% | 37% | 23% | 37% | trend down 34% |
| SUI | 12-25 08:00 | 0.5982 | 24% | 7% | 48% | 47% | 36% | 36% | trend down 38% |
| TON | 12-25 08:00 | 0.747 | 10% | 6% | 48% | 53% | 52% | 50% | range 47% |
| XRP | 12-25 08:00 | 0.82981 | 50% | 3% | 23% | 35% | 24% | 20% | trend down 40% |
| ZEC | 12-25 08:00 | 824.16 | 52% | 1% | 14% | 18% | 30% | 32% | range 68% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-24 00:00 | 0.131036 | 72% | 26% | 53% | 55% | 52% | 48% | range 31% |
| AVAX | 12-24 00:00 | 5.969 | 58% | 25% | 48% | 46% | 42% | 36% | range 34% |
| COMP | 12-24 00:00 | 10.19 | 54% | 12% | 33% | 36% | 51% | 69% | range 52% |
| DOGE | 12-24 00:00 | 0.0501712 | 45% | 12% | 29% | 37% | 27% | 35% | range 47% |
| DOT | 12-24 00:00 | 0.559 | 44% | 60% | 52% | 39% | 40% | 38% | breakdown 25% |
| ETH | 12-24 00:00 | 1560 | 77% | 14% | 30% | 41% | 54% | 54% | range 41% |
| HBAR | 12-24 00:00 | 0.04791 | 55% | 33% | 57% | 53% | 45% | 28% | range 27% |
| LINK | 12-24 00:00 | 7.91924 | 82% | 22% | 55% | 50% | 57% | 64% | breakout up 27% |
| LTC | 12-24 00:00 | 42.61 | 72% | 23% | 41% | 48% | 51% | 37% | range 27% |
| NEAR | 12-24 00:00 | 2.2475 | 64% | 48% | 57% | 48% | 52% | 46% | failed breakout 24% |
| SOL | 12-24 00:00 | 61.18 | 75% | 22% | 35% | 44% | 46% | 43% | failed breakout 29% |
| SUI | 12-24 00:00 | 0.5839 | 71% | 42% | 56% | 60% | 48% | 45% | failed breakout 26% |
| TON | 12-24 00:00 | 0.739 | 55% | 38% | 54% | 61% | 40% | 45% | range 34% |
| XRP | 12-24 00:00 | 0.81044 | 74% | 8% | 43% | 64% | 52% | 47% | range 39% |
| ZEC | 12-24 00:00 | 807.72 | 77% | 8% | 22% | 38% | 37% | 40% | range 29% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
