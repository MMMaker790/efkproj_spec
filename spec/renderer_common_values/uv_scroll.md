# スクロール

```xml
<RendererCommonValues>
    <UV>3</UV>
    <UVScroll>
        <Start>
            <X>
                <Center>5</Center>
                <Max>8</Max>
                <Min>2</Min>
            </X>
            <Y>
                ...
            </Y>
        </Start>
        <Size>
            <X>
                ...
            </X>
            <Y>
                ...
            </Y>
        </Size>
        <Speed>
            <X>
                ...
            </X>
            <Y>
                ...
            </Y>
        </Speed>
    </UVScroll>
</RendererCommonValues>
```

## UVScroll

**スクロール**タイプのルート要素  
全子要素の省略時に省略される

### Start/Size

開始時のUV座標の始点/終点  
構造は[./uv_fixed.md](./uv_fixed.md)を参照

### Speed

UV座標の変化速度  
エディタ上の名称は**移動速度**

#### X/Y

各値  
子要素が全て省略時に省略される

##### Center/Max/Min

[../values/center_max_min.md](../values/center_max_min.md)を参照  
Centerは0の場合省略される
