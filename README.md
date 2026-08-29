# FXN

**FXN** is a small, statically-typed-where-you-ask-for-it scripting
language: Python-like readability, C-like control flow, closures, classes,
optional (`T?`) types with compile-time null-safety checking, and a
built-in REPL — distributed as a single command-line tool, `fxn`.

```fxn
fn greet(name: string) -> void {
    print("Hello, {name}!");
}

class Counter {
    let value: int;
    fn init() { self.value = 0; }
    fn inc() { self.value = self.value + 1; }
    fn get() -> int { return self.value; }
}

greet("World");

let counter = Counter();
counter.inc();
counter.inc();
print(counter.get()); // 2
```

FXN's compiler and runtime are implemented in **C++20**. The tool you
install is a native Windows executable — no separate runtime to install,
no Node/Python/JVM dependency.

## Install

Download the latest installer from the
[Releases page](../../releases/latest): **`fxn-setup.exe`**.

Running it will:

- Install `fxn.exe` and (optionally) add it to your `PATH`, so `fxn` works
  from any terminal.
- Associate `.fxn` files with the FXN icon in File Explorer, with a
  right-click **Run with FXN** option.
- Install the FXN VS Code extension automatically, if VS Code is detected
  on your machine (syntax highlighting + a distinct file icon for `.fxn`
  files — see [Editor support](#editor-support) below for exactly what
  that does and doesn't cover automatically).

Every step above is an opt-in checkbox in the installer; nothing is forced.

## Quick start

```powershell
# Write a program
@'
let name = "FXN";
print("Hello, {name}!");
'@ | Out-File -Encoding utf8 hello.fxn

# Run it
fxn run hello.fxn

# Or start the interactive REPL
fxn repl
```

## CLI reference

| Command | What it does |
|---|---|
| `fxn run <file.fxn>` | Runs a program: lexes, parses, type-checks, then executes it. |
| `fxn repl` | Interactive session — variables, functions, and classes defined on one line stay available on later lines. |
| `fxn lex <file.fxn>` | Prints the raw token stream (for debugging). |
| `fxn build <file.fxn>` | Compiles a `.fxn` program into a standalone `.exe`. Requires a C++ toolchain (`g++`, or `$CXX`) to be present on the machine running the command. |

Every error — a typo, a type mismatch, a runtime problem — is reported as
`file:line:column`, a caret under the exact spot, and a plain-English
message.

## Language guide

The full syntax reference, one section per feature with a runnable
example, lives in **[`fxn_syntax.txt`](fxn_syntax.txt)**. It covers:

variables and type inference, explicit types (`int`/`float`/`double`/
`bool`/`string`) and optional types (`T?`), string interpolation, arrays
(including typed arrays like `int[]`, checked at compile time), operators,
`if`/`else`, `while`, C-style and range `for` loops, `for-in` over arrays
and strings, `match`, functions (top-level functions are hoisted),
lambdas and closures, classes with fields/constructors/methods,
cooperative `async`/`await`, primitive casts, `input()`, and a module
system (`import`, `from ... import`, including same-project files).

It also lists, plainly, exactly which features are runnable today versus
still planned — no aspirational syntax presented as if it already works.

## Editor support

The FXN VS Code extension provides:

- Syntax highlighting for `.fxn` files.
- A distinct FXN icon in Quick Open, breadcrumbs, and editor tabs.
- Optional: an "FXN Cyberpunk" color theme and an "FXN File Icons" file
  icon theme, both selectable from VS Code's theme pickers once installed.

**On the Explorer sidebar icon specifically:** VS Code's file-icon system
is all-or-nothing per theme — no extension (this one included) can inject
a single icon into whatever icon theme you already use. Syntax
highlighting and the tab/breadcrumb icon work automatically the moment the
extension is installed; the Explorer-tree icon specifically requires
manually switching to "FXN File Icons" in `Preferences: File Icon Theme`,
which will show the FXN logo for `.fxn` files but a blank icon for
everything else while it's active. This is a VS Code platform limitation,
not something specific to this extension.

## Code of Conduct

See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## License / usage

FXN is proprietary software. The compiled `fxn.exe` and VS Code extension
are made available for use via the installer above; the source is not
public.
