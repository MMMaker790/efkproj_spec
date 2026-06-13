# 位置

```xml
<LocationValues>
    <Type>1<Type>
    <!-- Fixed等 -->
</LocationValues>
```

## LocationValues

位置プロパティのルート要素  
**位置**タイプかつ全ての値が0の場合省略される

## Type

位置制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 位置 |
| 1 | 位置・加速・加速度 |
| 2 | イージング |
| 3 | 位置(Fカーブ) |

0の場合省略される

## 位置

```xml
<LocationValues>
    <Fixed>
        <Location>
            <X>1</X>
            <Y>1</Y>
            <Z>1</Z>
        </Location>
    </Fixed>
</LocationValues>
```

### Fixed

**位置**タイプのルート要素

#### X/Y/Z

エフェクトの生成位置  
0の場合省略される

## 位置・加速・加速度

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

### PVA

**位置・加速・加速度**タイプのルート要素

#### Location/Velocity/Acceleration

位置/加速/加速度の要素  
エディタ上の名称は**位置**/**加速**/**加速度**

##### X/Y/Z

各値  
CenterとMax/Minが両方省略される場合省略される

###### Center

各値の中心値  
エディタ上の名称は**中心**  
0の場合省略される

###### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される

## イージング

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

### Easing

**イージング**タイプのルート要素

#### Start/End

イージングの開始/終了位置  
生成時に開始位置に、寿命が尽きる時に終了位置になる  
エディタ上の名称は**始点**/**終点**  

Center、Max/Minの構造は前述と同じ  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される

#### StartSpeed/EndSpeed

イージングの補完速度  
エディタ上の名称は**始点速度**/**終点速度**

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 30 | 高速3 |
| 20 | 高速2 |
| 10 | 高速1 |
| 0 | 等速 |
| -10 | 低速1 |
| -20 | 低速2 |
| -30 | 低速3 |

0の場合省略される

## Fカーブ

```xml
<LocationValues>
    <Type>3</Type>
    <LocationFCurve>
        <FCurve>...</FCurve>
    </LocationFCurve>
</LocationValues>
```

### LocationFCurve

**Fカーブ**タイプのルート要素

FCurveについては[Fカーブ](./f_curve.md)を参照

キー名はX/Y/Z