# Zobiris live prediction panel

Updated 2026-12-14 06:22 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2685 predictions logged; 5205 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 750 | 0.254 | 0.248 | -0.024 |
| panel-logit-v3 | 1d | 1d | beats BTC | 750 | 0.254 | 0.251 | -0.015 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 750 | 0.033 | 0.053 | +0.378 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 750 | 0.161 | 0.213 | +0.241 |
| panel-logit-v3 | 1d | 1d | range widens | 750 | 0.213 | 0.249 | +0.147 |
| panel-logit-v3 | 1d | 1d | shape | 750 | 0.711 | 0.722 | +0.016 |
| panel-logit-v3 | 1d | 1d | volume rises | 750 | 0.209 | 0.250 | +0.164 |
| panel-logit-v3 | 1d | 7d | closes higher | 660 | 0.236 | 0.207 | -0.140 |
| panel-logit-v3 | 1d | 7d | beats BTC | 660 | 0.254 | 0.266 | +0.044 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 660 | 0.128 | 0.182 | +0.295 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 660 | 0.190 | 0.252 | +0.248 |
| panel-logit-v3 | 1d | 7d | range widens | 660 | 0.225 | 0.253 | +0.113 |
| panel-logit-v3 | 1d | 7d | shape | 660 | 0.789 | 0.799 | +0.013 |
| panel-logit-v3 | 1d | 7d | volume rises | 660 | 0.223 | 0.250 | +0.105 |
| panel-logit-v3 | 4h | 24h | closes higher | 1860 | 0.276 | 0.249 | -0.107 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1860 | 0.272 | 0.249 | -0.093 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1860 | 0.031 | 0.051 | +0.394 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1860 | 0.182 | 0.215 | +0.155 |
| panel-logit-v3 | 4h | 24h | range widens | 1860 | 0.236 | 0.252 | +0.064 |
| panel-logit-v3 | 4h | 24h | shape | 1860 | 0.729 | 0.734 | +0.007 |
| panel-logit-v3 | 4h | 24h | volume rises | 1860 | 0.236 | 0.252 | +0.062 |
| panel-logit-v3 | 4h | 4h | closes higher | 1875 | 0.258 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1875 | 0.256 | 0.250 | -0.024 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1875 | 0.010 | 0.014 | +0.325 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1875 | 0.081 | 0.100 | +0.189 |
| panel-logit-v3 | 4h | 4h | range widens | 1875 | 0.232 | 0.252 | +0.078 |
| panel-logit-v3 | 4h | 4h | shape | 1875 | 0.655 | 0.677 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1875 | 0.230 | 0.251 | +0.085 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-14 00:00 | 0.125105 | 5% | 24% | 82% | 75% | 25% | 38% | trend down 48% |
| AVAX | 12-14 00:00 | 5.728 | 2% | 19% | 69% | 58% | 32% | 34% | range 40% |
| COMP | 12-14 00:00 | 11.28 | 5% | 19% | 63% | 60% | 23% | 39% | range 44% |
| DOGE | 12-14 00:00 | 0.0480908 | 2% | 30% | 77% | 82% | 37% | 33% | trend down 39% |
| DOT | 12-14 00:00 | 0.5683 | 34% | 5% | 63% | 73% | 41% | 40% | trend down 36% |
| ETH | 12-14 00:00 | 1470.75 | 4% | 14% | 70% | 76% | 41% | 52% | range 42% |
| HBAR | 12-14 00:00 | 0.04796 | 9% | 16% | 82% | 85% | 38% | 33% | trend down 38% |
| LINK | 12-14 00:00 | 7.238 | 3% | 17% | 81% | 81% | 33% | 46% | trend down 42% |
| LTC | 12-14 00:00 | 40.02 | 40% | 2% | 57% | 70% | 49% | 51% | range 45% |
| NEAR | 12-14 00:00 | 2.5142 | 6% | 24% | 62% | 69% | 55% | 57% | range 39% |
| SOL | 12-14 00:00 | 57.66 | 3% | 27% | 64% | 71% | 46% | 48% | range 36% |
| SUI | 12-14 00:00 | 0.5769 | 2% | 27% | 73% | 65% | 33% | 43% | trend down 35% |
| TON | 12-14 00:00 | 0.773 | 3% | 20% | 64% | 66% | 30% | 30% | trend down 36% |
| XRP | 12-14 00:00 | 0.78312 | 3% | 17% | 74% | 76% | 39% | 40% | range 36% |
| ZEC | 12-14 00:00 | 710.76 | 3% | 44% | 76% | 78% | 46% | 45% | range 26% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-13 00:00 | 0.123688 | 36% | 52% | 51% | 40% | 66% | 60% | range 38% |
| AVAX | 12-13 00:00 | 5.742 | 33% | 50% | 65% | 51% | 43% | 55% | range 39% |
| COMP | 12-13 00:00 | 11.28 | 38% | 20% | 27% | 24% | 57% | 64% | range 39% |
| DOGE | 12-13 00:00 | 0.0478654 | 38% | 46% | 52% | 36% | 47% | 41% | range 40% |
| DOT | 12-13 00:00 | 0.5568 | 50% | 10% | 18% | 19% | 57% | 52% | range 46% |
| ETH | 12-13 00:00 | 1469.16 | 53% | 36% | 51% | 35% | 48% | 56% | range 50% |
| HBAR | 12-13 00:00 | 0.04723 | 6% | 72% | 29% | 10% | 39% | 26% | range 39% |
| LINK | 12-13 00:00 | 7.20728 | 48% | 31% | 50% | 26% | 64% | 81% | range 45% |
| LTC | 12-13 00:00 | 40.02 | 67% | 15% | 35% | 38% | 32% | 49% | range 45% |
| NEAR | 12-13 00:00 | 2.5078 | 30% | 50% | 44% | 37% | 66% | 67% | range 36% |
| SOL | 12-13 00:00 | 57.43 | 20% | 63% | 46% | 22% | 34% | 48% | range 51% |
| SUI | 12-13 00:00 | 0.5774 | 44% | 48% | 64% | 53% | 61% | 64% | range 50% |
| TON | 12-13 00:00 | 0.779 | 40% | 35% | 36% | 44% | 46% | 50% | range 46% |
| XRP | 12-13 00:00 | 0.78535 | 40% | 46% | 41% | 37% | 48% | 40% | range 37% |
| ZEC | 12-13 00:00 | 721.61 | 22% | 60% | 44% | 18% | 40% | 36% | breakdown 32% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
