# TFront — FOSSIL-to-C Transpiler

**Status:** Planning  
**Location:** `~/Workspace/TFront`  
**Input:** `.fsl` (FOSSIL source)  
**Output:** `.c` (ISO C / C11)  
**Implementation language:** C  
**Backend compiler:** system C compiler (gcc/clang) invoked by the driver

---

## 1. Purpose

TFront is a **direct transpiler**: it reads a FOSSIL (`.fsl`) source file and emits a C source file that compiles with a standard C compiler. There is **no intermediate representation**, no LLVM, no bytecode, no virtual machine — just a syntax-directed translation from FOSSIL constructs to equivalent C constructs.

The intent is a one-to-one mapping where the structure of the C output mirrors the structure of the FOSSIL input so closely that a developer can read the emitted C and recognize their original program.

---

## 2. Relationship to the FOSSIL project (Carnax)

The FOSSIL language and its reference compiler **Carnax** live at:

```
/home/stanislaw/Workspace/Programs/FOSSIL/
```

Carnax is a Rust compiler that parses `.fsl` into an AST, runs semantic analysis, emits **LLVM IR text**, and shells out to Clang to produce a native binary.

TFront reuses the **same FOSSIL language definition** (syntax, types, control flow, modules, ownership rules as documented in `Programs/FOSSIL/README.md`, `docs/introdoc.md`, `docs/Carnax.md`) but replaces the LLVM backend with a **direct C emitter**. TFront is written in C itself, has zero external dependencies, and requires only a C compiler to build and to compile its output.

| | Carnax (existing) | TFront (this project) |
|---|---|---|
| Implemented in | Rust | C |
| Dependencies | std only + LLVM/Clang toolchain | std only + any C compiler (gcc present) |
| Intermediate | LLVM IR (text) | None — direct C output |
| Backend | `clang` | `gcc` / `cc` |
| Output | Native binary via LLVM | `.c` file → native binary via C compiler |

---

## 3. Scope

### In scope (MVP and beyond)

- **Lexer** for the full FOSSIL token set (keywords uppercase, types lowercase, `:=`, `::`, backtick asm blocks, line comments `;` and `//`, string/char/int/float literals, hex `0x`).
- **Parser** producing an AST for the complete FOSSIL grammar: functions, structs, enums (unit + payload), modules, imports, extern declarations, `MACHINE`/`NO_MACHINE`, constants, variables, all statements and expressions.
- **Semantic analysis**: symbol tables, scoping, type checking, ownership/move tracking (static, compile-time only), `main()` validation for MACHINE mode.
- **C code generation**: direct translation of every AST node to C.
- **C runtime library** (`tfront_runtime.[ch]`): `FossilStr` fat pointer, tagged-union layout helpers, memory wrappers, basic I/O, entry-point shim.
- **Driver CLI**: `tfront build <file.fsl> [-o out]`, `tfront run <file.fsl> [-- args]`, `tfront emit-c <file.fsl> [-o out.c]`.
- **Build**: `Makefile`, `cc -std=c11 -Wall -Wextra`.
- **Tests**: ported FOSSIL examples (basic types, structs, enums, match, multiple returns, extern/volatile, loops, recursion) compiled and executed to verify identical behavior.

### Out of scope (explicitly not a goal)

- **LLVM or any IR.** TFront never emits LLVM bitcode/text.
- **Self-hosting TFront in FOSSIL.** TFront is a C program that happens to translate FOSSIL→C.
- **Runtime ownership drop / RAII.** `own[T]` is enforced statically (moved-from use is a compile error); no automatic destructor calls at scope exit in the MVP, matching Carnax's current state.
- **Inline assembly** in the MVP. `ASM … ENDASM` will be rejected with a clear, target-specific error until a per-arch C `asm` lowering is designed.
- **C++ interop, templates, exceptions.** FOSSIL's `EXTERN FN` maps to C `extern` declarations only.

---

## 4. FOSSIL → C mapping (core)

