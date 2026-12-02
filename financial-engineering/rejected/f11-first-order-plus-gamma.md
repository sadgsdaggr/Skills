# 淘汰: 一阶敏感度 + 二层修正

```yaml
id: f11-first-order-plus-gamma
merged_from: [f11]
type: framework
rejected_at: 阶段 1.5
verdict: V3 不过
```

## 原因

是 Delta-Gamma 近似的数学细节，不是可迁移的决策结构。且 cx50 明确指出含期权组合时 Delta 正态近似过度简化、Delta-Gamma 计算量爆炸。

## 后续处置

降级为 S08 与 S12 的技术注释。

---

> 保留此文件以维持审计轨迹。若日后判断有变，可从此处捞回。
