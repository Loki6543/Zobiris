# Zobiris live prediction panel

Updated 2026-12-15 04:58 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2715 predictions logged; 5280 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 765 | 0.253 | 0.247 | -0.023 |
| panel-logit-v3 | 1d | 1d | beats BTC | 765 | 0.255 | 0.250 | -0.017 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 765 | 0.034 | 0.054 | +0.378 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 765 | 0.168 | 0.218 | +0.229 |
| panel-logit-v3 | 1d | 1d | range widens | 765 | 0.210 | 0.250 | +0.159 |
| panel-logit-v3 | 1d | 1d | shape | 765 | 0.720 | 0.728 | +0.011 |
| panel-logit-v3 | 1d | 1d | volume rises | 765 | 0.206 | 0.251 | +0.178 |
| panel-logit-v3 | 1d | 7d | closes higher | 675 | 0.236 | 0.207 | -0.144 |
| panel-logit-v3 | 1d | 7d | beats BTC | 675 | 0.255 | 0.265 | +0.035 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 675 | 0.126 | 0.181 | +0.305 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 675 | 0.190 | 0.253 | +0.249 |
| panel-logit-v3 | 1d | 7d | range widens | 675 | 0.221 | 0.252 | +0.126 |
| panel-logit-v3 | 1d | 7d | shape | 675 | 0.787 | 0.798 | +0.014 |
| panel-logit-v3 | 1d | 7d | volume rises | 675 | 0.219 | 0.249 | +0.119 |
| panel-logit-v3 | 4h | 24h | closes higher | 1890 | 0.274 | 0.249 | -0.103 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1890 | 0.272 | 0.249 | -0.092 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1890 | 0.032 | 0.052 | +0.393 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1890 | 0.183 | 0.216 | +0.153 |
| panel-logit-v3 | 4h | 24h | range widens | 1890 | 0.235 | 0.252 | +0.065 |
| panel-logit-v3 | 4h | 24h | shape | 1890 | 0.731 | 0.736 | +0.007 |
| panel-logit-v3 | 4h | 24h | volume rises | 1890 | 0.235 | 0.252 | +0.065 |
| panel-logit-v3 | 4h | 4h | closes higher | 1890 | 0.258 | 0.250 | -0.034 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1890 | 0.256 | 0.250 | -0.024 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1890 | 0.010 | 0.015 | +0.323 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1890 | 0.080 | 0.099 | +0.190 |
| panel-logit-v3 | 4h | 4h | range widens | 1890 | 0.232 | 0.252 | +0.076 |
| panel-logit-v3 | 4h | 4h | shape | 1890 | 0.655 | 0.676 | +0.032 |
| panel-logit-v3 | 4h | 4h | volume rises | 1890 | 0.230 | 0.251 | +0.085 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-15 00:00 | 0.11796 | 2% | 44% | 65% | 65% | 58% | 62% | trend up 28% |
| AVAX | 12-15 00:00 | 5.513 | 2% | 39% | 67% | 61% | 48% | 50% | trend up 34% |
| COMP | 12-15 00:00 | 10.75 | 2% | 45% | 60% | 42% | 34% | 45% | range 31% |
| DOGE | 12-15 00:00 | 0.045554 | 1% | 72% | 51% | 42% | 56% | 60% | failed breakout 31% |
| DOT | 12-15 00:00 | 0.5403 | 6% | 26% | 59% | 54% | 38% | 48% | trend down 39% |
| ETH | 12-15 00:00 | 1379.69 | 1% | 55% | 49% | 42% | 56% | 65% | trend up 32% |
| HBAR | 12-15 00:00 | 0.0456 | 5% | 55% | 75% | 78% | 43% | 50% | range 28% |
| LINK | 12-15 00:00 | 6.85854 | 1% | 56% | 61% | 61% | 48% | 57% | range 28% |
| LTC | 12-15 00:00 | 39.51 | 33% | 7% | 61% | 64% | 39% | 46% | trend down 42% |
| NEAR | 12-15 00:00 | 2.2697 | 2% | 63% | 32% | 23% | 70% | 73% | trend up 36% |
| SOL | 12-15 00:00 | 55.22 | 1% | 61% | 52% | 49% | 41% | 49% | trend up 27% |
| SUI | 12-15 00:00 | 0.5418 | 1% | 66% | 50% | 45% | 57% | 70% | trend up 38% |
| TON | 12-15 00:00 | 0.725 | 2% | 69% | 57% | 45% | 50% | 57% | trend up 31% |
| XRP | 12-15 00:00 | 0.74185 | 1% | 77% | 70% | 64% | 42% | 43% | breakdown 27% |
| ZEC | 12-15 00:00 | 629.04 | 4% | 67% | 58% | 50% | 56% | 56% | trend up 25% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-14 00:00 | 0.117623 | 20% | 72% | 46% | 44% | 53% | 46% | range 44% |
| AVAX | 12-14 00:00 | 5.555 | 19% | 68% | 52% | 36% | 43% | 50% | range 29% |
| COMP | 12-14 00:00 | 10.79 | 17% | 52% | 31% | 27% | 47% | 52% | range 34% |
| DOGE | 12-14 00:00 | 0.0457433 | 17% | 72% | 55% | 38% | 43% | 39% | range 30% |
| DOT | 12-14 00:00 | 0.542 | 17% | 40% | 27% | 27% | 43% | 43% | range 38% |
| ETH | 12-14 00:00 | 1383.54 | 20% | 74% | 52% | 43% | 45% | 47% | range 42% |
| HBAR | 12-14 00:00 | 0.04572 | 9% | 77% | 30% | 23% | 36% | 31% | breakdown 35% |
| LINK | 12-14 00:00 | 6.89033 | 22% | 71% | 44% | 33% | 44% | 66% | range 33% |
| LTC | 12-14 00:00 | 39.58 | 50% | 18% | 24% | 40% | 38% | 46% | range 33% |
| NEAR | 12-14 00:00 | 2.296 | 11% | 71% | 35% | 28% | 57% | 53% | range 32% |
| SOL | 12-14 00:00 | 55.85 | 12% | 69% | 38% | 26% | 30% | 35% | range 62% |
| SUI | 12-14 00:00 | 0.5526 | 18% | 75% | 51% | 39% | 46% | 42% | range 40% |
| TON | 12-14 00:00 | 0.74 | 19% | 70% | 41% | 48% | 50% | 53% | range 39% |
| XRP | 12-14 00:00 | 0.74535 | 18% | 74% | 38% | 36% | 46% | 40% | range 35% |
| ZEC | 12-14 00:00 | 633.12 | 9% | 61% | 24% | 8% | 37% | 36% | range 39% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
