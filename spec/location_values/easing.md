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

- **省略条件**: 子要素が全て省略

### Start/End/StartSpeed/EndSpeed

[../easing/start_end.md](../easing/start_end.md)を参照

#### X/Y/Z

各値

- **省略条件**: 子要素が全て省略

##### Center/Max/Min

[../values/center_max_min.md](../values/center_max_min.md)を参照

- **Centerの省略条件**: 0
