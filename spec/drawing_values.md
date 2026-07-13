# 描画

```xml
<DrawingValues>
    <Type>0</Type>
    <!-- Sprite等 -->
</DrawingValues>
```

## DrawingValues

描画プロパティのルート要素  
**スプライト**タイプかつ全ての子要素の省略時に省略される

### Type

描画の種類

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | なし | なし |
| 1 | スプライト | [./drawing_values/sprite.md](./drawing_values/sprite.md) |
| 3 | リボン | [./drawing_values/ribbon.md](./drawing_values/ribbon.md) |
| 4 | リング | [./drawing_values/ring.md](./drawing_values/ring.md) |
| 5 | モデル | [./drawing_values/model.md](./drawing_values/model.md) |
| 6 | 軌跡 | [./drawing_values/track.md](./drawing_values/track.md) |

1の場合省略される
