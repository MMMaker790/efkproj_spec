# イージング

```xml
<Ring>
    <OuterColor>2</OuterColor>
    <OuterColor_Easing>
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
        <EndSpeed>-10</EndSpeed>
    </OuterColor_Easing>
    <CenterColor>2</CenterColor>
    <CenterColor_Easing>
        ...
    </CenterColor_Easing>
    <InnerColor>2</InnerColor>
    <InnerColor_Easing>
        ...
    </InnerColor_Easing>
</Ring>
```

## OuterColor_Easing/CenterColor_Easing/InnerColor_Easing

**イージング**タイプのルート要素

### Start/End/StartSpeed/EndSpeed

[../../easing/start_end.md](../../easing/start_end.md)を参照

R/G/B/A、Max/Min/DrawnAsは[./outer_center_inner_color_random.md](./outer_center_inner_color_random.md)を参照
