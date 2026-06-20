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