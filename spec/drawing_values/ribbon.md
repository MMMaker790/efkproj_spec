# リボン

リボンを描画するには[共通](../common_values.md)で以下を設定する必要がある

- 生成数: 無限
- 位置/回転/拡大への影響: 生成時のみ

```xml
<DrawingValues>
    <Type>3</Type>
    <Ribbon>
        <ViewpointDependent>True</ViewpointDependent>
        <ColorAll>1</ColorAll>
        <!-- ColorAll_Fixed等 -->
        <Color>1</Color>
        <Color_Fixed_L>
            <R>254</R>
            <G>0</G>
            <B>0</B>
            <A>254</A>
        </Color_Fixed_L>
        <Color_Fixed_R>
            <R>254</R>
            <G>0</G>
            <B>0</B>
            <A>254</A>
        </Color_Fixed_R>
        <Position>1</Position>
        <Position_Fixed_L>-1</Position_Fixed_L>
        <Position_Fixed_R>1</Position_Fixed_R>
        <SplineDivision>2</SplineDivision>
    </Ribbon>
</DrawingValues>
```

## Ribbon

**リボン**タイプのルート要素

### ViewpointDependent

パーティクルを視点に追従させるかのフラグ  
Falseではパーティクルの回転の影響を受けず、Trueでは受ける  
エディタ上の名称は**視点追従**  
Falseの場合省略される

### ColorAll

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 固定 | [./ribbon/color_all_fixed.md](./ribbon/color_all_fixed.md) |
| 1 | ランダム | [./ribbon/color_all_random.md](./ribbon/color_all_random.md) |
| 2 | イージング | [./ribbon/color_all_easing.md](./ribbon/color_all_easing.md) |

0の場合省略される

### Color

頂点色の制御種類  
エディタ上の名称は**頂点色**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 標準 |
| 1 | 固定 |

0の場合省略される

### Color_Fixed_L/Color_Fixed_R

**固定**タイプの際に設定する各頂点の色  
エディタ上の名称は**左頂点色**/**右頂点色**  
**標準**タイプの場合、または子要素が全て省略時に省略される

#### R/G/B/A

色の値  
255の場合省略される

### Position

頂点座標の制御種類  
エディタ上の名称は**座標**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 標準 |
| 1 | 固定 |

0の場合省略される

### Position_Fixed_L/Position_Fixed_R

**固定**タイプの際に設定する各頂点の座標  
エディタ上の名称は**左座標**/**右座標**  
以下の場合省略される

- タイプ: **標準**
- Position_Fixed_L: -0.5
- Position_Fixed_R: 0.5

### SplineDivision

スプラインの分割数  
分割数が多いほど滑らかになるが、処理負荷が増える  
エディタ上の名称は**スプラインの分割数**  
1の場合省略される
