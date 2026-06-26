# 任意軸 イージング

```xml
<RotationValues>
    <type>4</type>
    <AxisEasing>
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
    </AxisEasing>
</RotationValues>
```

## AxisEasing

**任意軸 イージング**タイプのルート要素

### Axis

[./axis_pva.md](./axis_pva.md)を参照

### Start/End/StartSpeed/EndSpeed

[./easing.md](./easing.md)を参照
