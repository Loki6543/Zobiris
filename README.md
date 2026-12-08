# Zobiris live prediction panel

Updated 2026-12-08 23:29 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2475 predictions logged; 4785 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 660 | 0.251 | 0.247 | -0.014 |
| panel-logit-v3 | 1d | 1d | beats BTC | 660 | 0.253 | 0.250 | -0.010 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 660 | 0.032 | 0.053 | +0.387 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 660 | 0.177 | 0.234 | +0.242 |
| panel-logit-v3 | 1d | 1d | range widens | 660 | 0.209 | 0.250 | +0.162 |
| panel-logit-v3 | 1d | 1d | shape | 660 | 0.734 | 0.739 | +0.008 |
| panel-logit-v3 | 1d | 1d | volume rises | 660 | 0.209 | 0.251 | +0.166 |
| panel-logit-v3 | 1d | 7d | closes higher | 570 | 0.235 | 0.203 | -0.157 |
| panel-logit-v3 | 1d | 7d | beats BTC | 570 | 0.251 | 0.269 | +0.067 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 570 | 0.134 | 0.184 | +0.270 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 570 | 0.179 | 0.253 | +0.291 |
| panel-logit-v3 | 1d | 7d | range widens | 570 | 0.234 | 0.253 | +0.075 |
| panel-logit-v3 | 1d | 7d | shape | 570 | 0.783 | 0.795 | +0.015 |
| panel-logit-v3 | 1d | 7d | volume rises | 570 | 0.222 | 0.248 | +0.104 |
| panel-logit-v3 | 4h | 24h | closes higher | 1740 | 0.275 | 0.248 | -0.107 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1740 | 0.272 | 0.249 | -0.094 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1740 | 0.031 | 0.052 | +0.395 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1740 | 0.187 | 0.225 | +0.168 |
| panel-logit-v3 | 4h | 24h | range widens | 1740 | 0.234 | 0.252 | +0.070 |
| panel-logit-v3 | 4h | 24h | shape | 1740 | 0.735 | 0.739 | +0.005 |
| panel-logit-v3 | 4h | 24h | volume rises | 1740 | 0.235 | 0.252 | +0.066 |
| panel-logit-v3 | 4h | 4h | closes higher | 1755 | 0.259 | 0.250 | -0.038 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1755 | 0.256 | 0.250 | -0.025 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1755 | 0.010 | 0.015 | +0.334 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1755 | 0.085 | 0.106 | +0.194 |
| panel-logit-v3 | 4h | 4h | range widens | 1755 | 0.232 | 0.252 | +0.082 |
| panel-logit-v3 | 4h | 4h | shape | 1755 | 0.659 | 0.682 | +0.033 |
| panel-logit-v3 | 4h | 4h | volume rises | 1755 | 0.230 | 0.252 | +0.085 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-08 16:00 | 0.129132 | 4% | 16% | 70% | 72% | 36% | 56% | trend down 34% |
| AVAX | 12-08 16:00 | 5.713 | 3% | 9% | 53% | 43% | 29% | 40% | range 40% |
| COMP | 12-08 16:00 | 11.22 | 3% | 26% | 32% | 45% | 50% | 48% | range 69% |
| DOGE | 12-08 16:00 | 0.0489504 | 4% | 17% | 65% | 55% | 33% | 49% | range 44% |
| DOT | 12-08 16:00 | 0.5313 | 3% | 25% | 65% | 64% | 40% | 42% | range 45% |
| ETH | 12-08 16:00 | 1433.95 | 3% | 16% | 64% | 60% | 41% | 46% | range 41% |
| HBAR | 12-08 16:00 | 0.04851 | 7% | 5% | 54% | 41% | 28% | 32% | range 65% |
| LINK | 12-08 16:00 | 7.3617 | 3% | 40% | 59% | 62% | 37% | 53% | range 49% |
| LTC | 12-08 16:00 | 35.27 | 5% | 15% | 68% | 76% | 50% | 50% | trend up 31% |
| NEAR | 12-08 16:00 | 2.954 | 14% | 14% | 65% | 59% | 45% | 50% | range 36% |
| SOL | 12-08 16:00 | 59.98 | 4% | 24% | 59% | 65% | 37% | 44% | range 29% |
| SUI | 12-08 16:00 | 0.5917 | 2% | 12% | 68% | 52% | 36% | 49% | range 51% |
| TON | 12-08 16:00 | 0.771 | 4% | 35% | 36% | 55% | 47% | 47% | range 36% |
| XRP | 12-08 16:00 | 0.7949 | 6% | 10% | 63% | 66% | 48% | 61% | range 45% |
| ZEC | 12-08 16:00 | 762.58 | 8% | 16% | 59% | 64% | 22% | 23% | range 42% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-07 00:00 | 0.129195 | 19% | 27% | 19% | 21% | 51% | 55% | range 46% |
| AVAX | 12-07 00:00 | 5.569 | 14% | 47% | 25% | 16% | 62% | 52% | range 63% |
| COMP | 12-07 00:00 | 11.58 | 17% | 24% | 24% | 20% | 92% | 95% | trend up 70% |
| DOGE | 12-07 00:00 | 0.0485689 | 10% | 39% | 17% | 10% | 45% | 29% | range 62% |
| DOT | 12-07 00:00 | 0.5274 | 8% | 36% | 16% | 7% | 59% | 54% | range 48% |
| ETH | 12-07 00:00 | 1442.16 | 10% | 42% | 12% | 11% | 32% | 38% | range 63% |
| HBAR | 12-07 00:00 | 0.04901 | 13% | 58% | 10% | 6% | 26% | 32% | breakdown 41% |
| LINK | 12-07 00:00 | 7.41762 | 9% | 39% | 12% | 8% | 56% | 76% | range 64% |
| LTC | 12-07 00:00 | 35.02 | 9% | 23% | 16% | 23% | 58% | 67% | range 51% |
| NEAR | 12-07 00:00 | 2.9294 | 23% | 26% | 34% | 21% | 48% | 53% | range 55% |
| SOL | 12-07 00:00 | 59.09 | 10% | 49% | 10% | 14% | 51% | 61% | range 56% |
| SUI | 12-07 00:00 | 0.5889 | 6% | 35% | 21% | 13% | 39% | 36% | range 62% |
| TON | 12-07 00:00 | 0.792 | 20% | 43% | 29% | 31% | 47% | 59% | range 47% |
| XRP | 12-07 00:00 | 0.78688 | 30% | 20% | 21% | 35% | 58% | 70% | range 44% |
| ZEC | 12-07 00:00 | 740.37 | 11% | 48% | 30% | 8% | 51% | 61% | range 37% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
