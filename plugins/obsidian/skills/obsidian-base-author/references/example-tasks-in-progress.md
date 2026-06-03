# 范例：进行中任务

何时用本页：照着改一个进行中任务的表格视图。

文件名 `进行中任务.base`。筛选出带 `task` 标签的 Markdown 文件中尚未完成的，按状态分组，显示优先级与到期天数。

```yaml
filters:
  and:
    - file.hasTag("task")
    - 'file.ext == "md"'
    - 'status != "done"'
formulas:
  days_until_due: 'if(due, ((date(due) - today()) / 86400000).round(0), "")'
  priority_label: 'if(priority == 1, "🔴 高", if(priority == 2, "🟡 中", "🟢 低"))'
properties:
  status:
    displayName: 状态
  formula.days_until_due:
    displayName: "剩余天数"
  formula.priority_label:
    displayName: 优先级
views:
  - type: table
    name: "进行中任务"
    groupBy:
      property: status
      direction: ASC
    order:
      - file.name
      - status
      - formula.priority_label
      - due
      - formula.days_until_due
    summaries:
      formula.days_until_due: Average
```

需要一个「已完成」视图，就再建一个文件 `已完成任务.base`，筛选改成 `status == "done"`，不要塞进同一个文件。
