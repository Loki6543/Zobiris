# Zobiris live prediction panel

Updated 2026-12-25 05:51 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

3315 predictions logged; 6435 windows scored.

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
| panel-logit-v3 | 4h | 24h | closes higher | 2295 | 0.275 | 0.250 | -0.097 |
| panel-logit-v3 | 4h | 24h | beats BTC | 2295 | 0.270 | 0.250 | -0.080 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 2295 | 0.056 | 0.078 | +0.284 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 2295 | 0.163 | 0.201 | +0.191 |
| panel-logit-v3 | 4h | 24h | range widens | 2295 | 0.232 | 0.252 | +0.077 |
| panel-logit-v3 | 4h | 24h | shape | 2295 | 0.748 | 0.749 | +0.002 |
| panel-logit-v3 | 4h | 24h | volume rises | 2295 | 0.233 | 0.251 | +0.071 |
| panel-logit-v3 | 4h | 4h | closes higher | 2340 | 0.259 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 2340 | 0.255 | 0.250 | -0.019 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 2340 | 0.017 | 0.022 | +0.223 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 2340 | 0.073 | 0.091 | +0.197 |
| panel-logit-v3 | 4h | 4h | range widens | 2340 | 0.230 | 0.251 | +0.084 |
| panel-logit-v3 | 4h | 4h | shape | 2340 | 0.660 | 0.679 | +0.028 |
| panel-logit-v3 | 4h | 4h | volume rises | 2340 | 0.223 | 0.250 | +0.110 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-25 00:00 | 0.131164 | 8% | 12% | 28% | 24% | 35% | 30% | range 52% |
| AVAX | 12-25 00:00 | 5.963 | 12% | 7% | 37% | 23% | 42% | 48% | trend down 41% |
| COMP | 12-25 00:00 | 10.15 | 24% | 5% | 39% | 33% | 63% | 69% | range 54% |
| DOGE | 12-25 00:00 | 0.0500828 | 22% | 5% | 13% | 7% | 32% | 30% | range 64% |
| DOT | 12-25 00:00 | 0.5603 | 27% | 12% | 48% | 45% | 62% | 62% | range 48% |
| ETH | 12-25 00:00 | 1564.08 | 15% | 3% | 6% | 9% | 55% | 45% | range 73% |
| HBAR | 12-25 00:00 | 0.048 | 16% | 5% | 26% | 19% | 54% | 48% | range 38% |
| LINK | 12-25 00:00 | 7.90654 | 25% | 8% | 34% | 25% | 49% | 58% | range 38% |
| LTC | 12-25 00:00 | 42.28 | 18% | 17% | 37% | 31% | 58% | 59% | range 29% |
| NEAR | 12-25 00:00 | 2.2598 | 12% | 13% | 31% | 30% | 40% | 44% | range 54% |
| SOL | 12-25 00:00 | 61.47 | 45% | 3% | 22% | 20% | 22% | 35% | range 38% |
| SUI | 12-25 00:00 | 0.5837 | 15% | 14% | 45% | 38% | 38% | 39% | range 36% |
| TON | 12-25 00:00 | 0.734 | 5% | 11% | 37% | 38% | 56% | 59% | range 49% |
| XRP | 12-25 00:00 | 0.8105 | 19% | 7% | 6% | 5% | 22% | 18% | trend down 50% |
| ZEC | 12-25 00:00 | 818.67 | 52% | 0% | 10% | 9% | 27% | 34% | range 72% |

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
