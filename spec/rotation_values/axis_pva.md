# 任意軸 角度・加速・加速度

```xml
<RotationValues>
    <type>3</type>
    <AxisPVA>
        <Axis>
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
        </Axis>
        <Rotation>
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
        </Rotation>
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
    </AxisPVA>
</RotationValues>
```

## AxisPVA

**任意軸 角度・加速・加速度**タイプのルート要素

### Axis

回転の軸  
エディタ上の名称は**回転軸**

#### X/Y/Z

軸のベクトル

Center、Max/Minの構造は[./pva.md](./pva.md)を参照  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される

### Rotation/Velocity/Acceleration

角度/加速/加速度の要素  
エディタ上の名称は<strong>角度(度)</strong>/<strong>角加速(度)</strong>/<strong>角加速度(度)</strong>

#### X/Y/Z

各値  
子要素が全て省略時に省略される

##### Center/Max/Min

[../values/center_max_min.md](../values/center_max_min.md)を参照  
Centerは0の場合省略される
