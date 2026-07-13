# アニメーション

```xml
<RendererCommonValues>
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
</RendererCommonValues>
```

## UVAnimation

**アニメーション**タイプのルート要素  
全子要素の省略時に省略される

### Start/Size

アニメーション一枚の始点/終点  
構造は[./uv_fixed.md](./uv_fixed.md)を参照

### FrameLength

アニメーション一枚の表示フレーム数  
エディタ上の名称は**1枚あたりの時間**  
全子要素の省略時に省略される

#### Value

フレーム数(最小は1)  
1の場合省略される

#### Infinite

アニメーション一枚だけを表示するフラグ  
エディタ上の名称は**無限**  
Falseの場合省略される

### FrameCountX/FrameCountY

画像の横/縦を分割し、アニメーションの1フレームにする(1が最小)  
エディタ上の名称は**横方向枚数**/**縦方向枚数**  
1の場合省略される

### LoopType

アニメーションのループ設定  
エディタ上の名称は**ループ**

種類は以下の通り

| XML上の数値 | 実際の種類 | 備考 |
| --- | --- | --- |
| 0 | なし | アニメーション終了時のフレームで固定 |
| 1 | ループ | 終了時に再び再生される |
| 2 | 逆ループ | 終了後に反転したアニメーションが再生される |

0の場合省略される

### StartSheet

アニメーションの開始フレーム  
エディタ上の名称は**開始枚数**  
全子要素の省略時に省略される

#### Center

アニメーション開始フレームの中心値  
エディタ上の名称は**中心**  
0の場合省略される

#### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される
