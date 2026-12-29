# repl

[English](README.md) | 简体中文

基于 `expr` 与 `ansi` 构建的纯 Lin 双模式可嵌入 REPL。

## 环境要求

- Lin `>= 0.22.0-rc.1`

## 安装

```toml
[dependencies]
"lin-community/repl" = ">=0.1.2"
```

## 核心特性

- **持久化表达式求值**：支持 `let x = <expr>` 变量绑定跨轮保留；语法/运行时错误不会破坏已有变量环境。
- **多行续行配平**：`CheckInputComplete` 自动跟踪 `()`、`[]`、`{}`、引号转义与 `#`/`//` 注释，自动切换主提示符与续行提示符。
- **元命令**：`:help`、`:vars`、`:reset`、`:type <expr>`、`:time <expr>`、`:history`、`:load <path>`（防路径穿越）、`:lin <code>`、`:quit`/`:q`。
- **Sans-IO `LineEditor`（`src/line_editor.lin`）**：纯状态机行编辑器，支持光标移动、剪切缓冲（`Ctrl-K`/`Ctrl-U`/`Ctrl-W`）、历史导航（`Up`/`Down`）、`Ctrl-R` 反向增量搜索与 Tab 补全（`DecodeKeyBytes`、`KeyEvent`、`EditAction`、`HandleKey`、`RenderPrompt`）。
- **Tab 补全器 `Completer`（`src/completer.lin`）**：补全已注册符号与元命令（`RegisterSymbol`、`RegisterSymbols`、`RemoveSymbol`、`RegisterMetaCommand`、`Complete`、`LongestCommonPrefix`），并通过 `ReplSession.BuildCompleter()` 与 `CompleteLine(line, cursor)` 实时接入会话绑定。
- **持久化 `:lin` 会话前导（`src/lin_preamble.lin`）**：`LinPreamble` 与 `ClassifyLinSnippet` 跨轮保留 `import`、顶层 `fun`/`struct`/`enum`/`trait`/`def`/`const` 定义以及 `let`/`var` 绑定（`BuildSource`、`Commit`、`DefCount`、`Clear`）。
- **有界历史记录（`src/history.lin`）**：连续去重、`Prev()`/`Next()` 回退、`SearchReverse(query)` 与 `SearchReverseFrom(query, startIndex)` 反向子串检索。
- **隔离 `:lin` 增量执行**：将历史定义与当前代码片写入独立临时模块，带超时调用本地 `lin run` 并并发排空 stdout/stderr（1 MiB 上限，防止 >64 KiB 管道死锁），执行后强制清理临时目录。在无线程目标（如 `wasm32-wasi`）下自动回退至 `lin_runner_fallback.lin`。
- **无头可插拔 IO**：内置 `ReplIo` 与 `MockReplIo`，无需终端即可完成多轮端到端测试。

## 快速开始

```lin
import repl

fun Demo() {
	var io = repl.MockReplIo.New(["let x = 21", "x * 2", ":quit"])
	var s = repl.ReplSession.Default()
	s.Run(var io)
}
```

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms .`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 内存 / 分配次数（`0.1.1` -> `0.1.2`） |
| --- | --- | --- | --- | --- |
| `BenchHistorySearch1000` | `6.1 us` | `844.6 ns` | **7.22×** | `0 B / 0a` -> `0 B / 0a` |
| `BenchSessionEvalTurn` | `9.8 us` | `3.8 us` | **2.58×** | `11.8 KB / 20a` -> `3.1 KB / 11a` |
| `BenchCheckInputBalance` | `106.5 ns` | `78.7 ns` | **1.35×** | `0 B / 0a` -> `0 B / 0a` |

## 许可证

Apache-2.0
