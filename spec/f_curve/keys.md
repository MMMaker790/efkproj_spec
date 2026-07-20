# キー

```xml
<Keys>
    <X> <!-- 特定のキー名 -->
        <StartType>1</StartType>
        <EndType>1</EndType>
        <OffsetMax>3</OffsetMax>
        <OffsetMin>1</OffsetMin>
        <Sampling>1</Sampling>
        <Key0>
            <Frame>0</Frame>
            <Value>0</Value>
            <LeftX>0</LeftX>
            <LeftY>0</LeftY>
            <RightX>0</RightX>
            <RightY>0</RightY>
            <InterpolationType>0</InterpolationType>
        </Key0>
        <Key1>
            ...
        </Key1>
        .
        .
        .
    </X>
    <Y>
        ...
    </Y>
    <Z>
        ...
    </Z>
</Keys>
```

## Keys

各キー

- **省略条件**: 子要素が全て省略

### キー名

Fカーブによって変化する値  
キー名はFカーブを適用する値によって変化する

- **省略条件**: 子要素が全て省略

#### SrartType/EndType

一番最初/最後のキーから外側の処理  

種類は以下の通り

| XML上の数値 | 実際の種類 | 備考 |
| --- | --- | --- |
| 0 | 一定 | 外側で値が変化しない |
| 1 | ループ | 外側にも同じFカーブが続く |
| 2 | 逆ループ | 外側に反転したFカーブが続く |

- **省略条件**: 0

#### OffsetMax/OffsetMin

この値の範囲内のランダムな値が全キーに加算される  
エディタ上の名称は**オフセット**

- **省略条件**: 0

#### Sampling

サンプリング数  
値が小さいほどFカーブに忠実に変化する  
Effekseerは実際にはFカーブを近似した値を用いている  
最小は1

- **省略条件**: 1

#### Key(N)

各キー  
最初のキーから順にKey0、Key1...と続く

##### Frame

キーが設定されたフレーム  
エディタ上の名称は**フレーム**

##### Value

キーの値  
エディタ上の名称は**値**

##### LeftX/LeftY/RightX/RightY

キー間の動きにカーブを付けるためのアンカーの位置  
エディタ上の名称は**左**/**右**

##### InterpolationType

そのキーの後の補完方法  
エディタ上の名称は**補完**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | ベジェ |
| 1 | 線形 |
