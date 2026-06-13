# 回転

```xml
<RotationValues>
    <Type>1<Type>
    <!-- Fixed等 -->
</RotationValues>
```

## RotationValues

回転プロパティのルート要素  
**角度**タイプかつ全ての値が0の場合省略される

## Type

回転制御の種類

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | 角度 |
| 1 | 角度・加速・加速度 |
| 2 | イージング |
| 3 | 任意軸 角度・加速・加速度 |
| 4 | 任意軸 イージング |
| 5 | 角度(Fカーブ) |

0の場合省略される

## 角度

```xml
<RotationValues>
    <Fixed>
        <Rotation>
            <X>1</X>
            <Y>1</Y>
            <Z>1</Z>
        </Rotation>
    </Fixed>
</RotationValues>
```

### Fixed

**角度**タイプのルート要素

#### Rotation

##### X/Y/Z

エフェクトの生成角度  
0の場合省略される

### 角度・加速・加速度

```xml
<RotationValues>
    <type>1</type>
    <PVA>
        <Rotation>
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
        </Rotation>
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
</RotationValues>
```

### PVA

**角度・加速・加速度**タイプのルート要素

#### Rotation/Velocity/Acceleration

角度/加速/加速度の要素  
エディタ上の名称は<strong>角度(度)</strong>/<strong>角加速(度)</strong>/<strong>角加速度(度)</strong>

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
<RotationValues>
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
</RotationValues>
```

### Easing

**イージング**タイプのルート要素

#### Start/End

イージングの開始/終了角度   
生成時に開始角度に、寿命が尽きる時に終了角度になる  
エディタ上の名称は**始点**/**終点**  

Center、Max/Minの構造は**角度・加速・加速度**と同じ  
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

## 任意軸 角度・加速・加速度

```xml
<RotationValues>
    <type>3</type>
    <AxisPVA>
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
        <Rotation>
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
        </Rotation>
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
    </AxisPVA>
</RotationValues>
```

### AxisPVA

**任意軸 角度・加速・加速度**タイプのルート要素

#### Axis

回転の軸  
エディタ上の名称は**回転軸**

##### X/Y/Z

軸のベクトル

Center、Max/Minの構造は**角度・加速・加速度**と同じ  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される

#### Location/Velocity/Acceleration

**角度・加速・加速度**と同じ

## 任意軸 イージング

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

### AxisEasing

**任意軸 イージング**タイプのルート要素

#### Axis

**任意軸 角度・加速・加速度**と同じ

#### Start/End/StartSpeed/EndSpeed

**イージング**と同じ

## Fカーブ

```xml
<RotationValues>
    <Type>5</Type>
    <RotationFCurve>
        <FCurve>...</FCurve>
    </RotationFCurve>
</RotationValues>
```

### RotationFCurve

**Fカーブ**タイプのルート要素

FCurveについては[Fカーブ](./f_curve.md)を参照

キー名はX/Y/Z