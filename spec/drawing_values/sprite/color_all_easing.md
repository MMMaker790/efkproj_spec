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

### Start/End/StartSpeed/EndSpeed

[../../easing/start_end.md](../../easing/start_end.md)を参照

#### R/G/B/A/Max/Min/DrawnAs

[../../values/rgba.md](../../values/rgba.md)を参照  
Max/Minは255の場合省略される
