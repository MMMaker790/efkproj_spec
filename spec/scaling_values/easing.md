# イージング

```xml
<ScalingValues>
    <type>2</type>
    <Easing>
        <Start>
            <X> <Center>5</Center> <Max>8</Max> <Min>2</Min> </X>
            <Y> <Center>5</Center> <Max>8</Max> <Min>2</Min> </Y>
            <Z> <Center>5</Center> <Max>8</Max> <Min>2</Min> </Z>
        </Start>
        <End>
            <X> <Center>10</Center> <Max>13</Max> <Min>7</Min> </X>
            <Y> <Center>10</Center> <Max>13</Max> <Min>7</Min> </Y>
            <Z> <Center>10</Center> <Max>13</Max> <Min>7</Min> </Z>
        </End>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </Easing>
</ScalingValues>
```

## Easing

**イージング**タイプのルート要素

### Start/End

イージングの開始/終了拡大率   
生成時に開始拡大率に、寿命が尽きる時に終了拡大率になる  
エディタ上の名称は**始点**/**終点**  

Center、Max/Minの構造は[./pva.md](./pva.md)を参照    
Centerは1の場合、Max/Minは**振幅**が0の場合省略される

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
