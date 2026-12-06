# Zobiris live prediction panel

Updated 2026-12-06 13:18 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2370 predictions logged; 4560 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 630 | 0.248 | 0.246 | -0.009 |
| panel-logit-v3 | 1d | 1d | beats BTC | 630 | 0.252 | 0.252 | -0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 630 | 0.033 | 0.053 | +0.382 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 630 | 0.177 | 0.242 | +0.267 |
| panel-logit-v3 | 1d | 1d | range widens | 630 | 0.214 | 0.250 | +0.145 |
| panel-logit-v3 | 1d | 1d | shape | 630 | 0.737 | 0.742 | +0.007 |
| panel-logit-v3 | 1d | 1d | volume rises | 630 | 0.215 | 0.251 | +0.144 |
| panel-logit-v3 | 1d | 7d | closes higher | 540 | 0.240 | 0.205 | -0.171 |
| panel-logit-v3 | 1d | 7d | beats BTC | 540 | 0.246 | 0.264 | +0.066 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 540 | 0.132 | 0.183 | +0.280 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 540 | 0.173 | 0.254 | +0.317 |
| panel-logit-v3 | 1d | 7d | range widens | 540 | 0.235 | 0.252 | +0.068 |
| panel-logit-v3 | 1d | 7d | shape | 540 | 0.780 | 0.792 | +0.015 |
| panel-logit-v3 | 1d | 7d | volume rises | 540 | 0.221 | 0.245 | +0.099 |
| panel-logit-v3 | 4h | 24h | closes higher | 1650 | 0.276 | 0.248 | -0.114 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1650 | 0.271 | 0.249 | -0.088 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1650 | 0.032 | 0.053 | +0.394 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1650 | 0.190 | 0.234 | +0.186 |
| panel-logit-v3 | 4h | 24h | range widens | 1650 | 0.238 | 0.251 | +0.055 |
| panel-logit-v3 | 4h | 24h | shape | 1650 | 0.743 | 0.745 | +0.002 |
| panel-logit-v3 | 4h | 24h | volume rises | 1650 | 0.239 | 0.251 | +0.048 |
| panel-logit-v3 | 4h | 4h | closes higher | 1680 | 0.259 | 0.250 | -0.035 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1680 | 0.257 | 0.250 | -0.028 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1680 | 0.010 | 0.015 | +0.331 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1680 | 0.088 | 0.110 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1680 | 0.231 | 0.252 | +0.083 |
| panel-logit-v3 | 4h | 4h | shape | 1680 | 0.665 | 0.686 | +0.031 |
| panel-logit-v3 | 4h | 4h | volume rises | 1680 | 0.230 | 0.252 | +0.087 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-06 08:00 | 0.124164 | 1% | 3% | 23% | 46% | 50% | 74% | range 84% |
| AVAX | 12-06 08:00 | 5.511 | 3% | 8% | 42% | 23% | 46% | 65% | range 80% |
| COMP | 12-06 08:00 | 11.39 | 1% | 8% | 7% | 35% | 54% | 30% | range 74% |
| DOGE | 12-06 08:00 | 0.046815 | 3% | 5% | 19% | 20% | 41% | 70% | range 89% |
| DOT | 12-06 08:00 | 0.5189 | 6% | 19% | 36% | 54% | 39% | 50% | range 65% |
| ETH | 12-06 08:00 | 1403.91 | 2% | 22% | 46% | 34% | 41% | 61% | range 61% |
| HBAR | 12-06 08:00 | 0.04938 | 36% | 1% | 31% | 30% | 24% | 49% | trend down 67% |
| LINK | 12-06 08:00 | 7.40552 | 8% | 26% | 22% | 37% | 47% | 72% | range 72% |
| LTC | 12-06 08:00 | 32.97 | 5% | 15% | 36% | 42% | 32% | 45% | range 53% |
| NEAR | 12-06 08:00 | 2.9118 | 12% | 21% | 52% | 49% | 41% | 55% | range 65% |
| SOL | 12-06 08:00 | 59.94 | 10% | 7% | 25% | 35% | 29% | 39% | range 54% |
| SUI | 12-06 08:00 | 0.5788 | 6% | 5% | 37% | 37% | 42% | 73% | range 72% |
| TON | 12-06 08:00 | 0.79 | 4% | 3% | 27% | 22% | 24% | 48% | range 55% |
| XRP | 12-06 08:00 | 0.74655 | 4% | 8% | 47% | 51% | 52% | 71% | range 76% |
| ZEC | 12-06 08:00 | 812.58 | 15% | 2% | 38% | 19% | 37% | 30% | range 72% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-05 00:00 | 0.122015 | 2% | 70% | 10% | 43% | 32% | 64% | trend down 40% |
| AVAX | 12-05 00:00 | 5.351 | 3% | 83% | 23% | 14% | 36% | 48% | failed breakout 29% |
| COMP | 12-05 00:00 | 11.14 | 0% | 54% | 6% | 19% | 74% | 77% | trend up 68% |
| DOGE | 12-05 00:00 | 0.0445131 | 0% | 86% | 12% | 11% | 44% | 53% | range 42% |
| DOT | 12-05 00:00 | 0.5089 | 0% | 81% | 14% | 4% | 19% | 15% | range 45% |
| ETH | 12-05 00:00 | 1328.03 | 0% | 89% | 13% | 14% | 24% | 48% | trend down 49% |
| HBAR | 12-05 00:00 | 0.05326 | 11% | 44% | 12% | 4% | 9% | 32% | trend down 36% |
| LINK | 12-05 00:00 | 7.2726 | 2% | 84% | 13% | 30% | 40% | 82% | trend down 33% |
| LTC | 12-05 00:00 | 32.24 | 0% | 91% | 24% | 17% | 36% | 42% | breakdown 26% |
| NEAR | 12-05 00:00 | 2.8178 | 1% | 78% | 20% | 12% | 13% | 17% | range 43% |
| SOL | 12-05 00:00 | 56.56 | 1% | 84% | 11% | 23% | 22% | 31% | range 42% |
| SUI | 12-05 00:00 | 0.561 | 0% | 78% | 18% | 3% | 17% | 12% | trend down 47% |
| TON | 12-05 00:00 | 0.773 | 7% | 81% | 28% | 44% | 46% | 60% | range 41% |
| XRP | 12-05 00:00 | 0.73715 | 5% | 84% | 23% | 51% | 52% | 73% | failed breakout 38% |
| ZEC | 12-05 00:00 | 826.65 | 20% | 33% | 23% | 38% | 38% | 51% | failed breakout 43% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
