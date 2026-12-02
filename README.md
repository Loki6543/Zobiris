# Zobiris live prediction panel

Updated 2026-12-02 13:49 UTC. Current model `panel-logit-v3`, refit every run on each coin's own Kraken history. Research only: no trading authority.

2205 predictions logged; 4260 windows scored.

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
| panel-logit-v3 | 1d | 1d | closes higher | 570 | 0.252 | 0.247 | -0.018 |
| panel-logit-v3 | 1d | 1d | beats BTC | 570 | 0.251 | 0.251 | -0.001 |
| panel-logit-v3 | 1d | 1d | new 7-day high | 570 | 0.029 | 0.050 | +0.415 |
| panel-logit-v3 | 1d | 1d | new 7-day low | 570 | 0.167 | 0.226 | +0.263 |
| panel-logit-v3 | 1d | 1d | range widens | 570 | 0.207 | 0.250 | +0.171 |
| panel-logit-v3 | 1d | 1d | shape | 570 | 0.725 | 0.734 | +0.011 |
| panel-logit-v3 | 1d | 1d | volume rises | 570 | 0.204 | 0.251 | +0.186 |
| panel-logit-v3 | 1d | 7d | closes higher | 480 | 0.246 | 0.206 | -0.191 |
| panel-logit-v3 | 1d | 7d | beats BTC | 480 | 0.237 | 0.253 | +0.065 |
| panel-logit-v3 | 1d | 7d | new 7-day high | 480 | 0.123 | 0.181 | +0.319 |
| panel-logit-v3 | 1d | 7d | new 7-day low | 480 | 0.165 | 0.256 | +0.353 |
| panel-logit-v3 | 1d | 7d | range widens | 480 | 0.234 | 0.251 | +0.070 |
| panel-logit-v3 | 1d | 7d | shape | 480 | 0.784 | 0.795 | +0.014 |
| panel-logit-v3 | 1d | 7d | volume rises | 480 | 0.218 | 0.243 | +0.105 |
| panel-logit-v3 | 4h | 24h | closes higher | 1575 | 0.276 | 0.248 | -0.110 |
| panel-logit-v3 | 4h | 24h | beats BTC | 1575 | 0.271 | 0.248 | -0.092 |
| panel-logit-v3 | 4h | 24h | new 7-day high | 1575 | 0.031 | 0.051 | +0.395 |
| panel-logit-v3 | 4h | 24h | new 7-day low | 1575 | 0.184 | 0.225 | +0.182 |
| panel-logit-v3 | 4h | 24h | range widens | 1575 | 0.234 | 0.252 | +0.072 |
| panel-logit-v3 | 4h | 24h | shape | 1575 | 0.728 | 0.737 | +0.012 |
| panel-logit-v3 | 4h | 24h | volume rises | 1575 | 0.231 | 0.251 | +0.079 |
| panel-logit-v3 | 4h | 4h | closes higher | 1575 | 0.259 | 0.250 | -0.036 |
| panel-logit-v3 | 4h | 4h | beats BTC | 1575 | 0.257 | 0.250 | -0.029 |
| panel-logit-v3 | 4h | 4h | new 7-day high | 1575 | 0.010 | 0.013 | +0.260 |
| panel-logit-v3 | 4h | 4h | new 7-day low | 1575 | 0.082 | 0.107 | +0.233 |
| panel-logit-v3 | 4h | 4h | range widens | 1575 | 0.230 | 0.252 | +0.087 |
| panel-logit-v3 | 4h | 4h | shape | 1575 | 0.657 | 0.682 | +0.037 |
| panel-logit-v3 | 4h | 4h | volume rises | 1575 | 0.231 | 0.252 | +0.081 |

