# 函数详情

何时用本页：`functions-index.md` 的签名不够，需要某函数的参数语义、返回值与示例。分组与 index 一致。Bases 函数遵循 JavaScript 行为。

## Global

### `escapeHTML()` — `escapeHTML(html: string): string`
转义字符串中的特殊字符，使其可安全嵌入 HTML。

### `date()` — `date(date: string): date`
解析字符串返回日期对象。字符串格式 `YYYY-MM-DD HH:mm:ss`。

### `duration()` — `duration(value: string): duration`
把字符串解析为时长，`value` 格式见 `type-system.md` 的日期算术。日期算术里不必显式解析（如 `now() + '1d'`），但对时长做算术时需要（如 `now() + (duration('1d') * 2)`）。对时长做带标量的算术时，时长必须在左侧，例如 `duration('5h') * 2` 而非 `2 * duration('5h')`。

### `file()` — `file(path: string | file | url): file`
返回给定文件或路径的 file 对象。例：`file(link("[[filename]]"))` 或 `file("path to file")`。

### `html()` — `html(html: string): html`
把字符串转成会渲染为 HTML 的代码片段。

### `if()` — `if(condition: any, trueResult: any, falseResult?: any): any`
`condition` 为要求值的表达式；`trueResult` 为真时输出；`falseResult` 为假时输出，省略则默认 `null`。`condition` 为真或真值时返回 `trueResult`，否则返回 `falseResult`。例：`if(isModified, "Modified", "Unmodified")`。

### `image()` — `image(path: string | file | url): image`
返回在视图中渲染该图片的 image 对象。例：`image(image-property)` 或 `image("https://obsidian.md/images/obsidian-logo-gradient.svg")`。

### `icon()` — `icon(name: string): icon`
返回会渲染为图标的值，名字须匹配受支持的 Lucide 图标。例：`icon("arrow-right")`。

### `link()` — `link(path: string | file, display?: value): Link`
解析字符串 `path` 返回渲染为链接的 Link 对象。可选 `display` 设链接显示文本。

### `list()` — `list(element: any): List`
若 `element` 已是列表则原样返回，否则包成单元素列表。当某属性跨 vault 时而是字符串时而是列表时用它。例：`list("value")` 返回 `["value"]`。

### `max()` — `max(value1: number, value2: number...): number`
返回所有给定数字中的最大值。

### `min()` — `min(value1: number, value2: number...): number`
返回所有给定数字中的最小值。

### `now()` — `now(): date`
返回当前时刻的日期对象。

### `number()` — `number(input: any): number`
尝试把值返回为数字。日期返回为 Unix 纪元起的毫秒数；布尔返回 `1` 或 `0`；字符串解析为数字，非法则报错。例：`number("3.4")` 返回 `3.4`。

### `today()` — `today(): date`
返回当前日期的日期对象，时间部分设为午夜。

### `random()` — `random(): number`
返回 0 到 1 之间的随机数。视图加载时刷新，在视图间切换会改变这个随机数。

## Any 类型

### `isTruthy()` — `any.isTruthy(): boolean`
返回强制转为布尔的值。例：`1.isTruthy()` 返回 `true`。

### `isType()` — `any.isType(type: string): boolean`
值为给定类型时返回真。例：`"example".isType("string")` 与 `true.isType("boolean")` 都返回真。

### `toString()` — `any.toString(): string`
返回任意值的字符串表示。例：`123.toString()` 返回 `"123"`。

## Date 类型

字段：`date.year`、`date.month`（1–12）、`date.day`、`date.hour`（0–23）、`date.minute`（0–59）、`date.second`（0–59）、`date.millisecond`（0–999）。

### `date()` — `date.date(): date`
返回去掉时间的日期对象。例：`now().date().format("YYYY-MM-DD HH:mm:ss")` 返回如 "2025-12-31 00:00:00"。

### `format()` — `date.format(format: string): string`
`format` 为格式串（如 `"YYYY-MM-DD"`）。按 Moment.js 格式串返回格式化日期。例：`date.format("YYYY-MM-DD")` 返回 `"2025-05-27"`。

### `time()` — `date.time(): string`
返回时间部分字符串。例：`now().time()` 返回如 "23:59:59"。

