# 位置

```xml
<Ring>
    <Outer_Fixed>
        <Location>
            <X>3</X>
            <Y>1</Y>
        </Location>
    </Outer_Fixed>
    <Inner_Fixed>
        ...
    </Inner_Fixed>
</Ring>
```

## Outer_Fixed/Inner_Fixed

**位置**タイプのルート要素

### Location

位置の値  
子要素が全て省略時に省略される

#### X/Y

各値  
以下の場合省略される

- Outer_Fixed: Xが2、Yが0
- Inner_Fixed: Xが1、Yが0
