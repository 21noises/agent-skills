# 筛选与运算符

何时用本页：要写或读懂 `filters`，查 `and`/`or`/`not` 结构、单条筛选语句的形态，以及算术、比较、布尔运算符。

锚点：筛选结构 · 全局与视图级 · 筛选语句 · 嵌套示例 · 算术运算符 · 比较运算符 · 布尔运算符

筛选与公式的语法和可用函数完全相同。

## 筛选结构

`filters` 要么是一条筛选语句字符串，要么是一个递归的筛选对象。筛选对象含 `and`、`or`、`not` 之一，其值是一组筛选对象或筛选语句字符串的异构列表。

```yaml
# 单条筛选
filters: 'status == "done"'

# and：全部条件为真
filters:
  and:
    - 'status == "done"'
    - 'priority > 3'

# or：任一条件为真
filters:
  or:
    - 'file.hasTag("book")'
    - 'file.hasTag("article")'

# not：排除命中项
filters:
  not:
    - 'file.hasTag("archived")'
```

## 全局与视图级

有两处可写筛选：顶层 `filters`（作用于 base 的全部视图），和 `views` 条目内的 `filters`（只作用于该视图）。两者功能等价，为某视图求值时按 `AND` 拼接。

本仓库约定一个文件只有一个视图，所以筛选统一写在全局 `filters`，不在 `views` 条目里再写。

## 筛选语句

一条筛选语句是一行对某文件求值为真或假的表达式，可以是：

- 用标准运算符做的基本比较，例如 `status != "done"`、`formula.ppu > 5`。
- 一个函数调用，例如 `file.hasTag("book")`、`file.inFolder("Required Reading")`。内置函数见 `functions-index.md`，插件可加更多。

## 嵌套示例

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
```

注意 `file.hasTag` 连带命中嵌套标签（命中 `#tag1` 时也命中 `#tag1/a`），`file.inFolder` 连带命中子文件夹。这点常导致筛选比预期宽，排错时优先怀疑。详见 `properties-and-this.md` 与 `functions-detail.md`。

## 算术运算符

对数字做算术，例如 `radius * (2 * 3.14)`。

| 运算符 | 含义 |
| --- | --- |
| `+` | 加 |
| `-` | 减 |
| `*` | 乘 |
| `/` | 除 |
| `%` | 取模 |
| `( )` | 括号 |

## 比较运算符

可比较数字或日期。等于与不等于可用于任意类型的值，不限于数字和日期。

| 运算符 | 含义 |
| --- | --- |
| `==` | 等于 |
| `!=` | 不等于 |
| `>` | 大于 |
| `<` | 小于 |
| `>=` | 大于等于 |
| `<=` | 小于等于 |

## 布尔运算符

组合或取反逻辑值，得到真或假。

| 运算符 | 含义 |
| --- | --- |
| `!` | 逻辑非 |
| `&&` | 逻辑与 |
| `\|\|` | 逻辑或 |
