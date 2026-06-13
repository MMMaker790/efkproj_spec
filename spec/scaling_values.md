# 拡大

```xml
<ScaliingValues>
    <Type>1<Type>
    <!-- Fixed等 -->
</ScalingValues>
```

## ScalingValues

位置プロパティのルート要素  
**拡大率**タイプかつ全ての値が1の場合省略される

## Type

拡大制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 拡大率 |
| 1 | 拡大率・加速・加速度 |
| 2 | イージング |
| 3 | 単一 拡大率・加速・加速度 |
| 4 | 単一 イージング |
| 5 | 拡大率(Fカーブ) |

0の場合省略される

## 拡大率

```xml
<ScalingValues>
    <Fixed>
        <Scale>
            <X>1</X>
            <Y>1</Y>
            <Z>1</Z>
        </Scale>
    </Fixed>
</ScalingValues>
```

### Fixed

**拡大率**タイプのルート要素

#### Scale

##### X/Y/Z

エフェクトの生成時拡大率  
0の場合省略される

## 拡大率・加速・加速度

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

### PVA

**拡大率・加速・加速度**タイプのルート要素

#### Scale/Velocity/Acceleration

角度/加速/加速度の要素  
エディタ上の名称は**拡大率**/**拡大速度**/**拡大加速度**

##### X/Y/Z

各値  
CenterとMax/Minが両方省略される場合省略される

###### Center

各値の中心値  
エディタ上の名称は**中心**  
Location内のCenterは1の場合、それ以外は0の場合省略される

###### Max/Min

各値の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される

## イージング

```xml
<ScalingValues>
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
</ScalingValues>
```

### Easing

**イージング**タイプのルート要素

#### Start/End

イージングの開始/終了拡大率   
生成時に開始拡大率に、寿命が尽きる時に終了拡大率になる  
エディタ上の名称は**始点**/**終点**  

Center、Max/Minの構造は**拡大率・加速・加速度**と同じ  
Centerは1の場合、Max/Minは**振幅**が0の場合省略される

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

## 単一 拡大率・加速・加速度

```xml
<ScalingValues>
    <Type>3</Type>
    <SinglePVA>
        <Scale>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </Scale>
        <Velocity>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </Velocity>
        <Acceleration>
            <Center>5</Center>
            <Max>8</Max>
            <Min>2</Min>
        </Acceleration>
    </SinglePVA>
</ScalingValues>
```

### SinglePVA

**単一 拡大率・加速・加速度**タイプのルート要素

#### Scale/Velocity/Acceleration

**拡大率・加速・加速度**のX/Y/Zが省略される

## 単一 イージング

```xml
<ScalingValues>
    <type>2</type>
    <SingleEasing>
        <Start>
            <Center>5</Center> 
            <Max>8</Max> 
            <Min>2</Min>
        </Start>
        <End>
            <Center>10</Center> 
            <Max>13</Max> 
            <Min>7</Min> 
        </End>
        <StartSpeed>-10</StartSpeed>
        <EndSpeed>10</EndSpeed>
    </SingleEasing>
</ScalingValues>
```

### SingleEasing

**単一 イージング**タイプのルート要素

#### Start/End

**イージング**のX/Y/Zが省略される

#### StartSpeed/EndSpeed

**イージング**と同じ

## Fカーブ

```xml
<ScalingValues>
    <Type>5</Type>
    <FCurve>
        <FCurve>...</FCurve>
    </FCurve>
</ScalingValues>
```

### FCurve

**Fカーブ**タイプのルート要素

FCurveについては[Fカーブ](./f_curve.md)を参照

キー名はX/Y/Z