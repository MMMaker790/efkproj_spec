# スプライト

```xml
<DrawingValues>
    <Sprite>
        <RenderingOrder>1</RenderingOrder>
        <Billboard>3</Billboard>
        <ColorAll>1<ColorAll>
        <!-- ColorAll_Fixed等 -->
         <Color>1</Color>
         <Color_Fixed_LL>
            <R>128</R>
            <G>128</G>
            <B>128</B>
            <A>128</A>
         </Color_Fixed_LL>
         <Color_Fixed_LR>
            ...
        </Color_Fixed_LR>
        <Color_Fixed_UL>
            ...
        </Color_Fixed_UL>
        <Color_Fixed_UR>
            ...
        </Color_Fixed_UR>
        <Position>1</Position>
        <Position_Fixed_LL>
            <X>-1</X>
            <Y>-1<Y>
        </Position_Fixed_LL>
        <Position_Fixed_LR>
            ...
        </Position_Fixed_LR>
        <Position_Fixed_UL>
            ...
        </Position_Fixed_UL>
        <Position_Fixed_UR>
            ...
        </Position_Fixed_UR>
    </Sprite>
</DrawingValues>
```

## DrawingValues

**スプライト**タイプのルート要素

### RenderingOrder

スプライトの描画順  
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

0の場合省略される

### ColorAll

全体色の制御種類  
エディタ上の名称は**全体色**

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 固定 | [./sprite/color_all_fixed.md](./sprite/color_all_fixed.md) |
| 1 | ランダム | [./sprite/color_all_random.md](./sprite/color_all_random.md) |
| 2 | イージング | [./sprite/color_all_easing.md](./sprite/color_all_easing.md) |
| 3 | Fカーブ(RGBA) | [./sprite/color_all_f_curve.md](./sprite/color_all_f_curve.md) |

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

### Color_Fixed_LL/Color_Fixed_LR/Color_Fixed_UL/Color_Fixed_UR

**固定**タイプの際に設定する各頂点の色  
エディタ上の名称は**左下色**/**右下色**/**左上色**/**右上色**  
**標準**タイプの場合、または子要素が全て省略時に省略される

#### R/G/B/A

色の値  
255の場合省略される

### Position

頂点座標の制御種類  
エディタ上の名称は**頂点座標**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 標準 |
| 1 | 固定 |

0の場合省略される

### Position_Fixed_LL/Position_Fixed_LR/Position_Fixed_UL/Position_Fixed_UR

**固定**タイプの際に設定する各頂点の座標  
エディタ上の名称は**左下座標**/**右下座標**/**左上座標**/**右上座標**  
**標準**タイプの場合、または子要素が全て省略時に省略される

#### X/Y

座標の値  
以下の場合省略される

- Position_Fixed_LL: Xが-0.5、Yが-0.5
- Position_Fixed_LR: Xが0.5、Yが-0.5
- Position_Fixed_UL: Xが-0.5、Yが0.5
- Position_Fixed_UR: Xが0.5、Yが0.5
