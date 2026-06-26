# ランダム

```xml
<Ring>
    <OuterColor>1</OuterColor>
    <OuterColor_Random>
        <R>
            <Max>254</Max>
            <Min>254</Min>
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
    </OuterColor_Random>
    <CenterColor>1</CenterColor>
    <CenterColor_Random>
        ...
    </CenterColor_Random>
    <InnerColor>1</InnerColor>
    <InnerColor_Random>
        ...
    </InnerColor_Random>
</Ring>
```

## OuterColor_Random/CenterColor_Random/InnerColor_Random

**ランダム**タイプのルート要素

### R/G/B/A

各値

#### Max/Min

各値の最大値/最小値  
エディタ上の名称は**最大**/**最小**  
以下の場合省略される

- OuterColor_Random/InnerColor_Random: R/G/Bが255、Aが0
- CenterColor_Random: R\G\B\Aが255

#### DrawnAs

不明
