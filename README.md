# repl

Pure-Lin dual-mode embeddable REPL built on `expr` and `ansi`.

## Features

- **Persistent expression evaluator**: `let x = <expr>` bindings persist across turns; syntax/runtime errors never corrupt existing bindings.
- **Multi-line continuation**: `CheckInputComplete` balances `()`, `[]`, `{}`, quotes, escapes, and `#`/`//` comments, switching between `lin> ` and `... `.
- **Meta commands**: `:help`, `:vars`, `:reset`, `:type <expr>`, `:time <expr>`, `:history`, `:load <path>` (traversal-guarded), `:lin <code>`, `:quit`/`:q`.
- **Bounded history**: consecutive deduplication, `Prev()`/`Next()` cursor navigation, and `SearchReverse(query)`.
- **Isolated `:lin` runner**: writes accumulated definitions + snippet to an isolated temporary module, invokes local `lin run` with timeout, captures stdout/stderr, and always deletes the temp directory.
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
