# 位置・速度・加速度

```xml
<Ring>
    <Outer>1</Outer>
    <Outer_PVA>
        <Location>
            <X>
                <Center>3</Center>
                <Max>4</Max>
                <Min>2</Min>
            </X>
            <Y>
                ...
            </Y>
        </Location>
        <Velocity>
            ...
        </Velocity>
        <Acceleration>
            ...
        </Acceleration>
    </Outer_PVA>
    <Inner>1</Inner>
    <Inner_PVA>
        ...
    </Inner_PVA>
</Ring>
```

## Outer_PVA/Inner_PVA

**位置・速度・加速度**タイプのルート要素

### Location/Velocity/Acceleration

位置/加速/加速度の要素  
エディタ上の名称は**位置**/**加速**/**加速度**

#### X/Y/Z

各値  
CenterとMax/Minが両方省略される場合省略される

##### Center

各値の中心値  
エディタ上の名称は**中心**  
以下の場合省略される

- Outer_PVA: Xが2、Yが0
- Inner_PVA: Xが1、Yが0

##### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される