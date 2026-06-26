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

[../easing/start_end_speed.md](../easing/start_end_speed.md)を参照
