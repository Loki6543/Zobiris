# Zobiris live prediction panel

Updated 2026-12-16 15:18 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2760 predictions logged; 5355 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 780 | 0.253 | 0.247 | -0.022 |
| panel-logit-v3 | 1d | 1d | beats BTC | 780 | 0.255 | 0.251 | -0.016 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 780 | 0.033 | 0.053 | +0.382 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 780 | 0.170 | 0.223 | +0.239 |
| panel-logit-v3 | 1d | 1d | range widens | 780 | 0.210 | 0.250 | +0.158 |
| panel-logit-v3 | 1d | 1d | shape | 780 | 0.721 | 0.730 | +0.012 |
| panel-logit-v3 | 1d | 1d | volume rises | 780 | 0.207 | 0.251 | +0.174 |
| panel-logit-v3 | 1d | 7d | closes higher | 690 | 0.237 | 0.206 | -0.149 |
| panel-logit-v3 | 1d | 7d | beats BTC | 690 | 0.255 | 0.265 | +0.039 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 690 | 0.124 | 0.181 | +0.313 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 690 | 0.190 | 0.253 | +0.248 |
| panel-logit-v3 | 1d | 7d | range widens | 690 | 0.217 | 0.252 | +0.138 |
| panel-logit-v3 | 1d | 7d | shape | 690 | 0.788 | 0.799 | +0.013 |
| panel-logit-v3 | 1d | 7d | volume rises | 690 | 0.215 | 0.248 | +0.132 |
| panel-logit-v3 | 4h | 24h | closes higher | 1905 | 0.274 | 0.249 | -0.102 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1905 | 0.272 | 0.249 | -0.091 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1905 | 0.032 | 0.052 | +0.393 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1905 | 0.183 | 0.218 | +0.161 |
| panel-logit-v3 | 4h | 24h | range widens | 1905 | 0.236 | 0.252 | +0.062 |
| panel-logit-v3 | 4h | 24h | shape | 1905 | 0.732 | 0.737 | +0.006 |
| panel-logit-v3 | 4h | 24h | volume rises | 1905 | 0.235 | 0.252 | +0.063 |
| panel-logit-v3 | 4h | 4h | closes higher | 1920 | 0.258 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1920 | 0.255 | 0.250 | -0.021 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1920 | 0.010 | 0.015 | +0.323 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1920 | 0.082 | 0.102 | +0.197 |
| panel-logit-v3 | 4h | 4h | range widens | 1920 | 0.232 | 0.252 | +0.078 |
| panel-logit-v3 | 4h | 4h | shape | 1920 | 0.656 | 0.678 | +0.032 |
| panel-logit-v3 | 4h | 4h | volume rises | 1920 | 0.229 | 0.251 | +0.086 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-16 08:00 | 0.119678 | 3% | 37% | 71% | 66% | 41% | 61% | trend down 31% |
| AVAX | 12-16 08:00 | 5.596 | 4% | 22% | 57% | 55% | 29% | 52% | trend down 39% |
| COMP | 12-16 08:00 | 10.59 | 3% | 49% | 58% | 54% | 25% | 51% | range 30% |
| DOGE | 12-16 08:00 | 0.0435521 | 1% | 61% | 55% | 55% | 51% | 58% | trend up 28% |
| DOT | 12-16 08:00 | 0.5384 | 5% | 24% | 55% | 57% | 34% | 49% | trend down 39% |
| ETH | 12-16 08:00 | 1374.1 | 2% | 37% | 43% | 50% | 43% | 56% | range 34% |
| HBAR | 12-16 08:00 | 0.04496 | 6% | 56% | 52% | 63% | 34% | 54% | trend down 30% |
| LINK | 12-16 08:00 | 6.94445 | 2% | 34% | 52% | 55% | 32% | 56% | trend down 36% |
| LTC | 12-16 08:00 | 41.07 | 64% | 2% | 59% | 60% | 54% | 73% | trend down 26% |
| NEAR | 12-16 08:00 | 2.2179 | 3% | 68% | 51% | 52% | 55% | 61% | range 31% |
| SOL | 12-16 08:00 | 55.27 | 1% | 42% | 52% | 50% | 41% | 57% | trend down 32% |
| SUI | 12-16 08:00 | 0.5226 | 1% | 61% | 63% | 58% | 48% | 61% | range 29% |
| TON | 12-16 08:00 | 0.703 | 1% | 52% | 48% | 46% | 42% | 51% | trend up 28% |
| XRP | 12-16 08:00 | 0.7359 | 1% | 41% | 58% | 64% | 41% | 47% | range 31% |
| ZEC | 12-16 08:00 | 615.84 | 9% | 38% | 57% | 54% | 43% | 50% | range 32% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-15 00:00 | 0.119556 | 28% | 62% | 52% | 58% | 53% | 51% | range 39% |
| AVAX | 12-15 00:00 | 5.495 | 14% | 71% | 55% | 36% | 42% | 50% | range 32% |
| COMP | 12-15 00:00 | 10.55 | 17% | 64% | 41% | 30% | 40% | 49% | range 34% |
| DOGE | 12-15 00:00 | 0.0441321 | 11% | 82% | 58% | 37% | 44% | 38% | breakdown 29% |
| DOT | 12-15 00:00 | 0.5336 | 11% | 60% | 38% | 33% | 44% | 45% | range 30% |
| ETH | 12-15 00:00 | 1378.99 | 22% | 70% | 59% | 44% | 41% | 58% | range 34% |
| HBAR | 12-15 00:00 | 0.04492 | 13% | 78% | 33% | 32% | 51% | 41% | range 32% |
| LINK | 12-15 00:00 | 6.92161 | 24% | 73% | 50% | 43% | 35% | 62% | breakdown 34% |
| LTC | 12-15 00:00 | 40.62 | 56% | 14% | 18% | 51% | 32% | 38% | failed breakout 48% |
| NEAR | 12-15 00:00 | 2.3316 | 13% | 75% | 48% | 36% | 47% | 48% | range 37% |
| SOL | 12-15 00:00 | 54.83 | 9% | 79% | 47% | 30% | 32% | 34% | range 56% |
| SUI | 12-15 00:00 | 0.5301 | 10% | 80% | 49% | 35% | 47% | 40% | range 42% |
| TON | 12-15 00:00 | 0.698 | 12% | 77% | 42% | 47% | 51% | 54% | range 38% |
| XRP | 12-15 00:00 | 0.74043 | 17% | 77% | 42% | 43% | 44% | 41% | range 33% |
| ZEC | 12-15 00:00 | 617 | 11% | 66% | 30% | 11% | 41% | 38% | range 31% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
