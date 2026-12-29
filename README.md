# repl

English | [简体中文](README.zh-CN.md)

Pure-Lin dual-mode embeddable REPL built on `expr` and `ansi`.

## Requirements

- Lin `>= 0.22.0-rc.1`

## Installation

```toml
[dependencies]
"lin-community/repl" = ">=0.1.2"
```

## Features

- **Persistent expression evaluator**: `let x = <expr>` bindings persist across turns; syntax/runtime errors never corrupt existing bindings.
- **Multi-line continuation**: `CheckInputComplete` balances `()`, `[]`, `{}`, quotes, escapes, and `#`/`//` comments, switching between `lin> ` and `... `.
- **Meta commands**: `:help`, `:vars`, `:reset`, `:type <expr>`, `:time <expr>`, `:history`, `:load <path>` (traversal-guarded), `:lin <code>`, `:quit`/`:q`.
- **Sans-IO `LineEditor` (`src/line_editor.lin`)**: interactive cursor editing, kill buffer (`Ctrl-K`/`Ctrl-U`/`Ctrl-W`), history navigation (`Up`/`Down`), `Ctrl-R` reverse incremental search, and Tab completion driven by `DecodeKeyBytes`, `KeyEvent`, `EditAction`, and `HandleKey`.
- **Tab `Completer` (`src/completer.lin`)**: `Completer` completes registered symbols and meta commands (`RegisterSymbol`, `RegisterSymbols`, `RemoveSymbol`, `RegisterMetaCommand`, `Complete`, `LongestCommonPrefix`). `ReplSession.BuildCompleter()` and `CompleteLine(line, cursor)` integrate live session bindings.
- **Persistent `:lin` session preamble (`src/lin_preamble.lin`)**: `LinPreamble` and `ClassifyLinSnippet` retain `import`, top-level `fun`/`struct`/`enum`/`trait`/`def`/`const`, and `let`/`var` bindings across `:lin` evaluations (`BuildSource`, `Commit`, `DefCount`, `Clear`).
- **Bounded history (`src/history.lin`)**: consecutive deduplication, `Prev()`/`Next()` cursor navigation, `SearchReverse(query)`, and `SearchReverseFrom(query, startIndex)`.
- **Isolated `:lin` runner**: writes accumulated definitions + snippet to an isolated temporary module, invokes local `lin run` with timeout while draining stdout/stderr concurrently (1 MiB cap to avoid >64 KiB pipe deadlocks), and always deletes the temp directory. On targets without threads (such as `wasm32-wasi`), `lin_runner_fallback.lin` is selected via target gating.
- **Pluggable headless IO**: `ReplIo` callbacks and `MockReplIo` for deterministic end-to-end testing without a TTY.

## Quick Start

```lin
import repl

fun Demo() {
	var io = repl.MockReplIo.New(["let x = 21", "x * 2", ":quit"])
	var s = repl.ReplSession.Default()
	s.Run(var io)
}
```

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms .`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Memory / Allocs (`0.1.1` -> `0.1.2`) |
| --- | --- | --- | --- | --- |
| `BenchHistorySearch1000` | `6.1 us` | `844.6 ns` | **7.22×** | `0 B / 0a` -> `0 B / 0a` |
| `BenchSessionEvalTurn` | `9.8 us` | `3.8 us` | **2.58×** | `11.8 KB / 20a` -> `3.1 KB / 11a` |
| `BenchCheckInputBalance` | `106.5 ns` | `78.7 ns` | **1.35×** | `0 B / 0a` -> `0 B / 0a` |

## License

Apache-2.0
