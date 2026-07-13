# 共通

```xml
<CommonValues>
    <MaxGeneration>
        <Value>3</Value>
        <Infinite>True</Infinite>
    </MaxGeneration>
    <LocationEffectType>0</LocationEffectType>
    <RotationEffectType>0</RotationEffectType>
    <ScaleEffectType>0</ScaleEffectType>
    <RemoveWhenLifeIsExtinct>False</RemoveWhenLifeIsExtinct>
    <RemoveWhenParentIsRemoved>True</RemoveWhenParentIsRemoved>
    <RemoveWhenAllChildrenAreRemoved>True</RemoveWhenAllChildrenAreRemoved>
    <Life>
        <Center>101</Center>
        <Max>104</Max>
        <Min>98</Min>
    </Life>
    <GenerationTime>
        <Center>5</Center>
        <Max>8</Max>
        <Min>2</Min>
    </GenerationTime>
    <GenerationTimeOffset>
        <Center>5</Center>
        <Max>8</Max>
        <Min>2</Min>
    </GenerationTimeOffset>
</CommonValues>
```

## CommonValue

共通プロパティのルート要素

## MaxGeneration

エフェクト要素の生成数  
エディタ上の名称は**生成数**

### Value

生成数  
1の場合省略される

### Infinite

無限生成フラグ  
エディタ上の名称は**無限**  
Falseの場合省略される

## LocationEffectType/RotationEffectType/ScaleEffectType

親ノードが位置/回転/拡大に与える影響  
エディタ上の名称は**位置への影響**/**回転への影響**/**拡大への影響**  

種類は以下の通り

| XML上の数値 | 実際の種類 |
| --- | --- |
| 0 | なし |
| 1 | 生成時のみ |
| 2 | 常時 |
| 3 | なし(Root依存)-非推奨 |

2の場合省略される

## RemoveWhenLifeIsExtinct

寿命が尽きたときにノードを削除するかのフラグ  
エディタ上の名称は**寿命により削除**  
Trueの場合省略される

## RemoveWhenParentIsRemoved

親ノードが削除されたときに削除するかのフラグ  
エディタ上の名称は**親削除時削除**
Falseの場合省略される

## RemoveWhenAllChildrenAreRemoved

子ノードが全て削除されたときに削除するかのフラグ  
エディタ上の名称は**子が全て消滅時削除**  
Falseの場合省略される

## Life

エフェクトが生存するフレーム数  
エディタ上の名称は**生存時間**

### Center

**生存時間**の中心値  
エディタ上の名称は**中心**  
100の場合省略される

### Max/Min

**生存時間**の最大値/最小値  
この範囲でランダムなフレーム数生存する  
エディタ上の名称は**振幅**  
**中心** + **振幅**がMaxに、**中心** - **振幅**がMinになる  
**振幅**が0の場合省略される

## GenerationTime

生成し続けるフレーム数  
エディタ上の名称は**生成時間**

CenterとMax/Minは**生存時間**と同じ  
Centerは1の場合、Max/Minは**振幅**が0の場合省略される

## GenerationTimeOffset

生成までの待機フレーム数  
エディタ上の名称は**生成開始時間**

CenterとMax/Minは**生存時間**と同じ  
Centerは0の場合、Max/Minは**振幅**が0の場合省略される
