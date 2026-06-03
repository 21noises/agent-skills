# 属性与 this

何时用本页：要弄清三类属性怎么引用、查 file 属性表、理解 `this` 在不同位置指向什么。

锚点：三类属性 · note 属性 · file 属性 · file 属性表 · this 语境

## 三类属性

bases 里有三种属性：

1. **note 属性**：存在 Markdown 文件的 frontmatter 里。
2. **file 属性**：对所有文件类型可用。
3. **formula 属性**：在 `.base` 文件自身定义。

引用方式按类型不同：

- note 属性：`note.price` 或 `note["price"]`。不写前缀时默认按 note 属性解析，所以 `author` 等同 `note.author`。
- file 属性：`file.size`、`file.ext`，也可直接引用 file 对象，例如 `file.hasLink()`。
- formula 属性：`formula.formatted_price`。

## note 属性

note 属性只对 Markdown 文件可用，存在每篇笔记的 YAML frontmatter 里。可用 `note.author` 或简写 `author` 访问。

## file 属性

file 属性指向当前被测试或求值的文件，对所有文件类型可用，包括附件。例如筛选 `file.ext == "md"` 对全部 Markdown 文件为真，其余为假。

## file 属性表

以下取自官方语法页（权威）。

| 属性                | 类型     | 说明                                                      |
| ----------------- | ------ | ------------------------------------------------------- |
| `file.backlinks`  | List   | 反向链接文件列表。性能较重，能反过来用 `file.links` 时优先用它。不随 vault 变化自动刷新。 |
| `file.ctime`      | Date   | 创建时间                                                    |
| `file.embeds`     | List   | 笔记中全部嵌入                                                 |
| `file.ext`        | String | 文件扩展名                                                   |
| `file.file`       | File   | File 对象，仅在特定函数中可用                                       |
| `file.folder`     | String | 文件所在文件夹路径                                               |
| `file.links`      | List   | 笔记中全部内部链接，含 frontmatter                                 |
| `file.mtime`      | Date   | 修改时间                                                    |
| `file.name`       | String | 文件名                                                     |
| `file.path`       | String | 文件路径                                                    |
| `file.properties` | Object | 文件全部属性。不随 vault 变化自动刷新。                                 |
| `file.size`       | Number | 文件大小                                                    |
| `file.tags`       | List   | 文件正文与 frontmatter 中全部标签                                 |

官方 Functions 页的 File type 字段表还列了 `file.basename`（去扩展名的文件名）。该表不含 `file.backlinks` 与 `file.embeds`，这两个只见于上面的语法页属性表。kepano 的 skill 把 backlinks、embeds 也算进 file 属性，与官方 Functions 字段表不一致，以官方语法页为准并记住其性能与刷新限制。

## this 语境

用 `this` 对象访问文件属性，它指向什么取决于 base 显示在哪里：

- 在主内容区打开时，`this` 指向 base 文件自身。例如 `this.file.folder` 返回 base 所在文件夹路径。
- 嵌入在别的文件里时，`this` 指向嵌入它的那个文件（含 base 的笔记或 Canvas），不是 base 自身。例如 `this.file.name` 返回嵌入文件的名字。
- 在侧边栏时，`this` 指向主内容区的当前活动文件，可据此做与当前文件相关的查询。例如 `file.hasLink(this.file)` 可复刻反向链接面板。
