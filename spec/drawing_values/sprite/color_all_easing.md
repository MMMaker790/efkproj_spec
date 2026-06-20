# イージング

```xml
<DrawingValues>
    <ColorAll>2</ColorAll>
    <ColorAll_Easing>
        <Start>
            <R>
                <Max>254</Max>
                <Min>128</Min>
                <DrawnAs>0<DrawnAs>
            </R>
            <G>
                ...
            </G>
            <B>
                ...
            </B>
            <A>
                ...
            </A>
        </Start>
        <End>
            ...
        </End>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </ColorAll_Easing>
</DrawingValues>
```

## ColorAll_Easing

**イージング**タイプのルート要素

### Start/End

イージングの開始/終了角度   
生成時に開始角度に、寿命が尽きる時に終了角度になる  
エディタ上の名称は**始点**/**終点**

#### R/G/B/A

[./color_all_random.md](./color_all_random.md)を参照

### StartSpeed/EndSpeed

イージングの補完速度  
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