### `relative()` — `date.relative(): string`
返回相对当前时刻的可读比较。例：`file.mtime.relative()` 返回如 `3 days ago`。

### `isEmpty()` — `date.isEmpty(): boolean`
返回 false。

## String 类型

字段：`string.length`（字符数）。

### `contains()` — `string.contains(value: string): boolean`
`value` 为要找的子串，含则返回真。例：`"hello".contains("ell")` 返回 `true`。

### `containsAll()` — `string.containsAll(...values: string): boolean`
含全部 `values` 子串时返回真。例：`"hello".containsAll("h", "e")` 返回 `true`。

### `containsAny()` — `string.containsAny(...values: string): boolean`
含至少一个 `values` 子串时返回真。例：`"hello".containsAny("x", "y", "e")` 返回 `true`。

### `endsWith()` — `string.endsWith(query: string): boolean`
以 `query` 结尾时返回真。例：`"hello".endsWith("lo")` 返回 `true`。

### `isEmpty()` — `string.isEmpty(): boolean`
无字符或不存在时返回真。例：`"Hello world".isEmpty()` 返回 `false`；`"".isEmpty()` 返回 `true`。

### `lower()` — `string.lower(): string`
返回转小写后的字符串。

### `replace()` — `string.replace(pattern: string | Regexp, replacement: string): string`
`pattern` 为要找的值，`replacement` 为替换值。`pattern` 为 Regexp 时可在 `replacement` 用 `$1`、`$2` 引用捕获组。`pattern` 为字符串时替换全部出现；为 Regexp 时由 `g` 标志决定替换首个还是全部。例：`"a:b:c:d".replace(/:/, "-")` 返回 `"a-b:c:d"`，`"a:b:c:d".replace(/:/g, "-")` 返回 `"a-b-c-d"`。捕获组例：`"John Smith".replace(/(\w+) (\w+)/, "$2, $1")` 返回 `"Smith, John"`。

### `repeat()` — `string.repeat(count: number): string`
`count` 为重复次数。例：`"123".repeat(2)` 返回 `"123123"`。

### `reverse()` — `string.reverse(): string`
反转字符串。例：`"hello".reverse()` 返回 `"olleh"`。

### `slice()` — `string.slice(start: number, end?: number): string`
`start` 含、`end` 不含。例：`"hello".slice(1, 4)` 返回 `"ell"`。省略 `end` 则切到末尾。

### `split()` — `string.split(separator: string | Regexp, n?: number): list`
`separator` 为分隔符，`n` 可选，给定则结果取前 `n` 个。例：`"a,b,c,d".split(",", 3)` 或 `"a,b,c,d".split(/,/, 3)` 返回 `["a", "b", "c"]`。

### `startsWith()` — `string.startsWith(query: string): boolean`
以 `query` 开头时返回真。例：`"hello".startsWith("he")` 返回 `true`。

### `title()` — `string.title(): string`
转标题大小写（每词首字母大写）。例：`"hello world".title()` 返回 `"Hello World"`。

### `trim()` — `string.trim(): string`
去掉两端空白。例：`"  hi  ".trim()` 返回 `"hi"`。

## Number 类型

### `abs()` — `number.abs(): number`
绝对值。例：`(-5).abs()` 返回 `5`。

### `ceil()` — `number.ceil(): number`
向上取整。例：`(2.1).ceil()` 返回 `3`。

### `floor()` — `number.floor(): number`
向下取整。例：`(2.9).floor()` 返回 `2`。

### `isEmpty()` — `number.isEmpty(): boolean`
数字不存在时返回真。例：`5.isEmpty()` 返回 `false`。

### `round()` — `number.round(digits?: number): number`
取整到最近整数，可选 `digits` 取到指定小数位。例：`(2.5).round()` 返回 `3`，`(2.3333).round(2)` 返回 `2.33`。

### `toFixed()` — `number.toFixed(precision: number): string`
`precision` 为小数位数，返回定点表示字符串。例：`(3.14159).toFixed(2)` 返回 `"3.14"`。

## List 类型

字段：`list.length`（元素个数）。

### `contains()` — `list.contains(value: any): boolean`
含 `value` 时返回真。例：`[1,2,3].contains(2)` 返回 `true`。

