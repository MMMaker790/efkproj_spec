# 描画共通

```xml
<RendererCommonValues>
    <ColorTexture>Texture/Particle.png</ColorTexture>
    <AlphaBlend>0</AlphaBlend>
    <Filter>0</Filter>
    <Wrap>1</Wrap>
    <ZWrite>True</ZWrite>
    <ZTest>False</ZTest>
    <FadeInType>1</FadeInType>
    <FadeIn>
        <Frame>10</Frame>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </FadeIn>
    <FadeOutType>1</FadeOutType>
        <FadeOut>
        <Frame>10</Frame>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </FadeOut>
    <UV>1</UV>
    <!-- UIFixed等 -->
    <ColorInheritType>1</ColorInheritType>
    <Distortion>True</Distortion>
    <DistortionIntensity>2</DistortionIntensity>
</RendererCommonValues>
```

## RendererCommonValues

描画共通プロパティのルート要素

- **省略条件**: 子要素が全て省略

### ColorTexture

読み込むテクスチャのパス  
エディタ上の名称は**色/歪み画像**

- **省略条件**: パスの指定が無い

### AlphaBlend

アルファブレンドの種類  
エディタ上の名称は**ブレンド**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 不透明 |
| 1 | 通常 |
| 2 | 加算 |
| 3 | 減算 |
| 4 | 乗算 |

- **省略条件**: 1

### Filter

パーティクル表示時に適用されるフィルタ  
エディタ上の名称は**フィルタ**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 最近傍 |
| 1 | 線形 |

- **省略条件**: 1

### Wrap

画像の外側の処理  
エディタ上の名称は**外側**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 繰り返し |
| 1 | クランプ |

- **省略条件**: 0

### ZWrite

パーティクル表示時に深度情報を書き込むかのフラグ  
深度情報書き込み後に、**深度テスト**が有効なパーティクルを描画すると、そのパーティクルが奥にある場合、描画されない  
エディタ上の名称は**深度書き込み**

- **省略条件**: False

### ZTest

深度テストのフラグ  
エディタ上の名称は**深度テスト**

- **省略条件**: False

### FadeInType/FadeOutType

フェードイン/アウトするかのフラグ(0=False、1=True)  
エディタ上の名称は**フェードイン**/**フェードアウト**

- **省略条件**: 0

### FadeIn/FadeOut

フェードイン/アウトの設定  

- **省略条件**: 子要素が全て省略

#### Frame

フェードイン/アウトにかかるフレーム数  
エディタ上の名称は**フレーム数**

- **省略条件**: 1

#### StartSpeed/EndSpeed

フェードイン/アウトの補完速度  
エディタ上の名称は**始点速度**/**終点速度**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 30 | 高速3 |
| 20 | 高速2 |
| 10 | 高速1 |
| 0 | 等速 |
| -10 | 低速1 |
| -20 | 低速2 |
| -30 | 低速3 |

- **省略条件**: 0

### UV

UV制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 | リンク |
| --- | --- | --- |
| 0 | 標準 | なし |
| 1 | 固定 | [./renderer_common_values/uv_fixed.md](./renderer_common_values/uv_fixed.md) |
| 2 | アニメーション | [./renderer_common_values/uv_animation.md](./renderer_common_values/uv_animation.md) |
| 3 | スクロール | [./renderer_common_values/uv_scroll.md](./renderer_common_values/uv_scroll.md) |
| 4 | Fカーブ | [./renderer_common_values/uv_f_curve.md](./renderer_common_values/uv_f_curve.md) |

- **省略条件**: 0

### ColorInheritType

親の色の変化を継承するか  
エディタ上の名称は**色への影響**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | なし |
| 1 | 生成時のみ |
| 2 | 常時 |
| 3 | なし(Root依存)-非推奨 |

- **省略条件**: 0

### Distortion

画像を歪みとして扱うフラグ  
歪みとして扱う際には、RGBのうち、  
Rを左右方向の(127を中心として、0は左方向、255は右方向)、  
Gを上下方向の(127を中心として、0は上方向、255は下方向)  
歪みの強さとして扱う。  
エディタ上の名称は**歪み**

- **省略条件**: False

### DistortionIntensity

歪みの強さ  
エディタ上の名称は**歪み強度**

- **省略条件**: 1
