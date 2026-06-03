# 函数速查（签名表）

何时用本页：快速定位某个函数。每行是签名加一句话。要看参数语义、返回值、示例，去 `functions-detail.md` 同名小节。

除 Global 外，函数按操作值的类型分组：Any、Date、String、Number、List、File、Link、Object、Regexp。日期比较用日期算术，见 `type-system.md`。

## Global（无类型，直接调用）

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `date()` | `date(string): date` | 解析字符串为日期，格式 `YYYY-MM-DD HH:mm:ss` |
| `duration()` | `duration(string): duration` | 解析时长字符串 |
| `now()` | `now(): date` | 当前日期与时间 |
| `today()` | `today(): date` | 当前日期（时间 00:00:00） |
| `if()` | `if(condition, trueResult, falseResult?)` | 条件 |
| `min()` | `min(n1, n2, ...): number` | 最小数 |
| `max()` | `max(n1, n2, ...): number` | 最大数 |
| `number()` | `number(any): number` | 转数字 |
| `link()` | `link(path, display?): Link` | 造链接 |
| `list()` | `list(element): List` | 非列表则包成列表 |
| `file()` | `file(path): file` | 取 file 对象 |
| `image()` | `image(path): image` | 造可渲染图片 |
| `icon()` | `icon(name): icon` | 按名取 Lucide 图标 |
| `html()` | `html(string): html` | 渲染为 HTML |
| `escapeHTML()` | `escapeHTML(string): string` | 转义 HTML 字符 |
| `random()` | `random(): number` | 0 到 1 的随机数，视图加载时刷新 |

## Any 类型

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `isTruthy()` | `any.isTruthy(): boolean` | 强制转布尔 |
| `isType()` | `any.isType(type): boolean` | 判断类型 |
| `toString()` | `any.toString(): string` | 转字符串 |

## Date 类型

字段：`date.year`、`date.month`（1–12）、`date.day`、`date.hour`（0–23）、`date.minute`、`date.second`、`date.millisecond`。

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `date()` | `date.date(): date` | 去掉时间部分 |
| `format()` | `date.format(string): string` | 按 Moment.js 格式串格式化 |
| `time()` | `date.time(): string` | 取时间字符串 |
| `relative()` | `date.relative(): string` | 相对当前的可读时间 |
| `isEmpty()` | `date.isEmpty(): boolean` | 日期恒返回 false |

## String 类型

字段：`string.length`。

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `contains()` | `string.contains(value): boolean` | 含子串 |
| `containsAll()` | `string.containsAll(...values): boolean` | 含全部子串 |
| `containsAny()` | `string.containsAny(...values): boolean` | 含任一子串 |
| `startsWith()` | `string.startsWith(query): boolean` | 以 query 开头 |
| `endsWith()` | `string.endsWith(query): boolean` | 以 query 结尾 |
| `isEmpty()` | `string.isEmpty(): boolean` | 空或不存在 |
| `lower()` | `string.lower(): string` | 转小写 |
| `title()` | `string.title(): string` | 转标题大小写 |
| `trim()` | `string.trim(): string` | 去首尾空白 |
| `replace()` | `string.replace(pattern, replacement): string` | 替换，支持正则与 `$1` 捕获组 |
| `repeat()` | `string.repeat(count): string` | 重复 |
| `reverse()` | `string.reverse(): string` | 反转 |
| `slice()` | `string.slice(start, end?): string` | 取子串 |
| `split()` | `string.split(separator, n?): list` | 拆成列表 |

## Number 类型

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `abs()` | `number.abs(): number` | 绝对值 |
| `ceil()` | `number.ceil(): number` | 向上取整 |
| `floor()` | `number.floor(): number` | 向下取整 |
| `round()` | `number.round(digits?): number` | 取整到指定位数 |
| `toFixed()` | `number.toFixed(precision): string` | 定点字符串 |
| `isEmpty()` | `number.isEmpty(): boolean` | 不存在 |

## List 类型

字段：`list.length`。

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `contains()` | `list.contains(value): boolean` | 含元素 |
| `containsAll()` | `list.containsAll(...values): boolean` | 含全部元素 |
| `containsAny()` | `list.containsAny(...values): boolean` | 含任一元素 |
| `filter()` | `list.filter(expression): list` | 按条件过滤，用 `value`、`index` |
| `map()` | `list.map(expression): list` | 变换元素，用 `value`、`index` |
| `reduce()` | `list.reduce(expression, initial): any` | 归约，用 `value`、`index`、`acc` |
| `flat()` | `list.flat(): list` | 拍平嵌套列表 |
| `join()` | `list.join(separator): string` | 连成字符串 |
| `reverse()` | `list.reverse(): list` | 反转 |
| `slice()` | `list.slice(start, end?): list` | 取子列表 |
| `sort()` | `list.sort(): list` | 升序排序 |
| `unique()` | `list.unique(): list` | 去重 |
| `isEmpty()` | `list.isEmpty(): boolean` | 无元素 |

## File 类型

字段：`file.name`、`file.basename`、`file.path`、`file.folder`、`file.ext`、`file.size`、`file.properties`、`file.tags`、`file.links`、`file.ctime`、`file.mtime`。完整属性表见 `properties-and-this.md`。

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `asLink()` | `file.asLink(display?): Link` | 转链接 |
| `hasLink()` | `file.hasLink(otherFile): boolean` | 是否链向某文件 |
| `hasTag()` | `file.hasTag(...tags): boolean` | 是否含任一标签（含嵌套标签） |
| `hasProperty()` | `file.hasProperty(name): boolean` | 是否有某属性 |
| `inFolder()` | `file.inFolder(folder): boolean` | 是否在某文件夹或其子文件夹内 |

## Link 类型

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `asFile()` | `link.asFile(): file` | 取 file 对象 |
| `linksTo()` | `link.linksTo(file): boolean` | 是否链向某文件 |

## Object 类型

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `isEmpty()` | `object.isEmpty(): boolean` | 无属性 |
| `keys()` | `object.keys(): list` | 键列表 |
| `values()` | `object.values(): list` | 值列表 |

## Regexp 类型

| 函数 | 签名 | 说明 |
| --- | --- | --- |
| `matches()` | `regexp.matches(string): boolean` | 是否匹配 |
