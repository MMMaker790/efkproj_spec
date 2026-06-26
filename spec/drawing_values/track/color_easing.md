# イージング

```xml
<Track>
    <ColorLeft>2</ColorLeft>
    <ColorLeft_Easing>
        <Start>
            <R>
                <Max>222</Max>
                <Min>222</Min>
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
        <StartSpeed>10</StartSpeed>
        <EndSpeed>-10<EndSpeed>
    </ColorLeft_Easing>
    <ColorLeftMiddle>2</ColorLeftMiddle>
    <ColorLeftMiddle_Easing>
        ...
    </ColorLeftMiddle_Easing>
    <ColorCenter>2</ColorCenter>
    <ColorCenter_Easing>
        ...
    </ColorCenter_Easing>
    <ColorCenterMiddle>2</ColorCenterMiddle>
    <ColorCenterMiddle_Easing>
        ...
    </ColorCenterMiddle_Easing>
    <ColorRight>2</ColorRight>
    <ColorRight_Easing>
        ...
    </ColorRight_Easing>
    <ColorRightMiddle>2</ColorRightMiddle>
    <ColorRightMiddle_Easing>
        ...
    </ColorRightMiddle_Easing>
</Track>
```

## ColorLeft_Easing/ColorLeftMiddle_Easing/ColorCenter_Easing/ColorCenterMiddle_Easing/ColorRight_Easing/ColorRightMiddle_Easing

**イージング**タイプのルート要素

### Start/End/StartSpeed/EndSpeed

[../../easing/start_end.md](../../easing/start_end.md)を参照

#### R/G/B/A/Max/Min/DrawnAs

[../../values/rgba.md](../../values/rgba.md)を参照  
Max/Minは255の場合省略される
