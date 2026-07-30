# CPP-compiler

A compiler front-end for a small subset of C++, written as a single Python file (`main.py`). It takes a C++ program and runs it through the classic pipeline — lexical analysis, LL(1) parsing and parse-tree construction — then renders the parse tree as a PNG with Graphviz and can answer queries against the tree (e.g. "where was variable `s` first declared?").

Built as compiler-design coursework.

## Pipeline

Everything lives in `main.py` and runs top to bottom:

1. **Static pre-checks** — regex-based checks before parsing: type-mismatched initializations/assignments (`int x = "hi"`, `string s = 5`) and missing semicolons, each reported as a `SyntaxError`.
2. **Tokenizer** — a single combined regex with named groups classifies the source into `RESERVEDWORD`, `identifier`, `number`, `string` and `SYMBOL` tokens; whitespace is skipped and any unknown character raises a `SyntaxError`.
3. **Token table** — tokens are tabulated and printed sorted by token class, then value.
4. **Grammar** — an LL(1) context-free grammar (`cfg_rules`) for the supported subset.
5. **FIRST / FOLLOW sets** — computed from the grammar and printed.
6. **LL(1) parse table** — built from FIRST/FOLLOW and printed.
7. **Non-recursive predictive parser** — the table-driven stack parser consumes the token stream and emits the leftmost derivation (or a syntax error).
8. **Parse tree** — rebuilt from the derivation and exported to `parse_tree.png` via Graphviz.
9. **Tree search** — `SearchInTree.find_declaration` walks the tree to reconstruct the first declaration of a variable (for the sample program: `s first declaration was: int s = 0;`).

## Supported C++ subset

From the token specification and grammar:

- `#include`, `using namespace std;`, `int main() { ... }` with optional `return <number>;`
- `int` / `float` declarations, with optional initialization and comma-separated lists (`int a = 1, b;`)
- Assignments and arithmetic with `+ - *`
- Comparisons `== != >= <=` (used as loop conditions)
- `while (...) { ... }` loops
- `cin >> x >> y;` input chains and `cout << "text" << x;` output chains
- Literals: integers and double-quoted strings

## Running

The input program is **hardcoded** as the `cpp_code` string near the top of `main.py` (a small sum-reading loop). Edit that string to compile something else.

```bash
pip install graphviz          # Python bindings
# also install the Graphviz system package so the `dot` executable is on PATH
python main.py
```

Notes:
- On Windows, run with UTF-8 output (`set PYTHONUTF8=1`) — the FIRST/FOLLOW sets contain `ε`, which the default console codepage can't print.
- The final PNG export needs the Graphviz `dot` binary; everything up to and including parsing works without it.

### Sample output (from the bundled program)

```text
tokens:
('RESERVEDWORD', '#include')
('RESERVEDWORD', 'using')
...
Parsing Output:
Start -> S N M
S -> #include S
S -> ε
N -> using namespace std ;
M -> int main ( ) { T V }
T -> Id T
Id -> int L
L -> identifier Assign Z
identifier -> x
...
Parse tree exported to parse_tree.png
s first declaration was: int s = 0;
```

### Example parse tree

![Parse tree](parse_tree.png)

## Files

- `main.py` — the whole compiler front-end (tokenizer → checks → FIRST/FOLLOW → parse table → predictive parser → parse tree → Graphviz export → tree queries)
- `test.py` — earlier standalone experiment with the same pipeline stages on a tiny snippet
- `parse_tree.png` — parse tree generated for the bundled sample program

## Related

See [CPPiler](https://github.com/soroush83faraz/CPPiler) — the modular, multi-file version of the same coursework.
