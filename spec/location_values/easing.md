# イージング

```xml
<LocationValues>
    <type>2</type>
    <Easing>
        <Start>
            <X> <Center>5</Center> <Max>8</Max> <Min>2</Min> </X>
            <Y> <Center>5</Center> <Max>8</Max> <Min>2</Min> </Y>
            <Z> <Center>5</Center> <Max>8</Max> <Min>2</Min> </Z>
        </Start>
        <End>
            <X> <Center>10</Center> <Max>13</Max> <Min>7</Min> </X>
            <Y> <Center>10</Center> <Max>13</Max> <Min>7</Min> </Y>
            <Z> <Center>10</Center> <Max>13</Max> <Min>7</Min> </Z>
        </End>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </Easing>
</LocationValues>
```

## Easing

**イージング**タイプのルート要素

### Start/End/StartSpeed/EndSpeed

[../easing/start_end.md](../easing/start_end.md)を参照

Center、Max/Minの構造は[./pva.md](./pva.md)を参照  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される
