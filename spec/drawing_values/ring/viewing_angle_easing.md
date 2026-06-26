# イージング

```xml
<Ring>
    <ViewingAngle>2</ViewingAngle>
    <ViewingAngle_Easing>
        <Start>
            <Center>10</Center>
            <Max>13</Max>
            <Min>7</Min>
        </Start>
        <End>
            ...
        </End>
    </ViewingAngle_Easing>
</Ring>
```

## ViewingAngle_Easing

**イージング**タイプのルート要素

### Start/End

イージングの開始/終了位置  
生成時に開始位置に、寿命が尽きる時に終了位置になる  
エディタ上の名称は**始点**/**終点**

Center、Max/Minの構造は[./viewing_angle_random.md](./viewing_angle_random.md)を参照  
Centerは360の場合、Max/Minは**振幅**が0の場合省略される

### StartSpeed/EndSpeed

[../../easing/start_end_speed.md](../../easing/start_end_speed.md)を参照
