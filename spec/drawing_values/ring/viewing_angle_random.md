# ランダム

```xml
<Ring>
    <ViewingAngle>1</ViewingAngle>
    <ViewingAngle_Random>
        <Center>355</Center>
        <Max>356</Max>
        <Min>354<Min>
    </ViewingAngle_Random>
</Ring>
```

## ViewingAngle_Random

**ランダム**タイプのルート要素

### Center

各値の中心値  
エディタ上の名称は**中心**  
360の場合省略される

### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される