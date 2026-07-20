# 位置

```xml
<LocationValues>
    <Type>1<Type>
    <!-- Fixed等 -->
</LocationValues>
```

## LocationValues

位置プロパティのルート要素

- **省略条件**: 子要素が全て省略

## Type

位置制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 位置 | [./location_values/fixed.md](./location_values/fixed.md) |
| 1 | 位置・加速・加速度 | [./location_values/pva.md](./location_values/pva.md) |
| 2 | イージング | [./location_values/easing.md](./location_values/easing.md) |
| 3 | 位置(Fカーブ) | [./location_values/f_curve.md](./location_values/f_curve.md) |

- **省略条件**: 0
