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

- **省略条件**: 子要素が全て省略

## MaxGeneration

エフェクト要素の生成数  
エディタ上の名称は**生成数**

- **省略条件**: 子要素が全て省略

### Value

生成数

- **省略条件**: 1

### Infinite

無限生成フラグ  
エディタ上の名称は**無限**

- **省略条件**: False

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

- **省略条件**: 2

## RemoveWhenLifeIsExtinct

寿命が尽きたときにノードを削除するかのフラグ  
エディタ上の名称は**寿命により削除**

- **省略条件**: True

## RemoveWhenParentIsRemoved

親ノードが削除されたときに削除するかのフラグ  
エディタ上の名称は**親削除時削除**

- **省略条件**: False

## RemoveWhenAllChildrenAreRemoved

子ノードが全て削除されたときに削除するかのフラグ  
エディタ上の名称は**子が全て消滅時削除**

- **省略条件**: False

## Life

エフェクトが生存するフレーム数  
エディタ上の名称は**生存時間**

- **省略条件**: 子要素が全て省略

### Center/Max/Min

[./values/center_max_min.md](./values/center_max_min.md)を参照  
値は整数  

- **省略条件**:
  - Center: 100
  - Max/Min: **振幅**が0

## GenerationTime

生成し続けるフレーム数  
エディタ上の名称は**生成時間**

- **省略条件**: 子要素が全て省略

### Center/Max/Min

[./values/center_max_min.md](./values/center_max_min.md)を参照  
値は整数  

- **省略条件**:
  - Center: 1
  - Max/Min: **振幅**が0

## GenerationTimeOffset

生成までの待機フレーム数  
エディタ上の名称は**生成開始時間**

- **省略条件**: 子要素が全て省略

### Center/Max/Min

[./values/center_max_min.md](./values/center_max_min.md)を参照  
値は整数  

- **省略条件**:
  - Center: 0
  - Max/Min: **振幅**が0
  