# .base 文件结构

何时用本页：要看懂 `.base` 的整体 YAML 形状、五个顶层区块各管什么、以及本仓库的单视图与命名约定。

锚点：本仓库约定 · 顶层区块 · 完整示例 · 各区块速览

## 顶层区块

一份 base 有五个可选的顶层区块：

- `filters`：圈定哪些文件进入这个 base。
- `formulas`：定义可在视图中显示的计算属性。
- `properties`：为属性配置显示名等。
- `summaries`：定义自定义汇总公式。
- `views`：定义如何呈现数据。本仓库约定此列表只含一个条目。

## 完整示例

官方语法页给出的多视图示例（仅作结构参考，本仓库实际只写单视图）：

```yaml
filters:
  or:
    - file.hasTag("tag")
    - and:
        - file.hasTag("book")
        - file.hasLink("Textbook")
    - not:
        - file.hasTag("book")
        - file.inFolder("Required Reading")
formulas:
  formatted_price: 'if(price, price.toFixed(2) + " dollars")'
  ppu: "(price / age).toFixed(2)"
properties:
  status:
    displayName: Status
  formula.formatted_price:
    displayName: "Price"
  file.ext:
    displayName: Extension
summaries:
  customAverage: '(values.reduce(acc + value, 0) / values.length).round(3)'
views:
  - type: table
    name: "My table"
    limit: 10
    groupBy:
      property: note.age
      direction: DESC
    filters:
      and:
        - 'status != "done"'
        - or:
            - "formula.ppu > 5"
            - "price > 2.1"
    order:
      - file.name
      - file.ext
      - note.age
      - formula.ppu
      - formula.formatted_price
    summaries:
      formula.ppu: Average
```

符合本仓库约定的单视图写法（筛选放全局，文件存为 `My table.base`）：

```yaml
filters:
  and:
    - 'status != "done"'
formulas:
  ppu: "(price / age).toFixed(2)"
views:
  - type: table
    name: "My table"
    order:
      - file.name
      - note.age
      - formula.ppu
```

## 各区块速览

- `filters`：单条筛选语句字符串，或递归的筛选对象（`and`/`or`/`not`）。详见 `filters-and-operators.md`。
- `formulas`：键是公式名，值是表达式字符串。公式可引用其他公式，但不得成环。公式在 YAML 里总是字符串，实际输出类型由底层数据与所用函数的返回值决定。详见 `type-system.md`、`functions-index.md`。
- `properties`：键是属性名（如 `status`、`formula.formatted_price`、`file.ext`），值含 `displayName`。显示名不用于筛选或公式。
- `summaries`：键是自定义汇总名，值是基于 `values` 列表的表达式，须返回单个值。与 `views` 条目里把汇总赋给具体属性的 `summaries` 不是一回事。详见 `views-and-summaries.md`。
- `views`：本仓库约定只含一个条目，字段见 `views-and-summaries.md`。
