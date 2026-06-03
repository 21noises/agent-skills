# 错误：缺空值保护

何时用本页：某些笔记上属性为空导致公式崩。

属性可能在某些笔记上不存在，用 `if()` 守卫。

```yaml
# 错：due_date 为空时崩
"(date(due_date) - today()) / 86400000"
# 对
'if(due_date, ((date(due_date) - today()) / 86400000).round(0), "")'
```
