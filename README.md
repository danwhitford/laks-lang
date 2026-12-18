# laks

A small programming language written from scratch in Go. Source code goes
through a hand-written tokeniser and a recursive-descent parser, is compiled to
a compact bytecode, and runs on a stack-based virtual machine. No parser
generators, no dependencies beyond the standard library (plus `go-cmp` in
tests).

It's a learning project and deliberately small: the aim is a clean,
well-tested pipeline that new features can be added to one stage at a time.

```
print "Hello, world!";
print 2 + 3 * 4;
print "foo" + "bar" == "foobar";
```

```
Hello, world!
14
true
```

## Running it

Needs Go 1.24 or later.

```sh
git clone https://github.com/danwhitford/laks-lang.git
cd laks-lang
go build -o laks ./cmd

./laks programs/strings.lak     # run a file
echo 'print 6 * 7;' | ./laks    # or read from stdin
```

Run the tests with `go test ./...`.

## The language today

- **Statements** end with `;`. `print <expr>;` writes a value on its own line.
- **Values:** 64-bit integers, booleans (`true`, `false`) and double-quoted
  strings.
- **Operators**, from lowest to highest precedence, all left-associative:
  - `==` compares two values of the same type (integers, booleans or strings)
  - `+` and `-`: `+` adds integers or concatenates strings
  - `*` and `/`: integer multiplication and division
- **Comments** start with `#` and run to the end of the line.

Not there yet: variables, parentheses, unary minus, control flow and functions.

## How it works

```
source ──▶ tokeniser ──▶ parser ──▶ compiler ──▶ VM ──▶ output
          []Token       []Statement  []byte
```

| Stage | File | What it does |
| --- | --- | --- |
| Tokeniser | `tokeniser.go` | Turns bytes into tokens: integers, strings, keywords, operators, `;`. Skips whitespace and comments. |
| Parser | `parser.go` | Recursive descent, one function per precedence level, building print statements, binary expressions and literals. |
| Compiler | `compiler.go` | Walks the tree and emits bytecode: operands first, then the operator (postfix order). |
| VM | `binterp.go` | A loop over the bytecode with a value stack: `PUSH` puts a value on the stack, operators pop two values and push the result, `PRINT` pops and writes. |

`run_utils.go` wires the stages together (`RunBytes`), and `cmd/laks.go` is
the command-line entry point.

### Bytecode

Each instruction is a one-byte opcode (`PUSH`, `ADD`, `MINUS`, `MULT`, `DIV`,
`EQ`, `PRINT`). `PUSH` is followed by a value-type byte and its payload:

- integer: 8 bytes, little-endian
- `true` / `false`: no payload
- string: the UTF-8 bytes followed by a `0` terminator

So `print 2 + 3;` compiles to `PUSH int 2`, `PUSH int 3`, `ADD`, `PRINT`.

## Tests

Every stage has its own unit tests (`*_test.go`). On top of that,
`program_test.go` runs each program in `programs/` end to end and checks its
output against the `# expected` comments at the top of the file, so the
example programs double as regression tests:

```
# 20
print 5 * 4;
```

To add a feature, add a `.lak` program with its expected output first.

GitHub Actions builds the project and runs the tests on every push and pull
request to `main`.
