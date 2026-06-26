# 拡大率・加速・加速度

```xml
<ScalingValues>
    <type>1</type>
    <PVA>
        <Scale>
            <X>
                <Center>5</Center>
                <Max>8</Max>
                <Min>2</Min>
            </X>
            <Y>
                ...
            </Y>
            <Z>
                ...
            </Z>
        </Scale>
        <Velocity>
            <X>
                ...
            </X>
            <Y>
                ...
            </Y>
            <Z>
                ...
            </Z>
        </Velocity>
        <Acceleration>
            <X>
                ...
            </X>
            <Y>
                ...
            </Y>
            <Z>
                ...
            </Z>
        </Acceleration>
    </PVA>
</ScalingValues>
```

## PVA

**拡大率・加速・加速度**タイプのルート要素

### Scale/Velocity/Acceleration

角度/加速/加速度の要素  
エディタ上の名称は**拡大率**/**拡大速度**/**拡大加速度**

#### X/Y/Z

各値  
子要素が全て省略時に省略される

##### Center/Max/Min

[../values/center_max_min.md](../values/center_max_min.md)を参照  
Centerは以下の場合省略される

- Scale: 1
- Velocity/Acceleration: 0
