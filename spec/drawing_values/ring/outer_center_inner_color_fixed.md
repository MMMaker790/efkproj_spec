# 固定

```xml
<Ring>
    <OuterColor_Fixed>
        <R>254</R>
        <G>254</G>
        <B>254</B>
        <A>1</A>
    </OuterColor_Fixed>
    <CenterColor_Fixed>
        ...
    </CenterColor_Fixed>
    <InnerColor_Fixed>
        ...
    </InnerColor_Fixed>
</Ring>
```

## OuterColor_Fixed/CenterColor_Fixed/InnerColor_Fixed

**固定**タイプのルート要素  
子要素が全て省略時に省略される

### R/G/B/A

各値  
以下の場合省略される

- OuterColor_Fixed, InnerColor_Fixed: R/G/Bが255、Aが0
- CenterColor_Fixed: R/G/B/Aが255
