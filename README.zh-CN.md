# repl

基于 `expr` 与 `ansi` 构建的纯 Lin 双模式可嵌入 REPL。

## 核心特性

- **持久化表达式求值**：支持 `let x = <expr>` 变量绑定跨轮保留；语法/运行时错误不会破坏已有变量环境。
- **多行续行配平**：`CheckInputComplete` 自动跟踪 `()`、`[]`、`{}`、引号转义与 `#`/`//` 注释，自动切换主提示符与续行提示符。
- **元命令**：`:help`、`:vars`、`:reset`、`:type <expr>`、`:time <expr>`、`:history`、`:load <path>`（防路径穿越）、`:lin <code>`、`:quit`/`:q`。
- **有界历史记录**：连续去重、`Prev()`/`Next()` 回退与 `SearchReverse(query)` 反向子串检索。
- **隔离 `:lin` 增量执行**：将历史定义与当前代码片写入独立临时模块，带超时调用本地 `lin run` 捕获 stdout/stderr 并强制清理临时目录。
- **无头可插拔 IO**：内置 `ReplIo` 与 `MockReplIo`，无需终端即可完成多轮端到端测试。
