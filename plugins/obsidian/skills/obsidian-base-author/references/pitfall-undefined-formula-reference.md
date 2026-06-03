# 错误：引用了未定义的公式

何时用本页：`order` 或 `properties` 里的 `formula.X` 静默失效。

`order` 或 `properties` 里每个 `formula.X` 都要在 `formulas` 有对应定义，否则会静默失败。

```yaml
# 若 formulas 里没有 total，这里会失败
order:
  - formula.total
# 修：定义它
formulas:
  total: "price * quantity"
```
