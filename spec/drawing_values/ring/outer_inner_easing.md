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

### Start/End/StartSpeed/EndSpeed

[../../easing/start_end.md](../../easing/start_end.md)を参照

#### X/Y

各値

##### Center/Max/Min

[../../values/center_max_min.md](../../values/center_max_min.md)を参照  
Centerは以下の場合省略される

- Outer_PVA: Xが2、Yが0
- Inner_PVA: Xが1、Yが0