## Latest 4h chart, 24h ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-02 08:00 | 0.148795 | 8% | 14% | 68% | 59% | 44% | 54% | trend down 34% |
| AVAX | 12-02 08:00 | 6.506 | 4% | 11% | 60% | 52% | 37% | 37% | range 45% |
| COMP | 12-02 08:00 | 18.13 | 19% | 13% | 60% | 57% | 47% | 61% | range 34% |
| DOGE | 12-02 08:00 | 0.0591526 | 6% | 8% | 60% | 53% | 34% | 39% | trend down 42% |
| DOT | 12-02 08:00 | 0.6656 | 4% | 9% | 58% | 46% | 36% | 32% | trend down 42% |
| ETH | 12-02 08:00 | 1679.72 | 4% | 12% | 51% | 46% | 43% | 49% | range 38% |
| HBAR | 12-02 08:00 | 0.05102 | 4% | 24% | 57% | 49% | 32% | 34% | range 35% |
| LINK | 12-02 08:00 | 8.97121 | 6% | 17% | 64% | 55% | 50% | 56% | range 42% |
| LTC | 12-02 08:00 | 42.42 | 8% | 19% | 57% | 61% | 37% | 40% | range 40% |
| NEAR | 12-02 08:00 | 3.1248 | 10% | 11% | 51% | 46% | 39% | 42% | range 33% |
| SOL | 12-02 08:00 | 72.49 | 17% | 9% | 67% | 71% | 47% | 63% | trend down 32% |
| SUI | 12-02 08:00 | 0.673 | 4% | 6% | 67% | 48% | 42% | 44% | trend down 40% |
| TON | 12-02 08:00 | 1.001 | 18% | 2% | 44% | 66% | 26% | 27% | trend down 60% |
| XRP | 12-02 08:00 | 0.94147 | 5% | 19% | 62% | 66% | 40% | 51% | trend down 32% |
| ZEC | 12-02 08:00 | 807.29 | 10% | 9% | 48% | 33% | 48% | 54% | range 39% |

## Latest 1d chart, 7d ahead

| Coin | Candle (UTC) | Close | New high | New low | Range widens | Volume rises | Up* | Beats BTC* | Likeliest shape* |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| ADA | 12-01 00:00 | 0.148199 | 59% | 46% | 65% | 64% | 44% | 47% | breakdown 27% |
| AVAX | 12-01 00:00 | 6.499 | 30% | 62% | 66% | 53% | 41% | 43% | breakdown 26% |
| COMP | 12-01 00:00 | 18.29 | 68% | 31% | 63% | 60% | 42% | 35% | failed breakout 23% |
| DOGE | 12-01 00:00 | 0.0586851 | 32% | 43% | 44% | 40% | 34% | 27% | range 32% |
| DOT | 12-01 00:00 | 0.6673 | 39% | 42% | 52% | 51% | 39% | 36% | breakdown 24% |
| ETH | 12-01 00:00 | 1661.51 | 41% | 54% | 57% | 55% | 43% | 50% | range 27% |
| HBAR | 12-01 00:00 | 0.05112 | 31% | 60% | 41% | 42% | 41% | 42% | breakdown 35% |
| LINK | 12-01 00:00 | 8.90455 | 44% | 55% | 50% | 38% | 52% | 56% | range 26% |
| LTC | 12-01 00:00 | 42.81 | 36% | 43% | 46% | 39% | 37% | 46% | range 39% |
| NEAR | 12-01 00:00 | 3.1468 | 54% | 33% | 49% | 43% | 48% | 52% | range 26% |
| SOL | 12-01 00:00 | 72.4 | 59% | 39% | 57% | 61% | 46% | 53% | range 31% |
| SUI | 12-01 00:00 | 0.6674 | 45% | 38% | 52% | 54% | 48% | 43% | range 41% |
| TON | 12-01 00:00 | 0.971 | 35% | 66% | 61% | 44% | 33% | 38% | breakdown 24% |
| XRP | 12-01 00:00 | 0.94641 | 45% | 43% | 55% | 59% | 42% | 50% | range 32% |
| ZEC | 12-01 00:00 | 825.98 | 57% | 25% | 50% | 39% | 53% | 56% | range 29% |

\* No proven skill yet: logged so the scorecard can test it, not to act on.

Earlier study: up/down and beat-BTC did not beat the base rate; new highs and lows did (docs/research/MULTI_TARGET_PANEL_2026-10-24.md). This page checks that out of sample, live.
