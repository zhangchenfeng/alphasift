# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-30T18:08:19+00:00 · 804 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 21 | 105 | +2.24% | 59% | 35 | +4.52% | 80% |
| cn | 均衡多因子 | 35 | 150 | +1.62% | 57% | 80 | +1.83% | 61% |
| cn | 蓝筹收益质量 [AI] | 22 | 105 | +0.06% | 53% | 35 | +3.25% | 77% |
| cn | 蓝筹收益质量 | 35 | 150 | +0.28% | 57% | 80 | +1.17% | 56% |
| cn | 资金热度 [AI] | 22 | 110 | +0.76% | 52% | 40 | -1.92% | 38% |
| cn | 资金热度 | 35 | 150 | -0.88% | 47% | 80 | +1.51% | 52% |
| cn | 双低选股 [AI] | 22 | 105 | +1.99% | 73% | 35 | +9.37% | 86% |
| cn | 双低选股 | 35 | 150 | +1.54% | 68% | 80 | +5.57% | 78% |
| cn | 低波质量 [AI] | 22 | 110 | +0.98% | 64% | 40 | +5.17% | 78% |
| cn | 低波质量 | 35 | 150 | +1.12% | 64% | 80 | +1.40% | 54% |
| cn | 趋势质量 [AI] | 23 | 110 | +0.33% | 47% | 40 | +0.88% | 48% |
| cn | 趋势质量 | 35 | 150 | +0.43% | 53% | 80 | +1.28% | 49% |
| cn | 超跌反转 [AI] | 22 | 105 | +1.80% | 61% | 35 | +9.63% | 80% |
| cn | 超跌反转 | 35 | 150 | -0.01% | 49% | 80 | +4.10% | 64% |
| cn | 稳健价值 [AI] | 23 | 110 | +1.58% | 62% | 40 | +7.67% | 88% |
| cn | 稳健价值 | 35 | 150 | +1.68% | 63% | 80 | +3.33% | 65% |
| cn | 缩量回踩 [AI] | 23 | 105 | +0.50% | 60% | 35 | +2.24% | 66% |
| cn | 缩量回踩 | 35 | 149 | +0.24% | 56% | 79 | +0.58% | 56% |
| cn | 放量突破 [AI] | 18 | 56 | +0.50% | 45% | 6 | -3.80% | 67% |
| cn | 放量突破 | 35 | 82 | -0.93% | 41% | 32 | +1.06% | 50% |
| hk | 全球低估值 | 34 | 145 | +0.94% | 62% | 70 | +2.45% | 66% |
| in | 全球低估值 | 34 | 145 | -0.52% | 41% | 70 | -2.34% | 24% |
| jp | 全球低估值 | 34 | 145 | +0.44% | 52% | 70 | -0.02% | 47% |
| kr | 全球低估值 | 34 | 145 | +1.41% | 60% | 70 | +6.42% | 71% |
| tw | 全球低估值 | 34 | 145 | +0.90% | 57% | 70 | +2.19% | 64% |
| us | 全球低估值 | 33 | 135 | +0.32% | 49% | 60 | -0.33% | 48% |
| us | US Momentum Quality | 33 | 135 | -0.33% | 50% | 60 | -0.73% | 42% |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 3 / 7 | +3.11% | +4.43% | +2.06% | – | – |
| blue_chip_income | 1 / 8 | +3.81% | +3.81% | +3.81% | – | – |
| capital_heat | 3 / 7 | -3.46% | -3.86% | -1.53% | – | – |
| dual_low | 2 / 8 | +1.20% | +1.20% | +1.22% | – | – |
| low_volatility_quality | 4 / 7 | +0.60% | +0.67% | +1.35% | – | – |
| momentum_quality | 5 / 8 | +0.12% | -0.69% | -0.25% | – | – |
| oversold_reversal | 5 / 8 | +0.02% | +0.02% | -0.30% | – | – |
| quality_value | 1 / 8 | +0.37% | +0.37% | -1.15% | – | – |
| shrink_pullback | 2 / 9 | -1.63% | -1.63% | -2.64% | – | – |
| volume_breakout | 5 / 10 | +0.96% | +1.26% | +0.15% | – | – |

## Latest session

- **asia** finished 2026-12-30T18:06:45+00:00: 15/15 strategies ok
- **us** finished 2026-12-30T02:57:32+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
