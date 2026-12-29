# PENDING_FEATURES.md

Features deliberately dropped or paused for TFront (the "C-flavoured subset" MVP).

## Dropped — not C-level semantics

These FOSSIL features are language-level abstractions with no direct C equivalent,
so they are rejected for TFront. They are **not** implemented and **not** planned
unless a clean C mapping is designed later.

| FOSSIL feature | Reason dropped |
|---|---|
| Generics `[T]` / monomorphization | Not a C feature. |
| `TRAIT` / `IMPL` / vtable dynamic dispatch | Not a C feature. |
| Tagged unions `[T1, T2, …]` as monadic returns | No direct C equivalent; dropped. |
| Tuples `(T1, T2, …)` multiple return values | Could map to anonymous structs, but dropped for MVP simplicity. |
| `MATCH … CASE … ELSE … ENDMATCH` | No direct C equivalent in MVP. |
| `FOR v = s TO e … ENDFOR` | Dropped for MVP; use `WHILE`. |
| `MODULE … ENDMODULE` / `USE …` | Dropped for MVP. |
| `VOLATILE` loads/stores | Dropped for MVP. |
| `ASM … ENDASM` inline assembly | Welcomed but not MVP (see below). |

## Implemented — outside original MVP

| FOSSIL feature | C mapping |
|---|---|
| `own[T]` | `T*` with `free(var)` inserted at scope exit |


## Inline assembly

`ASM … ENDASM` is welcomed but is **not** part of the MVP. If implemented later it would
be a per-architecture `asm volatile("…")` lowering (x86_64 first).

## Paused — C features not in FOSSIL

These are C capabilities that FOSSIL does not currently express. They are paused and
documented here; if a FOSSIL-flavoured syntax is designed, it goes here first.

| C feature | FOSSIL equivalent | Status |
|---|---|---|
| `#pragma` to call C header functions directly | none | Paused — document FOSSIL syntax here before implementing |

## How to promote a pending feature

1. Add the FOSSIL-flavoured syntax to this file with a proposed mapping to C.
2. Agree on the mapping.
3. Implement lexer + parser + codegen for the subset.
4. Move it out of PENDING_FEATURES.md into the main implementation.
