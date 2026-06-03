# 范例：阅读清单库

何时用本页：照着改一个阅读清单的卡片视图。

文件名 `阅读清单库.base`。筛选出带 `book` 或 `article` 标签且未弃读的，用卡片展示。

```yaml
filters:
  and:
    - or:
        - file.hasTag("book")
        - file.hasTag("article")
    - not:
        - 'status == "dropped"'
formulas:
  status_icon: 'if(status == "reading", "📖", if(status == "done", "✅", "📚"))'
  reading_time: 'if(pages, (pages * 2).toString() + " 分钟", "")'
properties:
  author:
    displayName: 作者
  formula.status_icon:
    displayName: ""
  formula.reading_time:
    displayName: "预计时长"
views:
  - type: cards
    name: "阅读清单库"
    order:
      - cover
      - file.name
      - author
      - formula.status_icon
      - formula.reading_time
```
