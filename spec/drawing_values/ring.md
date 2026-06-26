# リング

```xml
<DrawingValues>
    <Type>4</Type>
    <Ring>
        <RenderingOrder>1</RenderingOrder>
        <Billboard>0</Billboard>
        <VertexCount>4</VertexCount>
        <ViewingAngle>1</ViewingAngle>
        <!-- ViewingAngle_Random等 -->
        <Outer>1</Outer>
        <!-- Outer_PVA等 -->
        <Inner>1</Inner>
        <!-- Inner_PVA等 -->
        <CenterRatio>1</CenterRatio>
        <!-- CenterRatio_Random等 -->
        <OuterColor>1</OuterColor>
        <!-- OuterColor_Random等 -->
        <CenterColor>1</CenterColor>
        <!-- CenterColor_Random等 -->
        <InnerColor>1</InnerColor>
        <!-- InnerColor_Random等 -->
    </Ring>
</DrawingValues>
```

## Ring

**リング**タイプのルート要素

### RenderingOrder

リングの描画順  
エディタ上の名称は**描画順**

種類は以下の通り

| XML上の数値 | 実際の種類 | 備考 |
| --- | --- | --- |
| 0 | 生成順 | 先に生成したエフェクトが後ろに描画 |
| 1 | 生成順の逆 | 先に生成したエフェクトが前に描画 |

0の場合省略される

### Billboard

ビルボードの種類  
エディタ上の名称は**配置方法**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | ビルボード |
| 1 | Y軸固定 |
| 2 | 固定 |
| 3 | Z軸回転ビルボード |

2の場合省略される

### VertexCount

リングの頂点数  
多いほど円に近くなる  
16の場合省略される

### ViewingAngle

リングの表示角度の種類  
エディタ上の名称は**表示角度**  

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 位置 | [./ring/viewing_angle_fixed.md](./ring/viewing_angle_fixed.md) |
| 1 | ランダム | [./ring/viewing_angle_random.md](./ring/viewing_angle_random.md) |
| 2 | イージング | [./ring/viewing_angle_easing.md](./ring/viewing_angle_easing.md) |

### Outer/Inner

外輪/内輪位置の制御種類  
エディタ上の名称は**外輪**/**内輪**

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 位置 | [./ring/outer_inner_fixed.md](./ring/outer_inner_fixed.md) |
| 1 | 位置・速度・加速度 | [./ring/outer_inner_pva.md](./ring/outer_inner_pva.md) |
| 2 | イージング | [./ring/outer_inner_easing.md](./ring/outer_inner_easing.md) |

### CenterRatio

リングの中心位置の制御種類
エディタ上の名称は**中心比率**  

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 位置 | [./ring/center_ratio_fixed.md](./ring/center_ratio_fixed.md) |
| 1 | ランダム | [./ring/center_ratio_random.md](./ring/center_ratio_random.md) |
| 2 | イージング | [./ring/center_ratio_easing.md](./ring/center_ratio_easing.md) |

0の場合省略される

### OuterColor/CenterColor/InnerColor

外側/中心/内側の色の制御種類  
エディタ上の名称は**外輪色**/**中心色**/**内輪色**

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 固定 | [./ring/outer_center_inner_color_fixed.md](./ring/outer_center_inner_color_fixed.md) |
| 1 | ランダム | [./ring/outer_center_inner_color_random.md](./ring/outer_center_inner_color_random.md) |
| 2 | イージング | [./ring/outer_center_inner_color_easing.md](./ring/outer_center_inner_color_easing.md) |
