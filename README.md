# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2027-01-02T02:52:42+00:00 · 826 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 21 | 105 | +2.24% | 59% | 40 | +3.26% | 70% |
| cn | 均衡多因子 | 36 | 155 | +1.48% | 55% | 85 | +1.24% | 58% |
| cn | 蓝筹收益质量 [AI] | 23 | 110 | +0.08% | 54% | 40 | +3.18% | 78% |
| cn | 蓝筹收益质量 | 36 | 155 | +0.27% | 57% | 85 | +1.32% | 59% |
| cn | 资金热度 [AI] | 23 | 110 | +0.76% | 52% | 45 | -2.04% | 40% |
| cn | 资金热度 | 36 | 155 | -0.97% | 45% | 85 | +1.68% | 54% |
| cn | 双低选股 [AI] | 22 | 105 | +1.99% | 73% | 40 | +9.81% | 88% |
| cn | 双低选股 | 36 | 155 | +1.53% | 68% | 85 | +5.99% | 79% |
| cn | 低波质量 [AI] | 23 | 110 | +0.98% | 64% | 45 | +4.94% | 78% |
| cn | 低波质量 | 36 | 155 | +1.04% | 63% | 85 | +1.56% | 55% |
| cn | 趋势质量 [AI] | 24 | 110 | +0.33% | 47% | 45 | +1.34% | 51% |
| cn | 趋势质量 | 36 | 155 | +0.39% | 52% | 85 | +1.62% | 51% |
| cn | 超跌反转 [AI] | 22 | 105 | +1.80% | 61% | 40 | +10.06% | 82% |
| cn | 超跌反转 | 36 | 155 | -0.21% | 48% | 85 | +4.22% | 66% |
| cn | 稳健价值 [AI] | 23 | 115 | +1.51% | 61% | 45 | +7.33% | 89% |
| cn | 稳健价值 | 36 | 155 | +1.63% | 62% | 85 | +3.54% | 67% |
| cn | 缩量回踩 [AI] | 23 | 105 | +0.50% | 60% | 40 | +2.66% | 68% |
| cn | 缩量回踩 | 36 | 154 | +0.24% | 56% | 84 | +0.53% | 56% |
| cn | 放量突破 [AI] | 18 | 61 | +0.21% | 44% | 6 | -3.80% | 67% |
| cn | 放量突破 | 36 | 87 | -1.05% | 41% | 32 | +1.06% | 50% |
| hk | 全球低估值 | 35 | 150 | +1.07% | 63% | 80 | +2.76% | 69% |
| in | 全球低估值 | 36 | 155 | -0.46% | 42% | 80 | -2.15% | 26% |
| jp | 全球低估值 | 34 | 145 | +0.44% | 52% | 75 | +0.17% | 49% |
| kr | 全球低估值 | 34 | 150 | +1.42% | 60% | 75 | +6.61% | 72% |
| tw | 全球低估值 | 35 | 150 | +0.99% | 58% | 80 | +2.99% | 69% |
| us | 全球低估值 | 35 | 150 | +0.28% | 48% | 75 | -0.26% | 51% |
| us | US Momentum Quality | 35 | 150 | -0.38% | 49% | 75 | +0.17% | 49% |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 3 / 7 | +3.11% | +4.43% | +2.06% | – | – |
| blue_chip_income | 1 / 9 | +3.81% | +3.81% | +3.81% | – | – |
| capital_heat | 3 / 8 | -3.46% | -3.86% | -1.53% | – | – |
| dual_low | 2 / 8 | +1.20% | +1.20% | +1.22% | – | – |
| low_volatility_quality | 4 / 8 | +0.60% | +0.67% | +1.35% | – | – |
| momentum_quality | 5 / 9 | +0.12% | -0.69% | -0.25% | – | – |
| oversold_reversal | 5 / 8 | +0.02% | +0.02% | -0.30% | – | – |
| quality_value | 1 / 8 | +0.37% | +0.37% | -1.15% | – | – |
| shrink_pullback | 2 / 9 | -1.63% | -1.63% | -2.64% | – | – |
| volume_breakout | 5 / 10 | +0.96% | +1.26% | +0.15% | – | – |

## Latest session

- **asia** finished 2027-01-01T18:28:52+00:00: 1/1 strategies ok (14 skipped)
- **us** finished 2027-01-02T02:52:37+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