### `containsAll()` — `list.containsAll(...values: any): boolean`
含全部 `values` 时返回真。例：`[1,2,3].containsAll(2,3)` 返回 `true`。

### `containsAny()` — `list.containsAny(...values: any): boolean`
含至少一个 `values` 时返回真。例：`[1,2,3].containsAny(3,4)` 返回 `true`。

### `filter()` — `list.filter(value: Boolean): list`
保留表达式为真的元素。`value` 为元素值，`index` 为当前下标。例：`[1,2,3,4].filter(value > 2)` 返回 `[3,4]`。

### `flat()` — `list.flat(): list`
把嵌套列表拍平成单层。例：`[1,[2,3]].flat()` 返回 `[1,2,3]`。

### `isEmpty()` — `list.isEmpty(): boolean`
无元素时返回真。例：`[1,2,3].isEmpty()` 返回 `false`。

### `join()` — `list.join(separator: string): string`
用 `separator` 连接全部元素成字符串。例：`[1,2,3].join(",")` 返回 `"1,2,3"`。

### `map()` — `list.map(value: Any): list`
用表达式变换每个元素。`value` 为元素值，`index` 为当前下标。例：`[1,2,3,4].map(value + 1)` 返回 `[2,3,4,5]`。

### `reduce()` — `list.reduce(expression: Any, acc: Any): Any`
对每个元素跑表达式归约成单值，表达式须返回 `acc` 的下一个值。`value` 为当前元素，`index` 为下标，`acc` 为累计值。求和例：`[1,2,3].reduce(acc + value, 0)` 返回 `6`。求最大例：`values.filter(value.isType("number")).reduce(if(acc == null || value > acc, value, acc), null)` 返回最大数，无则 `null`。

### `reverse()` — `list.reverse(): list`
就地反转。例：`[1,2,3].reverse()` 返回 `[3,2,1]`。

### `slice()` — `list.slice(start: number, end?: number): list`
`start` 含、`end` 不含，返回列表片段的浅拷贝。例：`[1,2,3,4].slice(1,3)` 返回 `[2,3]`。省略 `end` 则切到末尾。

### `sort()` — `list.sort(): list`
从小到大排序。例：`[3, 1, 2].sort()` 返回 `[1, 2, 3]`；`["c", "a", "b"].sort()` 返回 `["a", "b", "c"]`。

### `unique()` — `list.unique(): list`
去重。例：`[1,2,2,3].unique()` 返回 `[1,2,3]`。

## Link 类型

链接可由文件（`file.asLink()`）或路径（`link("path")`）创建。

### `asFile()` — `link.asFile(): file`
链接指向有效本地文件时返回 file 对象。例：`link("[[filename]]").asFile()`。

### `linksTo()` — `link.linksTo(file): boolean`
`link` 代表的文件链向 `file` 时返回真。

## File 类型

字段见 `properties-and-this.md`。

### `asLink()` — `file.asLink(display?: string): Link`
`display` 为可选显示文本，返回可用链接的 Link 对象。例：`file.asLink()`。

### `hasLink()` — `file.hasLink(otherFile: file | string): boolean`
`file` 链向 `otherFile` 时返回真。例：`file.hasLink(otherFile)`。

### `hasProperty()` — `file.hasProperty(name: string): boolean`
文件有给定属性时返回真。

### `hasTag()` — `file.hasTag(...values: string): boolean`
文件含 `values` 中任一标签时返回真。例：`file.hasTag("tag1", "tag2")` 在文件有 `#tag1` 或 `#tag2` 时返回真，也含嵌套标签如 `#tag1/a`、`#tag2/b`。

### `inFolder()` — `file.inFolder(folder: string): boolean`
文件在指定文件夹或其子文件夹内时返回真。例：`file.inFolder("notes")` 返回 `true`。

## Object 类型

### `isEmpty()` — `object.isEmpty(): boolean`
对象无自有属性时返回真。例：`{}.isEmpty()` 返回 `true`。

### `keys()` — `object.keys(): list`
返回对象键的列表。

### `values()` — `object.values(): list`
返回对象值的列表。

## Regexp 类型

### `matches()` — `regexp.matches(value: string): boolean`
正则匹配 `value` 时返回真。例：`/abc/.matches("abcde")` 返回 `true`。
