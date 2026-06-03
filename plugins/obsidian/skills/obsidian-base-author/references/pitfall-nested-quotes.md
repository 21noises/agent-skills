# 错误：双引号公式未用单引号包

何时用本页：公式里有双引号字面量却报 YAML 语法错。

公式含双引号时，整体用单引号包，避免双引号里再套双引号。

```yaml
# 错：双引号里套双引号
formulas:
  label: "if(done, "Yes", "No")"
# 对：单引号包住双引号
formulas:
  label: 'if(done, "Yes", "No")'
```
