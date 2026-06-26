# イージング

```xml
<RotationValues>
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
</RotationValues>
```

## Easing

**イージング**タイプのルート要素

### Start/End

イージングの開始/終了角度   
生成時に開始角度に、寿命が尽きる時に終了角度になる  
エディタ上の名称は**始点**/**終点**  

#### Center

各値の中心値  
エディタ上の名称は**中心**  
0の場合省略される

#### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される

Center、Max/Minの構造は[./pva.md](./pva.md)を参照  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される

### StartSpeed/EndSpeed

[../easing/start_end_speed.md](../easing/start_end_speed.md)を参照
