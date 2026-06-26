# ランダム

```xml
<Ring>
    <CenterRatio>1</CenterRatio>
    <CenterRatio_Random>
        <Center>0.4</Center>
        <Max>0.6</Max>
        <Min>0.2</Min>
    </CenterRatio_Random>
</Ring>
```

## CenterRatio_Random

**ランダム**タイプのルート要素

### Center

各値の中心値  
エディタ上の名称は**中心**  
0.5の場合省略される

### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される
