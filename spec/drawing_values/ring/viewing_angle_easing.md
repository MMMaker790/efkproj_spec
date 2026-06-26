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

### Start/End/StartSpeed/EndSpeed

[../../easing/start_end.md](../../easing/start_end.md)を参照

Center、Max/Minの構造は[./viewing_angle_random.md](./viewing_angle_random.md)を参照  
Centerは360の場合、Max/Minは**振幅**が0の場合省略される
