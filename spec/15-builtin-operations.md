# 15. Built-in Operations

> **Status:** mixed · **Maturity:** mostly Stable  
> **Rule-ID prefix:** `builtin`

A **built-in operation** is invoked with call syntax but is not an ordinary
function. There are two kinds:

- The twelve **keyword-builtins** (§15.1) — reserved keywords with special
  syntax, several of which take a **type** as an argument (which an ordinary call
  cannot supply). Being keywords, they are **reserved** and cannot be shadowed.
- One **predeclared function** — `panic` (§15.7) — an ordinary universe-scope
  function, usable as a value, whose **direct call** is checked specially; being
  an identifier, it *can* be shadowed.

Several built-ins are specified in full elsewhere and only summarized here:
`cast`/`bit_cast` conversion semantics in Ch.8, `sizeof`/`alignof` layout in
§7.13, and `unsafe_index`'s relationship to checked indexing in §13. The
reference-counting effects of the allocating built-ins are §18.

## 15.1 The keyword-builtins

`builtin.keywords` — The keyword-builtins are:

```
BuiltinCall = "make" "(" Type ")"
            | "make_slice" "(" Type "," Expression ")"
            | "box" "(" Expression ")"
            | "cast" "(" Type "," Expression ")"
            | "bit_cast" "(" Type "," Expression ")"
            | "unsafe_cast" "(" Type "," Expression ")"
            | "len" "(" Expression ")"
            | "unsafe_index" "(" Expression "," Expression ")"
            | "sizeof" "(" Type ")"
            | "alignof" "(" Type ")"
            | "present" "(" Expression ")"
            | "same" "(" Expression "," Expression ")" ;
```

`builtin.reserved` — Each of these twelve names is a **reserved keyword**: it
always lexes as the built-in, so a program cannot declare a variable, function,
or type with that name. (Contrast the predeclared functions of §15.7, which are
ordinary identifiers and may be shadowed.) A built-in that takes a **type**
argument (`make`, `make_slice`, `cast`, `bit_cast`, `unsafe_cast`, `sizeof`,
`alignof`) parses that argument as a type, not an expression; this is the reason
these cannot be ordinary functions.

`builtin.result-types` — The result type of each built-in:

| Built-in | Argument shape | Result |
|----------|----------------|--------|
| `make(T)` | a type | `@T` |
| `make_slice(T, n)` | element type + integer size | `@[]T` |
| `box(v)` | a value | `@T` (T = default type of `v`) |
| `cast(T, e)` | a type + a value | `T` |
| `bit_cast(T, e)` | a type + a value | `T` |
| `unsafe_cast(T, e)` | a type + a value | `T` |
| `len(e)` | a value | `int` (signed) |
| `unsafe_index(c, i)` | a value + an integer | the element type of `c` |
| `sizeof(T)` | a type | `uint` (unsigned) |
| `alignof(T)` | a type | `uint` (unsigned) |
| `present(x)` | a value | `bool` |
| `same(a, b)` | two values | `bool` |

## 15.2 Allocation: `make`, `make_slice`, `box`

`builtin.make` — `make(T)` allocates a fresh managed `T` and returns `@T`. The
allocation is **zero-initialized** (every field/element is the zero value; there
are no constructors) and its reference count is **1**. `T` may be **any** type:
`make(Point)` → `@Point`; `make([100]int)` → `@([100]int)` (a managed pointer to
a fixed-size array); `make(*[]int)` → `@(*[]int)` (a managed pointer to a
zero-value raw slice — **not** a managed-slice). There is no size argument
(`make_slice` is the runtime-sized allocator).

`builtin.make-slice` — `make_slice(T, n)` allocates a fresh, runtime-sized
**managed-slice** of `n` elements and returns `@[]T`. The size `n` is an integer
value; the elements are zero-initialized; the result is the canonical 4-word
managed-slice `{data, len, backing, backingLen}` with `len == n` and its backing
at reference count 1. This is the **only** way to create a runtime-sized
managed-slice; there is no capacity argument (growth is a library concern). Two
boundary rules:

- `make_slice(T, 0)` produces the **no-backing** empty slice — the canonical
  `{nil, 0, nil, 0}` (the length-0 ⟹ no-backing invariant, §7.7); `present` of it
  is false (§15.5).
