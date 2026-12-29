# TFront — FOSSIL-to-C Transpiler

TFront is a **direct FOSSIL-to-C transpiler** written in C. It reads `.fsl` source files and emits C source that compiles with any standard C compiler (gcc/cc). There is **no LLVM, no Clang, no intermediate representation** — just a direct syntax-directed translation from FOSSIL constructs to equivalent C.

## Project

- **Input:** FOSSIL source (`.fsl`)
- **Output:** C source (`.c`)
- **Implemented in:** C (C11, zero dependencies)
- **Backend compiler:** system C compiler (gcc/cc)
- **Related project:** FOSSIL / Carnax lives at `~/Workspace/Programs/FOSSIL/`

## Quick Start

```bash
cd ~/Workspace/TFront
make

# Emit C to stdout
./tfront examples/01_basic.fsl

# Emit C to a file
./tfront emit-c examples/01_basic.fsl -o out.c

# Transpile + compile to a native binary
./tfront build examples/01_basic.fsl -o out

# Transpile, compile, and run
./tfront run examples/01_basic.fsl
```

## Usage

```
tfront <source.fsl> [output.c]          # emit C to stdout or file
tfront build <source.fsl> [-o out]      # transpile + cc -> native binary
tfront run    <source.fsl> [-- args…]   # transpile + cc + execute
tfront emit-c <source.fsl> [-o out.c]   # emit C only
tfront -h / --help                      # show help
tfront -V / --version                   # show version
```

## Supported Language Subset (CFOSSIL)

TFront implements the **C-flavoured subset** of FOSSIL — constructs that map directly to C:

| FOSSIL | C |
|---|---|
| `i8`/`i16`/`i32`/`i64` | `int8_t`/`int16_t`/`int32_t`/`int64_t` |
| `u8`/`u16`/`u32`/`u64` | `uint8_t`/… |
| `f32`/`f64` | `float`/`double` |
| `bool` | `int` (0/1) |
| `void` | `void` |
| `ptr[T]` | `T*` |
| `char` | `char` |
| `cstring` | `const char*` |
| `[T; N]` | `T[N]` |
| `STRUCT Name … ENDSTRUCT` | `struct Name { … };` |
| `FN name(p: T): R … ENDFN` | `R name(T p, …) { … }` |
| `VAR x: T = e` | `T x = e;` |
| `CONST X: T = e` | `const T X = e;` |
| `x = e` | `x = e;` |
| `IF c … ELSE … ENDIF` | `if (c) { … } else { … }` |
| `WHILE c … ENDWHILE` | `while (c) { … }` |
| `RETURN e` | `return e;` |
| `&x`, `*p`, `p[i]`, `p->x` | `&x`, `*p`, `p[i]`, `p->x` |
| `e as T` | `(T)e` |
| `EXTERN FN f(p): R ENDFN` | `extern R f(p);` |

**Not supported** (documented in `PENDING_FEATURES.md`): `own[T]`, generics, `TRAIT`/`IMPL`, tagged unions, `MATCH`, `FOR … TO`, `MODULE`/`USE`, `VOLATILE`, `ASM`.

## C Function Binding (`@[…]`)

FOSSIL programs can bind directly to C functions from system headers using annotations (see `idea.fsl`):

```fsl
@[header: "string.h", fn: "strcmp"]
FN myStringComparator(x: cstring, y: cstring): i32 ENDFN

@[header: "stdio.h", fn: "printf", varargs]
FN myprint(fmt: cstring): i32 ENDFN
```

| Annotation element | Meaning |
|---|---|
| `header` | `#include <header>` in the emitted C (deduplicated) |
| `fn` | The C function name to bind to (defaults to the FOSSIL name) |
| `varargs` | Appends `...` to the C parameter list |

Behavior:
- If `fn` equals the FOSSIL name, only the header is included (system header provides the declaration).
- If `fn` differs, both the header and an `extern` declaration bound to the C name are emitted.
- Calls to the FOSSIL function name are translated to calls to the C name.
- The transpiler does **not** validate signatures — gcc handles errors.

### Standard Library

`src/stdlib.fsl` provides 21 functions bound 1:1 to C equivalents: `malloc`, `free`, `memset`, `memcpy`, `memmove`, `strlen`, `strcpy`, `strcmp`, `strcat`, `isdigit`, `isalpha`, `isspace`, `isupper`, `islower`, `toupper`, `tolower`, `printf`, `puts`, `getchar`, `putchar`, `exit`, `atoi`, `atol`, `abs`.

## Directory Layout

```
TFront/
├── README.md            # this file
├── PLAN.md              # project plan
├── BOOTSTRAP.md         # plan for self-hosting TFront in CFOSSIL
├── PENDING_FEATURES.md  # dropped/paused features
├── idea.fsl             # C binding annotation design proposal
├── Makefile             # cc -std=c11 -Wall -Wextra -O2
├── src/
│   ├── tfront.c         # CLI entry / driver
│   ├── lexer.[ch]       # FOSSIL lexer
│   ├── parser.[ch]      # recursive-descent parser
│   ├── ast.[ch]         # AST
│   ├── codegen_c.[ch]   # AST → C emitter
│   ├── runtime.[ch]     # FOSSIL C runtime (linked into output)
│   └── stdlib.fsl       # CFOSSIL standard library
├── include/
│   └── tfront_runtime.h # public runtime header
└── tests/               # .fsl test programs (all passing)
```

## Building

```bash
make            # builds tfront (cc -std=c11 -Wall -Wextra -O2)
make clean      # removes objects and binary
make run        # build and run tfront itself
```

## Design Goals

- **Zero dependencies:** TFront itself and its output require only a C compiler.
- **Direct translation:** No IR, no LLVM, no Clang — `.fsl` → `.c` → binary.
- **Human-readable output:** Emitted C mirrors the structure of the FOSSIL source.
- **C binding annotations:** A lightweight, no-validation way to call any C library function.

## License

MIT License (same as FOSSIL).
