# 拡大

```xml
<ScaliingValues>
    <Type>1<Type>
    <!-- Fixed等 -->
</ScalingValues>
```

## ScalingValues

位置プロパティのルート要素

- **省略条件**: 子要素が全て省略

## Type

拡大制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 拡大率 | [./scaling_values/fixed.md](./scaling_values/fixed.md) |
| 1 | 拡大率・加速・加速度 | [./scaling_values/pva.md](./scaling_values/pva.md) |
| 2 | イージング | [./scaling_values/easing.md](./scaling_values/easing.md) |
| 3 | 単一 拡大率・加速・加速度 | [./scaling_values/single_pva.md](./scaling_values/single_pva.md) |
| 4 | 単一 イージング | [./scaling_values/single_easing.md](./scaling_values/single_easing.md) |
| 5 | 拡大率(Fカーブ) | [./scaling_values/f_curve.md](./scaling_values/f_curve.md) |

- **省略条件**: 0
