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

#### X/Y

各値

##### Center/Max/Min

[../../values/center_max_min.md](../../values/center_max_min.md)を参照  
Centerは以下の場合省略される

- Outer_PVA: Xが2、Yが0
- Inner_PVA: Xが1、Yが0
