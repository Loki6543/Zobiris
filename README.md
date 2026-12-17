# Zobiris live prediction panel

Updated 2026-12-17 15:01 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2820 predictions logged; 5460 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 795 | 0.253 | 0.247 | -0.022 |
| panel-logit-v3 | 1d | 1d | beats BTC | 795 | 0.255 | 0.251 | -0.015 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 795 | 0.033 | 0.054 | +0.389 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 795 | 0.171 | 0.228 | +0.252 |
| panel-logit-v3 | 1d | 1d | range widens | 795 | 0.211 | 0.250 | +0.154 |
| panel-logit-v3 | 1d | 1d | shape | 795 | 0.720 | 0.731 | +0.015 |
| panel-logit-v3 | 1d | 1d | volume rises | 795 | 0.208 | 0.251 | +0.169 |
| panel-logit-v3 | 1d | 7d | closes higher | 705 | 0.238 | 0.206 | -0.155 |
| panel-logit-v3 | 1d | 7d | beats BTC | 705 | 0.255 | 0.267 | +0.046 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 705 | 0.124 | 0.180 | +0.311 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 705 | 0.190 | 0.254 | +0.250 |
| panel-logit-v3 | 1d | 7d | range widens | 705 | 0.214 | 0.251 | +0.149 |
| panel-logit-v3 | 1d | 7d | shape | 705 | 0.792 | 0.799 | +0.009 |
| panel-logit-v3 | 1d | 7d | volume rises | 705 | 0.212 | 0.247 | +0.143 |
| panel-logit-v3 | 4h | 24h | closes higher | 1935 | 0.275 | 0.249 | -0.102 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1935 | 0.272 | 0.249 | -0.088 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1935 | 0.031 | 0.052 | +0.395 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1935 | 0.183 | 0.222 | +0.172 |
| panel-logit-v3 | 4h | 24h | range widens | 1935 | 0.236 | 0.252 | +0.063 |
| panel-logit-v3 | 4h | 24h | shape | 1935 | 0.735 | 0.739 | +0.006 |
| panel-logit-v3 | 4h | 24h | volume rises | 1935 | 0.236 | 0.251 | +0.060 |
| panel-logit-v3 | 4h | 4h | closes higher | 1965 | 0.259 | 0.250 | -0.037 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1965 | 0.256 | 0.250 | -0.022 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1965 | 0.010 | 0.015 | +0.321 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1965 | 0.083 | 0.104 | +0.197 |
| panel-logit-v3 | 4h | 4h | range widens | 1965 | 0.231 | 0.251 | +0.080 |
| panel-logit-v3 | 4h | 4h | shape | 1965 | 0.660 | 0.681 | +0.031 |
| panel-logit-v3 | 4h | 4h | volume rises | 1965 | 0.228 | 0.251 | +0.090 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-17 08:00 | 0.128696 | 29% | 7% | 46% | 32% | 21% | 38% | trend down 44% |
| AVAX | 12-17 08:00 | 5.953 | 22% | 3% | 65% | 57% | 35% | 54% | trend down 53% |
| COMP | 12-17 08:00 | 10.71 | 11% | 18% | 45% | 57% | 25% | 49% | range 37% |
| DOGE | 12-17 08:00 | 0.0460138 | 12% | 10% | 58% | 53% | 30% | 42% | range 43% |
| DOT | 12-17 08:00 | 0.5665 | 42% | 3% | 48% | 50% | 41% | 50% | range 39% |
| ETH | 12-17 08:00 | 1432.56 | 13% | 4% | 29% | 34% | 32% | 34% | range 55% |
| HBAR | 12-17 08:00 | 0.04633 | 17% | 12% | 56% | 52% | 32% | 50% | trend down 34% |
| LINK | 12-17 08:00 | 7.4404 | 44% | 3% | 29% | 34% | 30% | 47% | trend down 45% |
| LTC | 12-17 08:00 | 40.94 | 71% | 1% | 57% | 69% | 42% | 64% | range 34% |
| NEAR | 12-17 08:00 | 2.3366 | 6% | 22% | 47% | 42% | 39% | 45% | range 62% |
| SOL | 12-17 08:00 | 56.99 | 14% | 12% | 55% | 53% | 27% | 38% | range 37% |
| SUI | 12-17 08:00 | 0.5642 | 14% | 8% | 50% | 48% | 30% | 36% | range 42% |
| TON | 12-17 08:00 | 0.766 | 28% | 4% | 50% | 63% | 36% | 44% | trend down 37% |
| XRP | 12-17 08:00 | 0.76704 | 9% | 9% | 38% | 37% | 26% | 35% | range 46% |
| ZEC | 12-17 08:00 | 664.38 | 12% | 17% | 36% | 39% | 25% | 41% | range 48% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-16 00:00 | 0.120475 | 25% | 50% | 41% | 55% | 43% | 52% | range 42% |
| AVAX | 12-16 00:00 | 5.675 | 37% | 45% | 46% | 40% | 40% | 50% | range 35% |
| COMP | 12-16 00:00 | 10.5 | 22% | 61% | 45% | 27% | 42% | 57% | range 38% |
| DOGE | 12-16 00:00 | 0.0440169 | 11% | 60% | 39% | 37% | 42% | 39% | range 50% |
| DOT | 12-16 00:00 | 0.5335 | 11% | 57% | 37% | 27% | 43% | 48% | range 36% |
| ETH | 12-16 00:00 | 1358.81 | 14% | 61% | 36% | 37% | 40% | 60% | range 43% |
| HBAR | 12-16 00:00 | 0.04438 | 12% | 71% | 25% | 28% | 47% | 46% | range 39% |
| LINK | 12-16 00:00 | 6.95436 | 26% | 63% | 44% | 36% | 43% | 70% | range 30% |
| LTC | 12-16 00:00 | 40.26 | 44% | 17% | 21% | 45% | 43% | 55% | range 35% |
| NEAR | 12-16 00:00 | 2.257 | 10% | 71% | 40% | 25% | 49% | 49% | range 39% |
| SOL | 12-16 00:00 | 54.15 | 6% | 75% | 38% | 24% | 29% | 28% | range 55% |
| SUI | 12-16 00:00 | 0.5267 | 10% | 65% | 45% | 33% | 42% | 40% | range 46% |
| TON | 12-16 00:00 | 0.732 | 31% | 44% | 37% | 51% | 44% | 48% | range 49% |
| XRP | 12-16 00:00 | 0.73266 | 18% | 69% | 36% | 41% | 49% | 46% | range 41% |
| ZEC | 12-16 00:00 | 650.94 | 20% | 57% | 38% | 19% | 35% | 35% | range 25% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
