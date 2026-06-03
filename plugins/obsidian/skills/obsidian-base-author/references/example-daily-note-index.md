# 范例：日记索引

何时用本页：照着改一个日记的表格索引视图。

文件名 `日记索引.base`。筛选出 Daily Notes 文件夹下文件名形如日期的笔记，按修改时间列出近 30 篇。

```yaml
filters:
  and:
    - file.inFolder("Daily Notes")
    - '/^\d{4}-\d{2}-\d{2}$/.matches(file.basename)'
formulas:
  word_estimate: '(file.size / 5).round(0)'
  day_of_week: 'date(file.basename).format("dddd")'
properties:
  formula.day_of_week:
    displayName: "星期"
  formula.word_estimate:
    displayName: "约字数"
views:
  - type: table
    name: "日记索引"
    sort:
      - property: file.mtime
        direction: DESC
    limit: 30
    order:
      - file.name
      - formula.day_of_week
      - formula.word_estimate
      - file.mtime
```