| FOSSIL | C (target) | Notes |
|---|---|---|
| `i8`/`i16`/`i32`/`i64` | `int8_t`/`int16_t`/`int32_t`/`int64_t` | `<stdint.h>` |
| `u8`/`u16`/`u32`/`u64` | `uint8_t`/… | `<stdint.h>` |
| `f32`/`f64` | `float`/`double` | |
| `bool` | `int` (0/1) | `<stdbool.h>` optional; plain `int` keeps it simple |
| `void` | `void` | |
| `ptr[T]` | `T*` | |
| `own[T]` | `T*` | ownership is compile-time only |
| `[T; N]` | `T[N]` | C array |
| `(T1, T2, …)` | anonymous `struct { T1 f0; T2 f1; … };` | tuples / multi-return |
| `[T1, T2, …]` tagged union | `struct { int32_t tag; union { T1 v0; T2 v1; … }; };` | matches `runtime.c` layout |
| `STRUCT Name … ENDSTRUCT` | `struct Name { … };` | |
| `ENUM Name … ENDENUM` (unit) | `enum Name { … };` | |
| `ENUM Name … ENDENUM` (payload) | tagged-union struct | `{ i32 tag; union { … payload … }; }` |
| `FN name(p: T, …): R … ENDFN` | `R name(T p, …) { … }` | |
| `VAR x: T = e` | `T x = e;` | |
| `CONST X: T = e` | `const T X = e;` or `#define` | |
| `x := e` | `x = e;` | reassignment |
| `IF c … ELSE … ENDIF` | `if (c) { … } else { … }` | |
| `WHILE c … ENDWHILE` | `while (c) { … }` | |
| `FOR v = s TO e … ENDFOR` | `for (v = s; v <= e; v++) { … }` | inclusive end |
| `RETURN v` / `RETURN a, b` | `return v;` / `return (struct){a, b};` | |
| `MATCH e CASE … ELSE … ENDMATCH` | `switch` on tag / if-else chain | tagged unions → switch on `.tag` |
| `&x` | `&x` | |
| `*p` | `*p` | |
| `VOLATILE *p := v` | `*(volatile T*)p = v;` | |
| `EXTERN FN f(p): R ENDFN` | `extern R f(p);` | C linkage |
| `MODULE M … ENDMODULE` | prefix symbols `M_` | name mangling via `_` join |
| `USE M::IO` | `#include "machine/io.h"` + `IO_` prefix | |
| `MACHINE` / `NO_MACHINE` | selects `main()` signature + runtime link | `MACHINE` requires `int main(void)` or `int main(int, char**)` |
| `ASM … ENDASM` | `#error "inline asm not supported"` (MVP) | per-arch `asm volatile` later |

### Strings
`str` = `{ const char* ptr; uint64_t len; }`. String literals → static `FossilStr` globals emitted by the runtime.

### Tagged unions
Layout `{ int32_t tag; union { … } payload; }`, consistent with `Programs/FOSSIL/src/runtime.c` so FOSSIL's runtime semantics carry over.

### Name mangling
`MODULE Math.FN add` → `Math_add`. `IO.println` → `IO_println`. Simple `_` join of the qualified path.

### C function binding annotations (`@[...]`)

FOSSIL programs can bind to C functions from system headers using the annotation syntax
described in `idea.fsl`:

```fsl
@[header: "string.h", fn: "strcmp"]
FN myStringComparator(x: cstring, y: cstring): i32 ENDFN

@[header: "stdio.h", fn: "printf", varargs]
FN myprint(fmt: cstring): i32 ENDFN
```

| Annotation element | Meaning |
|---|---|
| `header` | C header to `#include` in the emitted output (deduplicated) |
| `fn` | The C function name to bind to (defaults to the FOSSIL name if omitted) |
| `varargs` | Appends `...` to the C parameter list |

Behavior:
- The annotated FOSSIL function is emitted as a C `extern` declaration bound to the C name.
- Calls to the FOSSIL function name are translated to calls to the C name.
- The transpiler does **not** validate signatures — that is gcc's responsibility.
- String escape sequences (`\n`, `\t`, `\\`, `\"`, `\0`, `\r`) are interpreted in string literals.

New types supported for binding parameters:
- `char` → C `char`
- `cstring` → C `const char*`

---

## 5. Architecture / pipeline

```
Source (.fsl)
     │
     ▼
┌─────────┐
│ Lexer   │  → Tokens
└────┬────┘
     ▼
┌─────────┐
│ Parser  │  → AST
└────┬────┘
     ▼
┌─────────┐
│ Semantic│  → Type-checked AST,
│ Analyzer│    ownership checked
└────┬────┘
     ▼
┌─────────┐
│ C Codegen│  → .c source
└────┬────┘
     ▼
   gcc/cc  → native binary
```

The transpiler is a single executable `tfront` with subcommands. The driver orchestrates `parse → analyze → codegen → (optionally invoke gcc)`.

---

## 6. Directory structure

```
/home/stanislaw/Workspace/TFront/
├── PLAN.md              # this file
├── README.md
├── LICENSE              # MIT (match FOSSIL)
├── Makefile
├── src/
│   ├── tfront.c         # CLI entry / driver
│   ├── lexer.h / lexer.c
│   ├── parser.h / parser.c
│   ├── ast.h / ast.c
│   ├── codegen_c.h / codegen_c.c   # AST → C emitter (includes C binding annotation handling)
│   ├── runtime.h / runtime.c       # FOSSIL C runtime (strings, errors, alloc, io)
├── include/
│   └── tfront_runtime.h            # public runtime header installed alongside output
├── tests/
│   ├── 01_basic.fsl
│   ├── 02_struct_ptr.fsl
│   ├── 03_while.fsl
│   ├── 04_extern.fsl
│   ├── 05_const_bool.fsl
│   ├── 06_array.fsl
│   ├── 07_cast.fsl
│   ├── 08_ptr_cast.fsl
│   ├── 09_ptr_arr.fsl
│   ├── 10_c_binding_strcmp.fsl
│   └── 11_c_binding_printf.fsl
├── idea.fsl                        # C binding annotation design proposal
├── examples/                       # copy of FOSSIL examples, adapted
└── build/                          # build output (gitignored)
```

