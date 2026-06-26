# モデル

```xml
<DrawingValues>
    <Type>5</Type>
    <Model>
        <Model>Model/Sphere.efkmodel</Model>
        <NormalTexture>Texture/NormalMap.png</NormalTexture>
        <Billboard>0</Billboard>
        <Lighting>False</Lighting>
        <Culling>1</Culling>
        <Color>1</Color>
        <!-- Color_Random等 -->
    </Model>
</DrawingValues>
```

## Model

**モデル**タイプのルート要素

### Model

読み込むモデル  
モデルの拡張子は.efkmodel  
エディタ上の名称は**モデル**  
エディタでは.fbxと.mqoも読み込めるが、自動で.efkmodelに変換される

### NormalTexture

ノーマルマップの画像  
画像の拡張子は.png  
エディタ上の名称は**法線画像**  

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

### Lighting

ライティングを描画するかのフラグ  
エディタ上の名称は**ライティング**  
Trueの場合省略される

### Culling

表面の描画方法の種類  
エディタ上の名称は**カリング**  

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 表表示 |
| 1 | 裏表示 |
| 2 | 両面表示 |

### Color

全体色の制御種類  
エディタ上の名称は**全体色**

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 固定 | [./model/color_fixed.md](./model/color_fixed.md) |
| 1 | ランダム | [./model/color_random.md](./model/color_random.md) |
| 2 | イージング | [./model/color_easing.md](./model/color_easing.md) |
| 3 | Fカーブ(RGBA) | [./model/color_f_curve.md](./model/color_f_curve.md) |
