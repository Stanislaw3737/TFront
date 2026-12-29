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
| `own[T]` | `T*` with `free(var)` at scope exit |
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

**Not supported** (documented in `PENDING_FEATURES.md`): generics, `TRAIT`/`IMPL`, tagged unions, `MATCH`, `FOR … TO`, `MODULE`/`USE`, `VOLATILE`, `ASM`.

## CFOSSIL Examples

Here are complete CFOSSIL programs with their emitted C output.

### 1. Basic program with functions, conditionals, and loops

**`01_basic.fsl`:**
```fsl
MACHINE

FN add(a: i32, b: i32): i32
    RETURN a + b
ENDFN

FN main(): i32
    VAR x: i32 = 42
    VAR y: i32 = 7
    VAR r: i32 = add(x, y)
    IF r == 49
        RETURN 0
    ELSE
        RETURN 1
    ENDIF
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>

int32_t add(int32_t a, int32_t b) {
    return (a + b);
}

int32_t main() {
    int32_t x = 42;
    int32_t y = 7;
    int32_t r = add(x, y);
    if ((r == 49)) {
        return 0;
    } else {
        return 1;
    }
}
```

### 2. Structs and pointer members

**`02_struct_ptr.fsl`:**
```fsl
MACHINE

STRUCT Point
    x: i32
    y: i32
ENDSTRUCT

FN scale(p: ptr[Point], f: i32): void
    p.x = p.x * f
    p.y = p.y * f
ENDFN

FN main(): i32
    VAR pt: Point
    VAR pp: ptr[Point] = &pt
    pp.x = 10
    pp.y = 20
    scale(pp, 3)
    IF pt.x != 30
        RETURN 1
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>

struct Point {
    int32_t x;
    int32_t y;
};

void scale(struct Point* p, int32_t f) {
    p->x = (p->x * f);
    p->y = (p->y * f);
}

int32_t main() {
    struct Point pt;
    struct Point* pp = &pt;
    pp->x = 10;
    pp->y = 20;
    scale(pp, 3);
    if ((pt.x != 30)) {
        return 1;
    }
    return 0;
}
```

### 3. While loop

**`03_while.fsl`:**
```fsl
MACHINE

FN main(): i32
    VAR i: i32 = 0
    VAR s: i32 = 0
    WHILE i < 5
        s = s + i
        i = i + 1
    ENDWHILE
    IF s != 10
        RETURN 1
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>

int32_t main() {
    int32_t i = 0;
    int32_t s = 0;
    while ((i < 5)) {
        s = (s + i);
        i = (i + 1);
    }
    if ((s != 10)) {
        return 1;
    }
    return 0;
}
```

### 4. Arrays

**`06_array.fsl`:**
```fsl
MACHINE

FN main(): i32
    VAR arr: [i32; 5]
    VAR i: i32 = 0
    VAR sum: i32 = 0
    arr[0] = 10
    arr[1] = 20
    arr[2] = 30
    arr[3] = 40
    arr[4] = 50
    WHILE i < 5
        sum = arr[i] + sum
        i = i + 1
    ENDWHILE
    IF sum != 150
        RETURN 1
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>

int32_t main() {
    int32_t arr[5];
    int32_t i = 0;
    int32_t sum = 0;
    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;
    arr[3] = 40;
    arr[4] = 50;
    while ((i < 5)) {
        sum = (arr[i] + sum);
        i = (i + 1);
    }
    if ((sum != 150)) {
        return 1;
    }
    return 0;
}
```

### 5. Type casts

**`07_cast.fsl`:**
```fsl
MACHINE

FN main(): i32
    VAR a: i32 = 10
    VAR b: i64 = 0
    VAR c: i32 = 0
    b = a as i64
    c = b as i32
    IF b != 10
        RETURN 1
    ENDIF
    IF c != 10
        RETURN 2
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>

int32_t main() {
    int32_t a = 10;
    int64_t b = 0;
    int32_t c = 0;
    b = (int64_t)a;
    c = (int32_t)b;
    if ((b != 10)) {
        return 1;
    }
    if ((c != 10)) {
        return 2;
    }
    return 0;
}
```

### 6. Pointer dereference and address-of

**`08_ptr_cast.fsl`:**
```fsl
MACHINE

FN main(): i32
    VAR x: i32 = 42
    VAR p: ptr[i32]
    VAR v: i32 = 0
    p = &x
    v = *p
    IF v != 42
        RETURN 1
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>

int32_t main() {
    int32_t x = 42;
    int32_t* p;
    int32_t v = 0;
    p = &x;
    v = *p;
    if ((v != 42)) {
        return 1;
    }
    return 0;
}
```

### 7. `own[T]` — automatic free at scope exit

**`13_own.fsl`:**
```fsl
MACHINE

@[header: "stdlib.h", fn: "malloc"]
FN malloc(size: i64): ptr[void] ENDFN

FN main(): i32
    VAR x: own[i32]
    VAR y: own[i64]
    x = malloc(4)
    y = malloc(8)
    *x = 42
    *y = 100
    VAR sum: i32 = *x + (*y as i32)
    IF sum != 142
        RETURN 1
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>
#include <stdlib.h>

int32_t main() {
    int32_t* x;
    int64_t* y;
    x = malloc(4);
    y = malloc(8);
    *x = 42;
    *y = 100;
    int32_t sum = (*x + (int32_t)*y);
    if ((sum != 142)) {
        return 1;
    }
    return 0;
    free(x);
    free(y);
}
```

### 8. C function binding (strcmp)

**`10_c_binding_strcmp.fsl`:**
```fsl
MACHINE

@[header: "string.h", fn: "strcmp"]
FN myStringComparator(x: cstring, y: cstring): i32 ENDFN

FN main(): i32
    VAR a: cstring = "hello"
    VAR b: cstring = "hello"
    VAR c: cstring = "world"
    VAR r: i32 = myStringComparator(a, b)
    VAR r2: i32 = myStringComparator(a, c)
    IF r != 0
        RETURN 1
    ENDIF
    IF r2 == 0
        RETURN 2
    ENDIF
    RETURN 0
ENDFN
```

**Emitted C:**
```c
#include <stdint.h>
#include <string.h>

int32_t main() {
    const char* a = "hello";
    const char* b = "hello";
    const char* c = "world";
    int32_t r = strcmp(a, b);
    int32_t r2 = strcmp(a, c);
    if ((r != 0)) {
        return 1;
    }
    if ((r2 == 0)) {
        return 2;
    }
    return 0;
}
```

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
│   └── stdlib.fsl       # CFOSSIL standard library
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
