# 単一 拡大率・加速・加速度

```xml
<ScalingValues>
    <Type>3</Type>
    <SinglePVA>
        <Scale>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </Scale>
        <Velocity>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </Velocity>
        <Acceleration>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </Acceleration>
    </SinglePVA>
</ScalingValues>
```

## SinglePVA

**単一 拡大率・加速・加速度**タイプのルート要素

### Scale/Velocity/Acceleration

角度/加速/加速度の要素  
エディタ上の名称は**拡大率**/**拡大速度**/**拡大加速度**

#### Center/Max/Min

[../values/center_max_min.md](../values/center_max_min.md)を参照  
Centerは以下の場合省略される

- Scale: 1
- Velocity/Acceleration: 0
