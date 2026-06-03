# 类型系统与日期算术

何时用本页：处理类型相关问题，尤其是日期算术和两个日期相减得毫秒数后的单位换算与取整。

锚点：基本类型 · 日期与时长 · 日期算术 · 日期相减得毫秒数 · 对象与列表 · 文件与链接

bases 有一套类型系统，筛选与公式据此把函数应用到属性上。公式在 YAML 里总是字符串，实际输出类型由底层数据与所用函数的返回值决定。

## 基本类型

字符串、数字、布尔是无需函数即可构造的基本值：

- 字符串用单引号或双引号包裹，例如 `"message"`。
- 数字写成数位，可加括号增强可读，例如 `1` 或 `(2.5)`。
- 布尔写成 `true` 或 `false`，不加引号。

## 日期与时长

- 用 `date` 函数构造日期，例如 `date("2025-01-01 12:00:00")`。`date` 字符串格式为 `YYYY-MM-DD HH:mm:ss`。
- 用加减一个时长来修改日期，例如 `now() + "1 hour"` 或 `today() + "7d"`。
- 用比较运算符（`>`、`<`）和算术运算符比较日期，例如 `(now() + "1d") - now()` 返回 `86400000` 毫秒。
- 用字段提取日期片段（`now().hour`），或用便捷函数（`now().time()`）。
- `today()` 取当前日期（时间为 00:00:00），`now()` 取当前日期加时间。

## 日期算术

日期可加减时长来偏移。时长单位接受多种写法：

| 单位 | 含义 |
| --- | --- |
| `y`、`year`、`years` | 年 |
| `M`、`month`、`months` | 月 |
| `d`、`day`、`days` | 日 |
| `w`、`week`、`weeks` | 周 |
| `h`、`hour`、`hours` | 时 |
| `m`、`minute`、`minutes` | 分 |
| `s`、`second`、`seconds` | 秒 |

用 `+` 或 `-` 配时长字符串，例如 `date + "1M"` 加一个月，`date - "2h"` 减两小时。

- `now() + "1 day"` 返回执行时刻起整 24 小时后的时间。
- `file.mtime > now() - "1 week"` 当文件在最近一周内修改过时返回真。
- `date("2024-12-01") + "1M" + "4h" + "3m"` 返回 `2025-01-01 04:03:00`。
- 两个日期相减得到二者的毫秒差，例如 `now() - file.ctime`。
- 取带时间日期的日期部分用 `datetime.date()`。
- 格式化日期用 `format()`，例如 `datetime.format("YYYY-MM-DD")`。
- 对时长做带标量的算术时，时长必须在左侧，例如 `duration('5h') * 2` 而非 `2 * duration('5h')`。复杂时长算术如 `now() + (duration('1d') * 2)`。

## 日期相减得毫秒数

两个日期相减得到的是毫秒数（一个 number），不是带 `.days`、`.hours` 字段的对象。bases 没有 Duration 类型，任何值都不暴露 `.days`、`.hours`、`.minutes`、`.seconds` 这类访问器。要换算成更大的单位，除以对应的毫秒常量：天除 `86400000`，小时除 `3600000`，周除 `604800000`。

相减结果就是数字，可直接用 `.round()`、`.floor()`、`.ceil()`。

```yaml
# 正确：算两个日期间的天数（除以一天的毫秒数）
"(date(due_date) - today()) / 86400000"               # 天数，带小数
"(now() - file.ctime) / 86400000"                     # 创建至今的天数

# 正确：再取整
"((date(due_date) - today()) / 86400000).round(0)"    # 取整后的天数
"((now() - file.ctime) / 3600000).round(0)"           # 取整后的小时数

# 错误：bases 没有 .days 字段，下面这行算不出来
# "(date(due_date) - today()).days"
```

属性可能在某些笔记上不存在，相减前用 `if()` 做空值保护：

```yaml
# 错误：due_date 为空时崩
"(date(due_date) - today()) / 86400000"
# 正确：用 if() 守卫
'if(due_date, ((date(due_date) - today()) / 86400000).round(0), "")'
```

## 对象与列表

- 用 `list()` 把单个元素变成列表，对那些跨笔记时而是列表时而是单值的属性尤其有用。
- 用方括号加 0 起始的下标访问列表元素，例如 `property[0]` 返回第一个。
- 用方括号加名字或点号访问对象元素，例如 `property.subprop` 或 `property["subprop"]`。

## 文件与链接

frontmatter 属性里的 Wikilink 会自动识别为 Link 对象，在视图里渲染成可点链接。

- 用全局 `link` 函数构造链接，例如 `link("filename")` 或 `link("https://obsidian.md")`。
- 可从任意字符串造链接，例如 `link(file.ctime.date().toString())`。
- 第二个参数设显示文本，可传字符串或图标，例如 `link("filename", "display")` 或 `link("filename", icon("plus"))`。
- File 对象可用 `file.asLink()` 转成链接，可带显示文本。
- 链接可用 `==`、`!=` 比较：指向同一文件即相等；文件查不到时按链接文本是否完全一致判断。
- 链接可与 `file` 或 `this` 这样的文件比较，链接解析到该文件即相等，例如 `author == this`。
- 链接可参与列表的 contains，例如 `authors.contains(this)`。