---

## 7. Implementation phases

### Phase 0 — Foundation (complete)

- Scaffold repo: `Makefile`, C project layout, `PLAN.md`, `PENDING_FEATURES.md`
- Lexer: full FOSSIL token set including `@`, `char`, `cstring`, `as`, hex/float literals, string escapes (`\n`, `\t`, `\\`, `\"`, `\0`, `\r`)
- Parser: `FN`, `VAR`, `CONST`, `RETURN`, `IF/ELSE/ENDIF`, `WHILE/ENDWHILE`, integer/binary expressions, arrays `[T; N]`, casts `as`, `ptr[T]`, `char`, `cstring`
- C binding annotations `@[header: "...", fn: "...", varargs]` per `idea.fsl`
- C codegen: functions, locals, assignments (`=`), structs, `->` for pointer members, `printf`-based I/O, `main()`
- Runtime: `fossil_puts`, `fossil_putchar`, `fossil_getchar`, `fossil_malloc`, `fossil_free`
- **Exit criteria:** A "hello world"-style FOSSIL program transpiles to C, compiles with `gcc`, and runs with the expected exit code. ✅

### Phase 1 — Core language (in progress)

- Semantic analyzer: symbol tables, scoping, type checking (lightweight)
- Full parser for remaining statements/expressions
- C codegen for all statement types
- Runtime: `FossilStr`, basic I/O, entry-point shim
- **Exit criteria:** All non-trait FOSSIL examples transpile, compile, and run correctly.

### Phase 2 — Modules & platform modes (planned)

- `MODULE … ENDMODULE` → symbol prefixing (`M_` name mangling)
- `USE M::IO` → header include + qualified-name prefixing
- `MACHINE` / `NO_MACHINE` modes, `main()` validation, runtime link selection
- `EXTERN FN` → C `extern` declarations
- **Exit criteria:** Module-qualified calls and `USE` statements work; `MACHINE` mode requires `main()`.

### Phase 3 — Tagged unions & match (planned)

- Tagged-union `[T1, T2, …]` → C `struct { int32_t tag; union {…}; }`
- `MATCH … CASE … ELSE … ENDMATCH` → `switch` on `.tag`
- Variant construction `Enum.Variant(val)` and binding in match arms

### Phase 4 — Tooling & testing (planned)

- CLI: `tfront build <file.fsl> [-o out]`, `tfront run <file.fsl> [-- args]`, `tfront emit-c <file.fsl> [-o out.c]`
- Test harness: compile each `.fsl` with TFront, then gcc, run, compare exit codes against expected
- Behavior-equivalence spot-checks against Carnax output where both are available

---

## 8. Build & driver

`Makefile` builds `src/tfront` with `cc -std=c11 -Wall -Wextra -O2`.

Driver subcommands:

```
tfront <file.fsl> [output.c]        # emit C to stdout or file (default mode)
tfront build <file.fsl> [-o out]    # transpile + gcc → native binary
tfront run <file.fsl> [-- args…]    # transpile + gcc + execute, print exit code
tfront emit-c <file.fsl> [-o out.c] # emit C only
tfront -h / --help
tfront -V / --version
```

When building/running, TFront writes a temporary `.c`, invokes `cc`/`gcc` linking `tfront_runtime.c`, then executes or removes the temp files.

---

## 9. Open questions / decisions needed

Before implementation begins, the following should be confirmed:

1. **Exact FOSSIL grammar reference.** Should TFront follow Carnax's `parser.rs`/`ast.rs` exactly, or simplify (e.g., drop macros, generics, trait default methods)?
2. **Inline assembly.** Reject in MVP (`#error`) or lower `asm volatile("…")` per architecture (x86_64 only initially)?
3. **`own[T]` runtime drop.** No auto-drop in MVP (matches Carnax). Should `own` be a distinct C type at all, or just `T*` with static tracking?
4. **String literal storage.** Static `FossilStr` globals vs. heap-allocated on first use.
5. **Target triple / calling convention.** Assume host C ABI; no cross-compilation in MVP.
6. **Windows support.** Carnax targets Win32 via `runtime.c`; TFront on this Linux box targets POSIX/gcc first. Win32 can be a later runtime variant.

---

## 10. Success criteria (MVP)

- TFront builds with `make` using only `gcc`/`cc`.
- Every FOSSIL example in `tests/` (excluding inline-asm and trait-dispatch examples) transpiles to C, compiles cleanly with `gcc -Wall -Wextra`, and exits with the expected code.
- Emitted C is human-readable and structurally mirrors the FOSSIL source.
- No LLVM, no Clang, no Rust dependency anywhere in TFront's toolchain.
