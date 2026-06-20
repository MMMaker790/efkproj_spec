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
子要素が全て省略時に省略される

### ColorTexture

読み込むテクスチャのパス  
エディタ上の名称は**色/歪み画像**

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

1の場合省略される

### Filter

パーティクル表示時に適用されるフィルタ  
エディタ上の名称は**フィルタ**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 最近傍 |
| 1 | 線形 |

1の場合省略される

### Wrap

画像の外側の処理  
エディタ上の名称は**外側**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 繰り返し |
| 1 | クランプ |

0の場合省略される

### ZWrite

パーティクル表示時に深度情報を書き込むかのフラグ  
深度情報書き込み後に、**深度テスト**が有効なパーティクルを描画すると、そのパーティクルが奥にある場合、描画されない  
エディタ上の名称は**深度書き込み**  
Falseの場合省略される

### ZTest

深度テストのフラグ  
エディタ上の名称は**深度テスト**  
Trueの場合省略される

### FadeInType/FadeOutType

フェードイン/アウトするかのフラグ(0=False、1=True)  
エディタ上の名称は**フェードイン**/**フェードアウト**  
0の場合省略される

### FadeIn/FadeOut

フェードイン/アウトの設定  
全子要素の省略時に省略される

#### Frame

フェードイン/アウトにかかるフレーム数  
エディタ上の名称は**フレーム数**  
1の場合省略される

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

0の場合省略される

### UV

UV制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 標準 |
| 1 | 固定 |
| 2 | アニメーション |
| 3 | スクロール |
| 4 | Fカーブ |

0の場合省略される

#### 固定

```xml
<UV>1</UV>
<UVFixed>
    <Start>
        <X>30</X>
        <Y>30</Y>
    </Start>
    <Size>
        <X>125</X>
        <Y>125</Y>
    </Size>
</UVFixed>
```

##### UVFixed

**固定**タイプのルート要素  
全子要素の省略時に省略される

###### Start/Size

UV座標の始点/終点  
エディタ上の名称は**始点**/**大きさ**

全子要素の省略時に省略される

**■ X/Y**

各座標  
0の場合省略される

#### アニメーション

```xml
<UV>2</UV>
<UVAnimation>
    <Start>
        <X>1</X>
        <Y>1</Y>
    </Start>
    <Size>
        <X>64</X>
        <Y>64</Y>
    </Size>
    <FrameLength>
        <Value>10</Value>
        <Infinite>True</Infinite>
    </FrameLength>
    <FrameCountX>2</FrameCountX>
    <FrameCountY>2</FrameCountY>
    <LoopType>1</LoopType>
    <StartSheet>
        <Center>3</Center>
        <Max>4</Max>
        <Min>2</Min>
    </StartSheet>
</UVAnimation>
```

##### UVAnimation

**アニメーション**タイプのルート要素  
全子要素の省略時に省略される

###### Start/Size

アニメーション一枚の始点/終点  
構造は**固定**と同じ

###### FrameLength

アニメーション一枚の表示フレーム数  
エディタ上の名称は**1枚あたりの時間**  
全子要素の省略時に省略される

**■ Value**

フレーム数(最小は1)  
1の場合省略される

**■ Infinite**

アニメーション一枚だけを表示するフラグ  
エディタ上の名称は**無限**  
Falseの場合省略される

###### FrameCountX/FrameCountY

画像の横/縦を分割し、アニメーションの1フレームにする(1が最小)  
エディタ上の名称は**横方向枚数**/**縦方向枚数**  
1の場合省略される

###### LoopType

アニメーションのループ設定  
エディタ上の名称は**ループ**

種類は以下の通り

| XML上の数値 | 実際の種類 | 備考 |
| --- | --- | --- |
| 0 | なし | アニメーション終了時のフレームで固定 |
| 1 | ループ | 終了時に再び再生される |
| 2 | 逆ループ | 終了後に反転したアニメーションが再生される |

0の場合省略される

###### StartSheet

アニメーションの開始フレーム  
エディタ上の名称は**開始枚数**  
全子要素の省略時に省略される

**■ Center**

アニメーション開始フレームの中心値  
エディタ上の名称は**中心**  
0の場合省略される

**■ Max/Min**

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される

#### スクロール

```xml
<UV>3</UV>
<UVScroll>
    <Start>
        <X>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </X>
        <Y>
            ...
        </Y>
    </Start>
    <Size>
        <X>
            ...
        </X>
        <Y>
            ...
        </Y>
    </Size>
    <Speed>
        <X>
            ...
        </X>
        <Y>
            ...
        </Y>
    </Speed>
</UVScroll>
```

##### UVScroll

**スクロール**タイプのルート要素  
全子要素の省略時に省略される

###### Start/Size

開始時のUV座標の始点/終点  
構造は**固定**と同じ

###### Speed

UV座標の変化速度  
エディタ上の名称は**移動速度**

Center、Max/Minの構造は**アニメーション**と同じ  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される

#### Fカーブ

```xml
<UV>4</UV>
<UVFCurve>
    <Start>
        <Keys>
            <X>
                <StartType>1</StartType>
                ...
            </X>
        </Keys>
    </Start>
    <Size>
        ...
    </Size>
</UVFcurve>
```

##### UVFCurve

**Fカーブ** タイプのルート要素

###### Start/Size

UV座標の左上/右下  
エディタ上の名称は**UV(始点)**/**UV(大きさ)**

Keysの中身は[Fカーブ](./f_curve.md)を参照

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

0の場合省略される

### Distortion

画像を歪みとして扱うフラグ  
歪みとして扱う際には、RGBのうち、  
Rを左右方向の(127を中心として、0は左方向、255は右方向)、  
Gを上下方向の(127を中心として、0は上方向、255は下方向)  
歪みの強さとして扱う。  
エディタ上の名称は**歪み**  
Falseの場合省略される

### DistortionIntensity

歪みの強さ  
エディタ上の名称は**歪み強度**  
1の場合省略される