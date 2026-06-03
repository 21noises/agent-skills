# 视图与汇总

何时用本页：配置那唯一的 `views` 条目，或定义汇总。

锚点：视图字段 · 视图类型 · 视图示例 · 默认汇总公式 · 自定义汇总

## 视图字段

`views` 是一个列表，每个条目定义一个视图。本仓库约定只含一个条目。字段：

- `type`：视图类型，从内置与插件类型中选。
- `name`：显示名，可用于定义默认视图。本仓库约定它等于文件名主体。
- `filters`：与全局 `filters` 同语法，仅作用于本视图。本仓库约定不在此写，筛选统一放全局。
- `groupBy`：含 `property` 与 `direction`（`ASC` 或 `DESC`），按该属性的值把行分组。
- `sort`：给结果行排序的列表，每项含 `property` 与 `direction`（`ASC` 或 `DESC`），靠前的项优先级高。它与 `groupBy` 的分工是：`groupBy` 排的是组，`sort` 排的是行。要「最近 N 篇」「最高优先级在前」这类需求，靠 `sort` 加 `limit`，单有 `limit` 只是按默认顺序截断，拿不到想要的那批。
- `limit`：限制结果条数。配 `sort` 用，先排序再截断。
- `order`：要显示的属性顺序列表，决定表格的列与顺序，可含 `file.name`、note 属性、`formula.X`。
- `summaries`：把属性名映射到某个具名汇总，对该属性跨全部行做聚合。

视图还可存放维持状态或渲染所需的其他数据，插件作者应避开核心 Bases 已用的键。

## 视图类型

- `table`：行是文件，列是属性。
- `list`：带项目符号或编号的列表。
- `cards`：网格，可做含图片的画廊式视图。
- `map`：把文件作为图钉显示在交互式地图上。需要经纬度属性与 Maps 社区插件。

## 视图示例

```yaml
# 表格
views:
  - type: table
    name: "My Table"
    sort:
      - property: due_date
        direction: ASC
    order:
      - file.name
      - status
      - due_date
    summaries:
      price: Sum
      count: Average

# 卡片
views:
  - type: cards
    name: "Gallery"
    order:
      - file.name
      - cover_image
      - description

# 列表
views:
  - type: list
    name: "Simple List"
    order:
      - file.name
      - status

# 地图（需 Maps 社区插件与经纬度属性）
views:
  - type: map
    name: "Locations"
```

## 默认汇总公式

可在 `views` 条目的 `summaries` 里直接用这些名字。

| 名称 | 输入类型 | 说明 |
| --- | --- | --- |
| Average | Number | 全部数字的数学平均 |
| Min | Number | 最小数 |
| Max | Number | 最大数 |
| Sum | Number | 全部数字之和 |
| Range | Number | `Max` 减 `Min` |
| Median | Number | 数学中位数 |
| Stddev | Number | 标准差 |
| Earliest | Date | 最早日期 |
| Latest | Date | 最晚日期 |
| Range | Date | `Latest` 减 `Earliest` |
| Checked | Boolean | `true` 值的个数 |
| Unchecked | Boolean | `false` 值的个数 |
| Empty | Any | 空值个数 |
| Filled | Any | 非空值个数 |
| Unique | Any | 不重复值个数 |

## 自定义汇总

顶层 `summaries` 区块可定义自定义汇总公式。`values` 关键字是该属性在结果集全部笔记上的值列表，公式须返回单个值。

```yaml
summaries:
  customAverage: '(values.reduce(acc + value, 0) / values.length).round(3)'
```

此例的 `customAverage` 等同默认 `Average`，只是取整位数不同：`values.reduce(acc + value, 0)` 求和，除以 `values.length` 得平均，再 `round(3)` 取三位。`reduce` 与 `length` 都在 `functions-index.md` 的 List 一节。注意这个顶层 `summaries` 与 `views` 条目里把汇总赋给具体属性的 `summaries` 不是一回事。
