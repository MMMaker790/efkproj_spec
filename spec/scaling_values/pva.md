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
CenterとMax/Minが両方省略される場合省略される

##### Center

各値の中心値  
エディタ上の名称は**中心**  
Scale内のCenterは1の場合、それ以外は0の場合省略される

##### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される