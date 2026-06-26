# イージング

```xml
<Ring>
    <CenterRatio>2</CenterRatio>
    <CenterRatio_Easing>
        <Start>
            <Center>0.9</Center>
            <Max>1</Max>
            <Min>0.8</Min>
        </Start>
        <End>
            ...
        </End>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </CenterRatio_Easing>
</Ring>
```

## CenterRatio_Easing

**イージング**タイプのルート要素

### Start/End

イージングの開始/終了位置  
生成時に開始位置に、寿命が尽きる時に終了位置になる  
エディタ上の名称は**始点**/**終点**

Center、Max/Minは[./center_ratio_random.md](./center_ratio_random.md)を参照


### StartSpeed/EndSpeed

[../../easing/start_end_speed.md](../../easing/start_end_speed.md)を参照
