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

### Start/End

イージングの開始/終了位置  
生成時に開始位置に、寿命が尽きる時に終了位置になる  
エディタ上の名称は**始点**/**終点**

X/Y、Center/Max/Minは[./outer_inner_pva.md](./outer_inner_pva.md)を参照

### StartSpeed/EndSpeed

[../../easing/start_end_speed.md](../../easing/start_end_speed.md)を参照
