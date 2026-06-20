# 角度・加速・加速度

```xml
<RotationValues>
    <type>1</type>
    <PVA>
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
    </PVA>
</RotationValues>
```

## PVA

**角度・加速・加速度**タイプのルート要素

### Rotation/Velocity/Acceleration

角度/加速/加速度の要素  
エディタ上の名称は<strong>角度(度)</strong>/<strong>角加速(度)</strong>/<strong>角加速度(度)</strong>

#### X/Y/Z

各値  
CenterとMax/Minが両方省略される場合省略される

##### Center

各値の中心値  
エディタ上の名称は**中心**  
0の場合省略される

##### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される