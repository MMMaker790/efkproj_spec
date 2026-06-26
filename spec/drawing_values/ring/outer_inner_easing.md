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

X/Y、Center/Max/Minは[./outer_inner_pva.md](./outer_inner_pva.md)を参照
