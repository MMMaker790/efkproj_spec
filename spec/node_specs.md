# ノード基本仕様

```xml
<Node>
    <!-- CommonValue等 -->
    <Name>Node</Name>
    <Children>
        <Node>...</Node>
        <Node>...</Node>
        .
        .
        .
    </Children>
</Node>
```

## Node

ノード情報のルート要素

Node要素の子要素のうち既にまとめているものは以下の通り

| XML | ウィンドウ名 | リンク |
| --- | --- | --- |
| `<CommonValue>` | 共通 | [common_values.md](./common_values.md) |
| `<LocationValues>` | 位置 | [location_values.md](./location_values.md) |
| `<RotationValues>` | 回転 | [rotation_values.md](./rotation_values.md) |
| `<ScalingValues>` | 拡大 | [scaling_values.md](./scaling_values.md) |
| `<RendererCommonValues>` | 描画共通 | [renderer_common_values.md](./renderer_common_values.md) |

### Name

ノード名

### Children

子ノード

- **省略条件**: 子ノードが0個
