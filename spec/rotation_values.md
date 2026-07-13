# 回転

```xml
<RotationValues>
    <Type>1<Type>
    <!-- Fixed等 -->
</RotationValues>
```

## RotationValues

回転プロパティのルート要素  
**角度**タイプかつ全ての値が0の場合省略される

### Type

回転制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 角度 | [./rotation_values/fixed.md](./rotation_values/fixed.md) |
| 1 | 角度・加速・加速度 | [./rotation_values/pva.md](./rotation_values/pva.md) |
| 2 | イージング | [./rotation_values/easing.md](./rotation_values/easing.md) |
| 3 | 任意軸 角度・加速・加速度 | [./rotation_values/axis_pva.md](./rotation_values/axis_pva.md) |
| 4 | 任意軸 イージング | [./rotation_values/axis_easing.md](./rotation_values/axis_easing.md) |
| 5 | 角度(Fカーブ) | [./rotation_values/f_curve.md](./rotation_values/f_curve.md) |

0の場合省略される
