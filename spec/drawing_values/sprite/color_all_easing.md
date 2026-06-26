# イージング

```xml
<Sprite>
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
</Sprite>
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

[../../easing/start_end_speed.md](../../easing/start_end_speed.md)を参照
