# 基本仕様

```xml
<?xml version="1.0" encoding="utf-8"?>
<EffekseerProject>
    <Root>
        <Name>Root</Name>
        <Children>
            <Node>...</Node>
            <Node>...</Node>
            .
            .
            .
        </Children>
    </Root>
    <ToolVersion>1.43f</ToolVersion>
    <Version>3</Version>
    <StartFrame>0</StartFrame>
    <EndFrame>120</EndFrame>
    <IsLoop>True</IsLoop>
</EffekseerProject>
```

## EffekseerProject

ルート要素

### Root

ルートノード  
ルートノードは子以外の要素を持たない

#### Name

ルートノードの名前

#### Children

ルートノードの子ノード  
子ノードが無い場合省略される

##### Node

[ノード基本仕様](./node_specs.md)を参照

### ToolVersion

作成に使用したEffekseerのバージョン  
.efkprojを使用する中での最新バージョンは1.43f

### Version

ファイル形式のバージョン？よくわからない

### StartFrame

エフェクトの開始フレーム

### EndFrame

エフェクトの終了フレーム

### IsLoop

ループフラグ