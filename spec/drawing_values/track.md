# 軌跡

軌跡を描画するには[共通](../common_values.md)で以下を設定する必要がある

- 生成数: 無限
- 位置/回転/拡大への影響: 生成時のみ

```xml
<DrawingValues>
    <Type>6</Type>
    <Track>
        <TrackSizeFor_Fixed>0.5</TrackSizeFor_Fixed>
        <TrackSizeMiddle_Fixed>0.5</TrackSizeMiddle_Fixed>
        <TrackSizeBack_Fixed>0.5</TrackSizeBack_Fixed>
        <SplineDivision>10</SplineDivision>
        <ColorLeft>1</ColorLeft>
        <!-- ColorLeft_Random等 -->
        <ColorLeftMiddle>1</ColorLeftMiddle>
        <!-- ColorLeftMiddle_Random等 -->
        <ColorCenter>1</ColorCenter>
        <!-- ColorCenter_Random等 -->
        <ColorCenterMiddle>1</ColorCenterMiddle>
        <!-- ColorCenterMiddle_Random等 -->
        <ColorRight>1</ColorRight>
        <!-- ColorRight_Random等 -->
        <ColorRightMiddle>1</ColorRightMiddle>
        <!-- ColorRightMiddle_Random等 -->
    </Track>
</DrawingValues>
```

## Track

**軌跡**タイプのルート要素

### TrackSizeFor_Fixed/TrackSizeMiddle_Fixed/TrackSizeBack_Fixed

軌跡の幅の大きさ  
エディタ上の名称は**幅前方**/**幅中間**/**幅後方**  
**幅前方**は軌跡の尾に、**幅後方**は軌跡の頭に影響を与える  
1の場合省略される

### SplineDivision

スプラインの分割数  
分割数が多いほど滑らかになるが、処理負荷が増える  
エディタ上の名称は**スプラインの分割数**  
1の場合省略される

### ColorLeft/ColorLeftMiddle/ColorCenter/ColorCenterMiddle/ColorRight/ColorRightMiddle

軌跡の色の種類  
エディタ上の名称は**色・左**/**色・左中間**/**色・中央**/**色・中央中間**/**色・右**/**色・右中間**

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 固定 | [./track/color_fixed.md](./track/color_fixed.md) |
| 1 | ランダム | [./track/color_random.md](./track/color_random.md) |
| 2 | イージング | [./track/color_easing.md](./track/color_easing.md) |
| 3 | Fカーブ(RGBA) | [./track/color_f_curve.md](./track/color_f_curve.md) |
