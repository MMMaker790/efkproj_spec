# イージング

```xml
<Ring>
    <Outer>2</Outer>
    <Outer_Easing>
        <Start>
            <X>
                <Center>3</Center>
                <Max>4</Max>
                <Min>2</Min>
            </X>
            <Y>
                ...
            </Y>
        </Start>
        <End>
            ...
        </End>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </Outer_Easing>
    <Inner>2</Inner>
    <Inner_Easing>
        ...
    </Inner_Easing>
</Ring>
```

## Outer_Easing/Inner_Easing

**イージング**タイプのルート要素

### Start/End

イージングの開始/終了位置   
生成時に開始位置に、寿命が尽きる時に終了位置になる  
エディタ上の名称は**始点**/**終点**

X/Y、Center/Max/Minは[./outer_inner_pva.md](./outer_inner_pva.md)を参照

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