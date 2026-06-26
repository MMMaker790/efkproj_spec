# 位置・加速・加速度

```xml
<LocationValues>
    <type>1</type>
    <PVA>
        <Location>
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
        </Location>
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
</LocationValues>
```

## PVA

**位置・加速・加速度**タイプのルート要素

### Location/Velocity/Acceleration

位置/加速/加速度の要素  
エディタ上の名称は**位置**/**加速**/**加速度**

#### X/Y/Z

各値  
子要素が全て省略時に省略される

##### Center/Max/Min

[../../values/center_max_min.md](../../values/center_max_min.md)を参照  
Centerは0の場合省略される