- An **out-of-range** `n` — negative, too large for the target's `int`, or of more
  elements than fit an `int` of bytes (the elements' total size does not fit the
  target's `int`, §7.13.1 `type.layout.max-size`) — is a defined **runtime trap**
  ("runtime error: make_slice length out of range"), not a slice of a wrapped length
  or a nil-backed negative-length slice (§17).

`builtin.box` — `box(v)` allocates a fresh managed copy of the value `v` and
returns `@T`, where `T` is the default type of `v` (an untyped literal is
materialized first: `box(42)` → `@int`). The new allocation holds a byte copy of
`v` at reference count 1. `box` is the sanctioned way to move a value onto the
managed heap — in particular to obtain the `@T` required before constructing an
interface value `@Iface` from it (Ch.11); there is no implicit boxing.

`make`, `make_slice`, and `box` each produce a fresh managed value that, if not
bound to an owning location, is released at the end of the statement (§18).

`builtin.opaque-gate` _(Constraint)_ — `make(Opaque)`, `make_slice(Opaque, n)`,
`sizeof(Opaque)`, and `alignof(Opaque)` are **rejected** for an opaque type
whose layout is not available (a pure forward declaration, or an opaque export
seen only through its `.bni`; §7.12), since each needs the layout. The gate
peels `readonly`, alias, and named-distinct wrappers, so a distinct type *over*
an opaque type (`type Handle Opaque`) is gated the same way; a distinct type
over a *concrete* underlying stays allowed. The diagnostics are "cannot make a
value of an opaque type", "cannot make_slice with an opaque element type", and
"cannot take sizeof/alignof of an opaque type".

## 15.3 Conversion: `cast`, `bit_cast`, `unsafe_cast`

`builtin.cast` — `cast(T, e)` converts the value `e` to type `T` and yields `T`.
It performs only **safe** conversions — everything assignable plus the explicit
safe conversions (numeric scalar, named↔underlying, constant typing, aggregate
retype), specified in Ch.8 (`conv.cast`). A `cast` outside that set is a
**compile-time error** naming the correct alternative (`unsafe_cast`, `bit_cast`,
a type assertion, or explicit construction); a **constant** operand is fit-checked
against `T` and is not laundered (§8.5 `conv.cast.safe`,
`conv.cast.const-not-laundered`).

`builtin.bit-cast` — `bit_cast(T, e)` reinterprets the bits of `e` as type `T`
with **no** value conversion, yielding `T` — the low-level "I know what I am
doing" escape hatch (§8.6). It is permitted iff `sizeof(source) == sizeof(T)`
(the **proximal**, top-level size — not element-wise), and takes **no** reference.
It is the sanctioned tool for moving between a typed pointer and the opaque byte
pointer `*uint8`, between scalar bit patterns of the same width, and between a
slice/aggregate and its explicit aggregate form. A different-size `bit_cast`, or
one of the untyped `nil` (use `cast(T, nil)`; §8.6), is a compile-time error; a same-size one whose source alignment does not meet the
target's, or that violates a type's invariants, is undefined (Ch.21).

`builtin.unsafe-cast` — `unsafe_cast(T, e)` is the **possibly-unsafe** superset of
`cast` (`cast ⊆ unsafe_cast`), yielding `T` (§8.7 `conv.unsafe-cast`). It accepts
everything `cast` does, plus the *unverifiable* conversions `cast` rejects: drop
element-level `readonly`, raw pointer → managed pointer (`*T → @T`), unchecked
interface **narrowing** to a concrete type (contrast the checked `x.(T)`, which can
also recover a narrower interface), and invariant-breaking scalar directions. For the conversions it shares with `cast` it behaves exactly
like `cast` (including any `RefInc`); its additional conversions are
reference-count-neutral reinterpretations whose correctness the programmer
guarantees (a false assertion is undefined, Ch.21).

## 15.4 Size and length: `len`, `sizeof`, `alignof`

`builtin.len` — `len(e)` is the number of elements of a **slice**, **managed-slice**,
or **array** (a named type whose underlying is one of these is accepted; the
wrapper is peeled). A string literal — whose natural type is the array
`[N]readonly char` (§6.6) — is accepted, yielding its decoded byte length. The
result is a **signed `int`**. For an array or string literal the value is a
compile-time constant; for a slice it is a run-time read of the length word.
The length of an array is its type's, and an array operand is **not evaluated**:
`len(f())`, for an `f` returning an array, does not call `f`, and `len(*p)` does
not dereference `p` — no storage the operand names is needed.
`len(s) == 0` is the sanctioned emptiness test for slices, which are not
comparable to `nil` (§13).

`builtin.sizeof` — `sizeof(T)` is the size of type `T` in bytes; `alignof(T)`
(`builtin.alignof`) is its alignment in bytes. Both take a **type**, yield an
**unsigned `uint`**, and are **compile-time constants**. The size/alignment is
that of the **value itself**, not of any data it points to (`sizeof(*[]int)` is
two words — the raw-slice header — not the backing). Both are
**target-parameterized**: the constant depends on the compilation target's
pointer and integer widths (§7.13), so e.g. `sizeof(*T)` is 8 on a 64-bit target
and 4 on a 32-bit target. (The opaque-type gate noted in §15.2 applies to
`sizeof`/`alignof` as well.) In a generic declaration (including a method or
`impl` on a generic type), `sizeof` or `alignof` of a type in which a type
parameter occurs is a constant fixed per instantiation:
its value is that of the type with the instantiation's type arguments, and what
depends on it is checked per instantiation (§12.3 `gen.mono.check`).

## 15.5 Reference tests: `present`, `same`

These two built-ins answer the questions `==`/`!=` would mislead about on the
multi-word reference types (slices, interface values, function values), where
those operators are disallowed (§13): `present` answers "is it set?" and `same`
answers "is it *this* one?". Their accepted operand sets differ slightly (`same`
excludes function values) — see each rule below.

`builtin.present` — `present(x)` is `true` iff `x` is **set**. It is defined on
the nullable reference/view types: an **interface value** (its vtable word is
set), a **function value** (its vtable word is set), a **pointer** (non-null), or
a **slice** (length > 0). Value types — scalars, structs, arrays — are **rejected**
(they are never unset). The result is `bool`. `present` is the sanctioned
emptiness/"is-set" test where `== nil` is a footgun or disallowed.

The operand takes no type from its context, so an untyped constant takes its
**default type** (§6.2 `const.default`) and a reference to a named top-level
function or to a generic function's instance decays to its default, the managed
`@func(…)` (§10.9 `func.ref.decay`), whose vtable word is always set. Thus
`present(f)` of a top-level function `f`, of an instance `g[int]` (`g[T]` in a
generic body), or of the predeclared `panic` is `true`, and a string literal,
whose default type is `@[]readonly char` (§6.6 `const.string.types`), is set when
it is not empty: `present("ab")` is `true` and `present("")` is `false`. An untyped
integer, floating-point or boolean constant defaults to a value type and
is rejected, as is `nil`, which has no default type (§7.7 `type.nil.literal`).

> _Note._ For an interface value, `present` is honest about typed-nil: boxing a
> nil pointer into an interface value still fills the vtable word, so
> `present(iv)` is `true` even though the boxed pointer is nil. The only emptiness
> an interface value has is "the slot was never filled".

`builtin.same` — `same(a, b)` is `true` iff `a` and `b` denote the **same
referent**. Both operands must have the **same static type**, and that type must
be a **pointer**, an **interface value**, or a **slice** — function values
(which have no canonical identity) and value types are **excluded**. Identity is:
the same address (pointers); the same `{data, vtable}` pair (interface values,
both words — so two typed-nil values of different concrete types are correctly
*not* the same); or the same `{data, len}` view (slices). The result is `bool`.
`same` is the sanctioned identity test — e.g. sentinel detection ("is this error
the `io.EOF` object?").

> _Note._ For a managed-slice, `same` compares the `{data, len}` view only, not
> the backing — two subviews with identical data pointer and length compare the
> same regardless of backing. Under the length-0 ⟹ no-backing invariant, all
> empty slices are the canonical `{nil, 0}` and are therefore mutually `same`.

## 15.6 Unchecked access: `unsafe_index`

`builtin.unsafe-index` — `unsafe_index(c, i)` accesses element `i` of `c` — a
**slice**, **array**, or **raw pointer** — by an integer index, yielding the
element type. It is exactly `c[i]` **without the bounds check** (§13): the same
element address computation, but no trap on an out-of-range index. It is the
opt-out from always-on bounds checking for performance-critical code; an
out-of-range index is **undefined** (Ch.21), not a trap. Its result is
**addressable** exactly when `c[i]` is (`expr.addressable`, §13), so it may be
stored to, incremented, addressed, or used as a field or method base, the
bounds check skipped as for a read. (Unlike `len`, `unsafe_index` accepts a raw
pointer; also unlike `len`, it does not peel a named-distinct collection type —
only an alias or a `readonly` wrapper.) A `readonly` collection is taken as `c[i]`
takes it: the element of a `readonly` array is read-only (`readonly T`, §7.5
`type.array.index-slice`), while a `readonly` slice or pointer is a read-only
handle whose elements keep their own type (§7.11 `type.readonly.surface`).

## 15.7 Predeclared function: `panic`

`builtin.predeclared` — `panic` is the **one predeclared function** in the
universe scope, of type `func(msg *[]readonly char)`. It is not a keyword-builtin:
it lexes as an ordinary identifier and may be **shadowed** by an in-scope binding
— a parameter, a local, or a package-level declaration — and a call through a
shadowing binding is an ordinary call. A **direct call** — one whose callee is
the identifier `panic` denoting the predeclared function — has a **fixed**
single-parameter signature (`builtin.panic`) and yields no value; a call with
any other arity is rejected ("panic takes exactly one argument"), and a
**spread** argument `expr...` (§10.3) is likewise rejected (a spread applies
only to a `...T` variadic parameter, which `panic` does not have). Used as a
**value**, `panic` decays like any function name (§10.9 `func.ref.decay`) to a
function value that aborts exactly as a direct call does; a call through that
value is an ordinary indirect call, not a control-flow terminator (§14.14). The
internal `_func_handle(panic)` (§15.8) likewise takes that function's handle.

> _Note._ There is **no predeclared `print`/`println`** — the identifiers are
> ordinary undeclared names. Console and formatted output belong to the `fmt`
> library: ordinary `...*any` variadics (`fmt.Print` / `fmt.Println` /
> `fmt.Printf`, §10.3) whose mixed-type arguments arrive via the implicit `*any`
> borrow (§11.4 `iface.construct.value-borrow`) and are dispatched per argument
> at run time (§11.12, §20.3).

`builtin.panic` — `panic(msg *[]readonly char)` takes a **single** argument — the
diagnostic message, a read-only raw char slice, checked as an ordinary argument
of that type (a string literal passes directly,
borrowing its static storage, so no allocation happens on the abort path) — and
**aborts the program unrecoverably** with that message, a non-recoverable abort in
the same family as the defined runtime traps (Ch.21). It is **not** variadic and
yields no value. Binate has **no recoverable `panic`/`recover`**: errors are
values (§14.15), and `panic` is reserved for "this must never happen" aborts. A
`panic(…)` expression statement is a control-flow **terminator** for the
missing-return analysis (§14.14).

## 15.8 Other built-ins

`builtin.internal` — The implementation reserves further built-in keywords that
are **compiler-internal / low-level** and not part of the everyday surface:
`unsafe_div` and `unsafe_rem` (the guard-free counterparts of `/` and `%`, which
skip the divide-by-zero and signed-`MIN`/`-1` faults of §13.4); `unsafe_shl` and
`unsafe_shr` (the guard-free counterparts of `<<` and `>>`, which skip the
negative-count and overshift handling of §13.5 — the caller asserts the count is
in `[0, width)`; an untyped value operand is typed exactly as for `<<` / `>>`,
§13.5 `expr.shift.untyped-value.unsafe`); and the foreign-function /
introspection primitives used by the
runtime and tooling. They follow the same keyword-builtin reservation rules.

`builtin.proposed` — `move(x)` (explicit ownership transfer that nils the source)
and `ispod(T)` (a compile-time predicate: may `T` be copied by raw `memcpy` and
discarded with a no-op destructor?) are **proposed**, not implemented; they will
be catalogued in Annex D once authored, and are not part of the normative
built-in set above.
