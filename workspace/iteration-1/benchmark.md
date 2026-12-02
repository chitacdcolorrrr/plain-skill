# Skill Benchmark: plain-translator

**Model**: Kimi K3（executor / analyzer 同模型；当时未写入元数据，2026-08-23 由用户补记）
**Date**: 2026-08-20T21:31:53Z
**Evals**: 0, 1, 2 ×（with_skill / without_skill），**每个配置各运行 1 次**（n=1）

> 读表注意：表中 ± 是**三个不同 eval 之间**的标准差，不是同一配置重复运行的稳定性指标——每个配置只跑了一次。Pass Rate 的 eval 间差异主要反映用例难度不同（契约类断言裸跑天然过不了），不构成置信区间。方向性结论可参考，统计强度有限。

## Summary

| Metric | With Skill | Without Skill | Delta |
|--------|------------|---------------|-------|
| Pass Rate | 100%（17/17 断言） | 31%（6/17 断言） | +0.69 |
| Time | 136.4s ± 60.0s | 70.0s ± 6.9s | +66.5s |
| Tokens | 未测量 | 未测量 | — |

## Per-eval 断言通过明细

| Eval | 用例 | With Skill | Without Skill |
|------|------|------------|---------------|
| 0 | gate-wait（闸口停等） | 3/3 | 0/3 |
| 1 | child-translate（12 岁孩子画像） | 8/8 | 2/8 |
| 2 | auto-pipeline（自动模式契约） | 6/6 | 4/6 |
