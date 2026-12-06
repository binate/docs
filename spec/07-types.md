# 7. Types

> **Status:** mixed · **Maturity:** mostly Stable (caveats per section)  
> **Rule-ID prefix:** `type`

This chapter is the type catalogue: value vs reference types (§7.1); scalar
types (§7.2); named-distinct types and aliases (§7.3); structs (§7.4); arrays
(§7.5); slices (§7.6); `nil`, empty, and the length-0 invariant (§7.7);
pointers (§7.8); function types (§7.9); interface value types and `any`
(§7.10); the `readonly` modifier (§7.11); and opaque (forward-declared) types
(§7.12). The memory **layout** of every type — the cross-mode ABI contract — is
specified separately in **[§7.13 Type Layout & Representation](07b-type-layout.md)**.

## 7.1 Value types and reference-bearing values

`type.value.categories` — Every Binate type is a **value type** in the copy
sense: assignment, parameter passing, and return copy the value, which lives
inline (on the stack or embedded in a containing aggregate). The value types
are: `bool`, the integer and floating-point scalars (§7.2), raw pointers `*T`,
managed pointers `@T`, structs, arrays `[N]T`, raw slices and managed-slices,
function values, and interface values. A **managed pointer `@T` is itself a value type**
— copying it is a value copy that additionally adjusts the pointee's reference
count.

`type.value.managed-arise` — A managed pointer is never taken from an lvalue:
the address operator `&x` always yields a *raw* pointer (§7.8). A managed
pointer arises only from `make`, `box`, or `make_slice` (Ch.15). To heap-manage
an array, write `@([N]T)` (and allocate with `make`).

`type.value.copy-semantics` — Copying a value that (recursively, through struct
fields, array elements, and named/alias/`readonly` wrappers) contains a managed
component — a managed pointer, managed-slice, managed function value, or managed
interface value — increments the reference counts of those components; a value
containing only scalars and raw pointers copies as a plain bit copy. A type
**needs destruction** iff it (recursively) contains a managed component (Ch.18).

## 7.2 Scalar types

`type.scalar.universe` — The predeclared scalar types are exactly: `bool`,
`char`, `int`, `int8`, `int16`, `int32`, `int64`, `uint`, `uint8`, `uint16`,
`uint32`, `uint64`, `float32`, `float64`, and `byte`. There is no `string` type
(text is `[N]readonly char` / `@[]readonly char`; §7.6) and no `uintptr` (`uint`
serves that role — pointer size equals word size on every target). `true`,
`false`, and `nil` are predeclared *constants*, not types (Ch.6, §7.7).

`type.scalar.int-width` — `int` and `uint` are the target word-sized signed and
unsigned integers: their width equals the target's pointer width (32 bits on a
32-bit target, 64 on a 64-bit target). The sized integers `int8`…`int64` /
`uint8`…`uint64` have the width named. Integers are two's-complement: a signed
`w`-bit type covers `[-2^(w-1), 2^(w-1)-1]`, an unsigned one `[0, 2^w-1]`.

`type.scalar.char-byte-uint8` — `char`, `byte`, and `uint8` are **the same
type** — an 8-bit unsigned integer — under three spellings; no conversion is
needed between them. (They are alternative names for one type, not distinct
alias types.) A character literal has type `char` (= `uint8`; Ch.6).

`type.scalar.distinct` — Apart from those three spellings of `uint8`, the
predeclared scalar types are pairwise **distinct types** on every target,
whatever their widths: `int` is not `int64` even where both are 64 bits wide,
nor `int32` where both are 32, and likewise `uint` is neither `uint64` nor
`uint32`. A type constructed from one (a pointer, slice, array, struct,
function signature, or generic instance over it) is accordingly distinct from
the same construction over another, and a value of one is not assignable to
another without a conversion (Ch.8).

`type.scalar.bool` — `bool` is a distinct non-numeric type with values `true`
and `false`. It is not an integer, is not a relational operand, and is the
required operand type of the logical operators `&&` and `||` (Ch.13).

`type.scalar.no-implicit-mix` — There is no implicit conversion between scalar
types. A binary arithmetic, bitwise, or relational operator requires its two
typed operands to be the *same* type — equal width and signedness is not
enough (`type.scalar.distinct`); there is no implicit widening between integer
types and no implicit `int`↔`float` mixing. Convert explicitly with `cast`
(Ch.8, Ch.15). The untyped-constant rules that let a literal take a scalar type
from context are in Ch.6.

> _Note._ Scalar **sizes and alignments** — including the target-parameterized
> width of `int`/`uint` and the alignment clamp to the target's maximum — are
> specified in [§7.13](07b-type-layout.md).

## 7.3 Named-distinct types and aliases

`type.decl.two-forms` — There are two `type` declaration forms:

```
TypeDecl  = "type" identifier [ TypeParams ] TypeDef ;
TypeDef   = Type                       (* distinct: type X U  *)
          | "=" Type                   (* alias:    type X = U *)
          | (* empty *)                (* forward/opaque: type X — §7.12 *) ;
```

`type X U` (no `=`) declares a **distinct (named) type**: `X` is a new type
different from its **underlying type** `U`, may carry methods and implement
interfaces, and converts to/from `U` only with an explicit `cast`. `type X = U`
declares an **alias**: `X` is interchangeable with `U` (the same type) and may
not carry methods. A distinct type may be formed over any underlying — a scalar
(`type Celsius float64`), a pointer (`type Handle @Box`), a slice
(`type Buf @[]int`), an array, a struct, or a function value. `type`
declarations are package-level only; a function-local `type` is a parse error.
A type declaration whose name is the **blank identifier** `_` binds **no name**:
any number may appear, and `_` does not become a type. Its type is still
checked, so a declaration such as `type _ struct { … }` or `type _ = U` asserts
that the type is valid.

`type.alias.transparency` — An alias is the same type as its target in every
respect: identity, assignability, method resolution, and comparison see through
it. An alias of an interface is the same interface for `impl` matching.

`type.alias.acyclic` _(Constraint)_ — An alias's target may not refer to the
alias itself, directly or through other aliases, at any depth — including
behind a pointer, slice, or function type: `type N = struct { v int; next *N }`
and `type A = B; type B = *A` are rejected. An alias has no identity of its own
(`type.alias.transparency`), so a self-referential alias would denote an
infinite structural type. A self-referential type is written as a distinct
type, whose recursion goes through its name: `type N struct { v int; next *N }`.

`type.named.value-acyclic` _(Constraint)_ — A distinct type may not contain
itself **by value**. Walk its underlying type — and, at every named type
reached, that type's underlying (for an instantiation, with its type arguments
substituted) — through struct fields, array elements, and alias and `readonly`
wrappers: along no path may the walk come back to a type already on that path,
the type itself included. Every other type ends the walk: a scalar; a type
parameter (a cycle through its argument passes through a distinct type that is
itself rejected); and a raw or managed pointer, an interface value (`*I`,
`@I`), a raw or managed slice, or a function value, whose layout is fixed
whatever it refers to. Such a type has no well-defined layout (§7.13): its
alignment — and in general its size — would be defined in terms of its own; a
zero-length array does not break the cycle, since its alignment is its element
type's (`type.layout.array`). A generic struct is checked at its declaration,
with its type parameters abstract, whether or not the program instantiates it:
such a cycle cannot depend on the type arguments, so it is not a dependent
construct (§12.3 `gen.mono.check`). Rejected: `type C struct { self C }`,
`type C [2]C`, `type C [0]C`, `type A struct { b B }; type B struct { a A }`,
`type A B; type B A`, `type N struct { b Box[N] }` (with
`type Box[T any] struct { v T }`), `type Bad[T any] struct { x Bad[T] }`, and
`type Bad2[T any] struct { x Bad2[int] }`; valid:
`type Node struct { v int; next @Node }`. A walk through ever-growing
instantiations (`type E[T any] struct { e E[[1]T] }`) does not end; such a
generic is rejected at its declaration by §12.3 `gen.mono.instances`.

`type.named.depth` — A type's **nesting depth** is the number of levels in its
longest chain of types, each a **part** of the one before. The parts of a type
are: the element of a raw or managed pointer or slice, an array or a `readonly`
type; the interface of an interface value (`*I`, `@I`); the fields of a struct;
the parameters and results of a function-value type; a distinct type's
underlying type and, for an instantiation, its type arguments; an alias's
target; and an interface's type arguments, the signature of each of its own
methods (not those it inherits), whose parts are that method's parameters and
results, and the interfaces its declaration extends (not the implicit `any`).
Each type on a chain, an interface and a method signature included, is one
level, except that a distinct type and an alias add none: each of the
declarations `type T0 struct { n T1 }`, `type T1 struct { n T2 }`, … adds one
level. Measured in a package, a forward-declared type (§7.12) with no
definition, or one another package defines, is one level and has no parts. An
array's or `readonly` type's element, a struct's field, a distinct type's
underlying type and an alias's target are held **by value** (the parts
`type.named.value-acyclic` walks); every other part is held **indirectly**. Two
distinct types or interfaces, or one and itself, are in a **cycle** when each
reaches the other through a chain of parts. A chain ends before a distinct type
or interface `E` when `E` is in a cycle with the last distinct type or interface
`D` before it on the chain and some part on the chain from `D` to `E` is held
indirectly; otherwise it goes on through `E`. So
`type Node struct { v int; next @Node }` nests two levels — its struct, then
`int` or the pointer — and so does each type of a ring, however long, each
holding a pointer to the next. A type containing itself by value has no nesting
depth; it is rejected by `type.named.value-acyclic`. An implementation may bound
the nesting depth of a type; the bound is implementation-defined and at least
256 (§21.4), and a program with a type nesting more deeply may be rejected (§2.2
`conf.implementation.limits`). The bound holds as well for how deeply type
expressions are written one within another. A type expression written within no
other is one level; one written within another — as the element of a pointer,
slice, array or `readonly` type, a struct's field type, a function-value type's
parameter or result type, a type argument, or a type anywhere in an array's
length — is a level deeper than it, except that the type in a parenthesized
type `(T)` is at the parenthesized type's level. A composite literal's type and
a type assertion's target count as type expressions too, nesting as the same
forms written as types do. A program with a type expression written more deeply
than the bound may be rejected.

`type.named.transparency` — A distinct type is **transparent** to its underlying
type for operators (arithmetic, bitwise, shift, relational, equality), the
built-ins that act on the underlying kind (`len`, `present`, `same`), indexing
`b[i]`, slicing `b[lo:hi]`, and field access `h.f` (including auto-dereference
when the underlying is a pointer). The checker peels the named wrapper (and any
`readonly` or alias wrapper) to the underlying before applying the operation.

`type.named.methods-not-inherited` — A distinct type does **not** inherit its
underlying type's methods or interface impls. Method and impl lookup uses the
distinct type's own method set; reach an underlying type's methods through an
explicit `cast` to that type. (Fields are transparent, methods are not — Go's
defined-type model.)

`type.named.assignability` — A value crosses a distinct-type boundary **without**
a `cast` iff exactly one side is the named type *and* its underlying is an
**unnamed composite** (a slice, managed-slice, pointer, managed-pointer, array,
or struct), in which case the ordinary assignability of the underlying applies.
Two named types never inter-assign implicitly, even with identical underlying
types. A scalar (or otherwise non-unnamed-composite) underlying always requires
a `cast` (so `Celsius`↔`float64` needs a cast — the underlying `float64` is a
scalar, not an unnamed composite).

> _Example._ `type Buf @[]int`: `var b Buf = make_slice(int, 3)` and
> `var s @[]int = b` both work (the underlying `@[]int` is an unnamed composite).
> But `type A @[]int; type B @[]int` are not inter-assignable without a `cast`.

`type.named.func-value-nominal` — As an exception to the unnamed-composite rule,
a named **function-value** type is *nominal*: a bare existing `@func(int) int`
value is **not** implicitly assignable to `Fn`. `Fn` is constructible from a
function *reference* (a named function, a generic function's instance or `panic`;
§10.9 `func.ref.decay`) or from a function *literal* (`var f Fn = func(…){…}`); a
literal whose destination has
type `Fn` and whose signature matches has type `Fn` itself (§10.9
`func.lit.inferred-default`).

`type.named.comparison` — Comparability follows the underlying type: `type ID int`
is comparable. The one deviation from Go is that **slices are never comparable**
(§7.6), so a named slice type is not comparable at all. Equality on struct and
array types is not currently available (rejected). The full equality and
relational rules — including which aggregate types are comparable — are Ch.13.

`type.named.nillability` — Nillability follows the underlying type: `nil` is
assignable to a named type whose underlying is a pointer or function-value type
(`type P *int`, `type F *func() int`), as to the underlying itself (§7.7), and to
no named slice or interface type. A named function value is, like any function
value, never compared — not even with `nil` (Ch.13 `expr.compare.incomparable`);
test it with `present`.

`type.named.methods-same-package` — A method or `impl` requires a receiver that,
after stripping `*`/`@`/`readonly`, is a named type declared in the **same
package** as the method. Aliases, predeclared/builtin types, anonymous types,
and types imported from other packages may not be receivers. (The one carve-out
is the intrinsic package `pkg/builtins/lang`, which may declare methods on the
universe primitives `int`/`float`/`bool`; §20.1.)

`type.named.identity` — Two distinct types are identical iff they have the same
identity: a named struct is identified by its package-qualified name (e.g.
`pkg/foo.Box`), a named non-struct distinct type by the wrapper's own name. Two
cross-package types with the same short name are distinct.

> _Note (cast is safe/gated at this layer)._ The "requires `cast`" rule is
> enforced *negatively* — implicit assignment across a distinct-type boundary is
> rejected, and an explicit `cast` crosses it (a named↔underlying or single-named
> composite crossing is one of `cast`'s **safe** conversions, Ch.8
> `conv.cast.safe`). `cast(T, x)` yields `T`; a conversion outside the safe set is a
> compile-time error that points to `unsafe_cast` / `bit_cast` (Ch.8, Ch.15).

## 7.4 Structs

`type.struct.decl` — A named struct type is declared `type Name struct { … }`.
There is no `struct Name { … }` shorthand; `struct{ … }` is only a type
expression, named through a `type` declaration. A struct has an ordered list of
**fields**, each a `(name, type)` pair; field names and order are significant.
A field may be of any type, including managed types. Field names are
**distinct**, except that any number of fields may be named `_`: a **blank field**
is unnamed **padding** — it takes its place in the layout (§7.13) like any field,
but it cannot be selected, named as a composite-literal key, or addressed; a
positional literal fills it (§13 `expr.composite.struct`), a keyed one leaves it
zero, and it takes part in `==` and reflection like any field.

`type.struct.value` — A struct is a value type: copied on assignment and
parameter passing, living inline. Only a raw pointer may be taken to a struct
(`&s` → `*T`); a heap-managed struct is reached through `@T` (from `make`).

`type.struct.field-access` — Field access `x.f` looks up `f` by name on the
wrapper-peeled struct base; a named-distinct or alias wrapper and a single
pointer indirection are transparent (§7.3). A field takes precedence over a
same-named method. The readonly-ness of the object reached propagates onto the
field type — a `readonly` struct value, or the pointee of a `*readonly T` /
`@(readonly T)` — so a write through it is rejected (§7.11). A `readonly` on the
pointer itself (`readonly *T`, `readonly @T`) is the handle's alone and stops at
the indirection: the pointee's fields stay writable (`type.readonly.shallow`).

`type.struct.named-nominal` — Named structs are **nominal**: two struct types
are identical iff their package-qualified names match; field shape is irrelevant
once a struct is named. Two distinct named structs with identical fields are not
identical, and a named struct is never identical to an anonymous struct.

`type.struct.anonymous-structural` — An anonymous struct type (`struct{ … }`,
unnamed) uses **structural** equivalence: two anonymous structs are identical
iff they have the same number of fields and, position by position, equal field
*names* and identical field *types*. `type Foo = struct{ x int }` is an alias
for the anonymous type. Anonymous types may not be method receivers (§7.3).

> _Open._ A bare type name written as a struct field (an "embedded" field) is
> currently parsed but stored as an ordinary positional field with no name; no
> field or method **promotion** from embedded fields is provided. Whether Binate
> adopts embedding/promotion semantics is unspecified and not yet decided. Any
> form adopted must not yield a **managed pointer** to an embedded field: a
> managed pointer designates a whole allocation, and optimizations depend on that
> (§18.7 `mem.managed-provenance`).

## 7.5 Arrays

`type.array.form` — An array type is `[N]T`, with length `N` and element type
`T`. The length `N` shall be a compile-time-constant non-negative integer that fits
the target's `int` (`len` of an array is an `int`, §15.4; a negative, non-constant,
or larger length is rejected), and the array's size is bounded too (§7.13.1
`type.layout.max-size`). Bare `[]T` is not an array — it is
rejected; raw slices are written `*[]T` (§7.6).

`type.array.value` — Arrays are value types: copied on assignment and parameter
passing, living inline. Only a raw pointer may be taken to an array; a
heap-managed array is `@([N]T)` (§7.8). Two array types are identical iff they
have equal length and identical element types.

`type.array.index-slice` — `arr[i]` yields the element type (`i` an integer).
Sub-slicing an array, `arr[lo:hi]`, yields a **raw slice `*[]T`** (a borrowing
view — an array has no reference-counted backing). Named and alias wrappers
around an array are transparent for both operations. A `readonly` array (a
`readonly [N]T` value, the target of a `*(readonly [N]T)`, or the array field of a
readonly struct) is a read-only value, so its elements are read-only too:
`arr[i]` yields `readonly T` and `arr[lo:hi]` yields `*[]readonly T` (§7.11).

## 7.6 Raw slices and managed-slices

`type.slice.kinds` — There are exactly two slice kinds, both carrying an element
type: the **raw slice `*[]T`** and the **managed-slice `@[]T`**. They are
distinct types and never unified.

`type.slice.ownership` — A managed-slice `@[]T` **owns** its backing by reference
counting (it keeps the backing allocation alive and needs destruction) and may
refer only to a managed allocation. A raw slice `*[]T` **borrows** — it holds no
count, the caller manages the backing's lifetime, and it needs no destruction.
At an API boundary the kind communicates intent: `@[]T` retains, `*[]T` is
use-now.

`type.slice.make` — `make_slice(T, n)` returns a managed-slice `@[]T` of `n`
zero-initialized elements (`n` an integer). It is the only way to create a
runtime-sized slice; there is no raw-slice constructor (a runtime-sized slice
with no owner would have no defined lifetime).

`type.slice.decay` — A managed-slice is implicitly assignable to a raw slice of
the same element type (`@[]T` → `*[]T`) — a borrow, operationally a copy of the
first two words, with no refcount change. The reverse `*[]T` → `@[]T` is never
implicit (a raw slice has no backing to promote). This is the only implicit
slice-kind conversion. Element types must be identical with no element-level
`readonly` drop (§7.11).

`type.slice.subslice` — Sub-slicing preserves the slice kind: `@[]T[lo:hi]` →
`@[]T`, `*[]T[lo:hi]` → `*[]T` (and an array sub-slice → `*[]T`; §7.5). `lo`/`hi`
are integers. A managed sub-slice shares — and reference-counts — the same
backing; an empty (`lo == hi`) sub-slice is the no-backing empty (§7.7).

`type.slice.readonly-element` — A slice may carry a `readonly` element type
(`*[]readonly char`, `@[]readonly char`). Element-level `readonly` is a
capability: adding it is allowed, dropping it requires an `unsafe_cast` (§7.11,
§8.7). String
literals have natural type `[N]readonly char` and default type `@[]readonly char`
(Ch.6); their permitted targets are `@[]readonly char`, `@[]char` (allocate +
copy), `*[]readonly char`, and a matching-length char array `[N]readonly char`
or `[N]char` (array copy) — but **not** `*[]char` (a mutable raw view of
read-only static data is unsound). See §6.6 for the authoritative target table.

`type.slice.no-nil-no-compare` — A slice is **not nillable** and **not
comparable**: it cannot be assigned from `nil`, and `==`/`!=` on slices (even
against `nil`) is rejected. Test emptiness with `len(s) == 0` or `present(s)`.
(`nil` is for pointers and function values; §7.7.)

## 7.7 `nil`, empty slices, and the length-0 invariant

`type.nil.literal` — `nil` is a predeclared constant of a distinct nil type,
assignable only to **nillable** types: raw and managed pointers, and function
values (§7.8, §7.9), and named types over them (`type.named.nillability`). It is
not assignable to slices or interface values. `nil` has **no default type**: it
takes a type only from a destination that names one, so it cannot initialize a
name whose type is inferred (`x := nil`, `var x = nil`), be a `switch` tag (§14.10
`stmt.switch.tag`), be `box`ed, or be `present`'s operand (§15.5 `builtin.present`).

`type.slice.len0-no-backing` — *(representation invariant)* Every length-0 slice
has **no backing**: its representation is the nil-equivalent — `{null, 0}` for a
raw slice, `{null, 0, null, 0}` for a managed-slice (§7.13). Empty and "nil"
slices are therefore indistinguishable; there is no "empty view of live backing"
state. Every slice-producing operation establishes this (`make_slice(T, 0)`, an
empty sub-slice, and empty/static literals all yield the no-backing empty).
Conversely, a **non-empty** managed-slice may itself have an **unowned** backing —
null, or an immortal sentinel — when it views immortal static read-only data
(a `@[]readonly char` literal), so a null backing does **not** by itself imply an
empty slice. The full owned-vs-unowned backing contract is §7.13.6
(`type.layout.slice-managed.backing`).

> _Note._ This is a **representation** contract enforced when slices are produced
> (in lowering and at run time), not a type-checker rule — the type system
> tracks only the static slice kind. An earlier "empty view pins its backing"
> design was reversed in favor of this rule.

## 7.8 Pointers

`type.ptr.kinds` — There are two pointer constructors, both written as a prefix:
the **managed pointer `@T`** (reference-counted) and the **raw pointer `*T`**
(unmanaged). Both are single-word value types. Copying `@T` is a value copy that
additionally increments the pointee's reference count; copying `*T` is a plain
bit copy with no refcount effect. `@T` needs destruction; `*T` does not.

`type.ptr.semantics` — `@T` is the default, owning reference to a heap-allocated
managed value (it participates in the reference-counting lifecycle; Ch.18). `*T`
is an unmanaged, non-owning **escape hatch** with manual lifetime — used for
breaking reference cycles (a raw pointer to a managed value is an unowned/weak
reference; keeping the pointee alive is the programmer's responsibility),
borrowing, and hot paths.

`type.ptr.address-of` — `&x` takes the address of an lvalue and yields a **raw**
pointer `*T`, always — even when `x` is a managed value. There is no operator
that takes a *managed* address; managed pointers arise only from
`make`/`box`/`make_slice`. `&` of a `const` (which has no storage) is an error.
The `.` operator auto-dereferences a pointer of either kind (there is no `->`).

`type.ptr.managed-to-raw` — `@T` → `*T` is an **implicit** conversion (a managed
pointer decays to a raw pointer to the same pointee — a borrow that owns no
reference). The reverse `*T` → `@T` is never implicit (it would invent a
reference). The same managed→raw decay applies to slices (`@[]T` → `*[]T`; §7.6),
function values (`@func` → `*func`; §7.9), and interface values
(`@Iface` → `*Iface`, same interface; §7.10).

`type.ptr.opaque-byte` — `*uint8` is the **opaque byte pointer**, the analog of
C's `void*`; there is no separate void/opaque pointer type. Reinterpret between
a typed pointer and `*uint8` with `bit_cast` (Ch.15). The interface-value type
`*any` is *not* a `void*` — it is a two-word interface value (§7.10).

`type.ptr.array-parens` — A pointer to an array shall be written with
parentheses — `@([N]T)` or `*([N]T)` — because the bare `@[`/`*[` forms are
reserved for the slice sugar `@[]T`/`*[]T`. Likewise, parentheses disambiguate a
managed pointer to a managed/raw pointer or interface value (e.g. `@(@T)`,
`@(*Iface)`).

> _Note._ Both bare `@[N]T` and bare `*[N]T` (a base after `[` other than `]`)
> are syntax errors requiring the parenthesized form; the parser rejects each
> with a message pointing at the canonical `@([N]T)` / `*([N]T)` spelling.

`type.ptr.nullability` — In v1 all pointers are **nullable**: `nil` is assignable
to any raw or managed pointer type. Non-nullable pointers (a future `!`
annotation) are a *reserved* feature, not part of v1.

> _Note._ The managed-allocation header that backs every `@`-pointee — the
> reference count and free-function words — is specified in
> [§7.13](07b-type-layout.md), `type.layout.header`.

## 7.9 Function types

`type.func.value-spelling` — A function type used as a **value** is written
`*func(params) results` (raw) or `@func(params) results` (managed). A bare
`func(…)` is **not** a usable type expression. Parameter names are not part of a
function-value type (parameters are types only). A trailing `...T` in the
parameter position marks a **variadic** function-value type (§10.3).

`type.func.kinds` — The two function-value kinds — raw `*func(…)` and managed
`@func(…)` — differ in who owns the closure record the data pointer designates, if
there is one: a managed function value holds a counted reference to it (and needs
destruction); a
raw one borrows it — from an `@func`, or, for a capturing `*func` literal or method
value, from the enclosing frame, which keeps one record per closure site (§10.10
`func.closure.allocation`). Function-value type identity is
**structural** on the signature: same kind, identical parameter types in order,
identical result types in order (each apart from its outermost `readonly`, §7.11
`type.readonly.param-signature`), **and identical variadic-ness of the final
parameter** (a variadic `*func(...T)` is never identical to a fixed `*func(*[]T)`;
§10.3 `func.variadic.identity`) — names ignored; the kind is part of identity, so
`*func(int) int` and `@func(int) int` are not identical (their `@func` → `*func`
decay is the managed→raw rule, §7.8).

`type.func.nillable` — Function-value types are **nillable** (a nil function
value is both words zero and a meaningful state). A reference to a named
top-level function, to a generic function's instance or to the predeclared `panic`
is assignable to a matching `*func`/`@func` type, and a method expression or method
value (§10.11) to a matching `*func` type.
Full semantics of function values and closures are Ch.10.

## 7.10 Interface value types and `any`

`type.iface.value-spelling` — An interface used as a **value** is written
`*Iface` (raw) or `@Iface` (managed) — each a two-word value (§7.13), *not* a
pointer to an interface. The bare interface name `Iface` is not a usable
value-type expression (use `*Iface` or `@Iface`). `@Iface` is reference-counted
(it needs destruction). A pointer *to* an interface value is written with
parentheses where needed (`@(*Iface)`, `@(@Iface)`).

`type.iface.identity` — Interface-value type identity is **nominal**: two
interface-value types are identical iff they wrap the same interface (same
package and name). Cross-package interfaces with the same short name are
distinct.

`type.iface.no-readonly-slot` — There is no inner-`readonly` qualifier on an
interface-value type (no `*readonly Iface`); a whole-type `readonly` wrapper is
layout-transparent (§7.11), and read-only dispatch is expressed through
`readonly` receivers on the impl (Ch.11).

`type.iface.any` — `any` is the single built-in universal (empty) interface,
usable only as `*any` or `@any` (bare `any` is rejected as a value type, except
in generic-constraint position, where it means "no constraint"; Ch.12). `any` is
satisfied by **every** type, with no `impl` required. A *user-declared* empty
interface is a distinct nominal interface that **still** requires an explicit
`impl` to satisfy — Binate interfaces are nominal, not structural, so "zero
methods" does not mean "anything fits". `*any` is a two-word interface value, not
`void*`.

> _Note._ Construction-site and dispatch semantics (how a concrete value becomes
> an interface value, satisfaction, upcasting) are Ch.11; this section states
> only the type-level facts.

## 7.11 The `readonly` modifier

`type.readonly.surface` — `readonly` is a **prefix type modifier** that binds to
the type immediately on its right. It marks the value at the qualified access
path as not writable through that path; it is a property of the **type** (a
capability about modifiability), not of a variable's storage. It is a different
concept and keyword from `const` (the compile-time-constant declaration, Ch.9).

```
readonly *int          // read-only handle, mutable pointee
*readonly int          // mutable handle, read-only pointee
readonly *readonly int // both read-only
*[]readonly char       // raw slice of read-only chars (element-level)
```

`type.readonly.shallow` — `readonly` is **shallow**: it qualifies only the level
it is written on, not nested element types (no deep immutability). It is
**layout-transparent**: `readonly T` has the same size, alignment, and
representation as `T` (§7.13).

`type.readonly.named` — A **named type** whose definition is a `readonly` type
(`type RI readonly int8`, `type RP readonly *int`) is readonly at its own outermost
level, as an alias of one is: a location of type `RI` (a variable, an element of a
`@[]RI`, the target of a `*RI`) is read-only, and a `RP` handle cannot be rebound —
while, readonly being shallow, `RP`'s pointee stays writable.

`type.readonly.lattice-outer` — Outermost (top-level) `readonly` is permissive in
**both** directions: `T` → `readonly T` (widening) and `readonly T` → `T` (a
value copy — the read-only handle is unaffected). Types differing only in
outermost `readonly` are assignable both ways.

`type.readonly.lattice-element` — `readonly` on an **element** type (behind a
pointer, slice, or array handle) is a **capability**. *Adding* element-level
`readonly` is allowed (`*T` → `*readonly T`, `@[]T` → `@[]readonly T`).
*Dropping* it is rejected (`*readonly T` → `*T`, `@[]readonly T` → `@[]T` require
an `unsafe_cast`; §8.7). The managed→raw decay paths carry the same
element-`readonly` check.

`type.readonly.object-dispatch` — Method dispatch keys off **object**-readonly,
not handle-readonly. A read-only object (`*readonly Box`, `@(readonly Box)`, or a
`readonly Box` value) may call only methods whose receiver pointee is itself
read-only; a read-only *handle* to a mutable object (`readonly *Box`,
`readonly @Box`) may call any method. A value receiver copies the object: the
plain `(r T)` copy is mutable and counts as a mutating receiver here, while
`(r readonly T)` is the read-only value receiver (§10.4). There are no
const-method annotations — the receiver type is the sole statement of the
mutable-vs-read-only need (Ch.10).

`type.readonly.param-signature` — The outermost `readonly` on a function
**parameter** type is local discipline only (the parameter cannot be reassigned
in the body); it is not part of the function's type signature and is ignored for
signature matching and function-value assignability. Likewise the outermost
`readonly` on a **result** type: a result is returned as a value copy, whose
outermost `readonly` adjusts freely (`type.readonly.drop`), so it is not part of
the signature either. Element-level `readonly` inside a parameter or result type
still matters.

`type.readonly.drop` — **Outermost** `readonly` on a whole value needs no
conversion built-in: it is adjusted **implicitly** in both directions (`T` ↔
`readonly T`, §8.3). Dropping **element-level** `readonly` (behind a shared
pointer/slice/array handle — `*readonly U` → `*U`, `@[]readonly U` → `@[]U`) is a
different matter: it is the unverifiable `const_cast`-like operation (another live
handle may rely on the `readonly` view), so it is **not** a plain `cast` — it
requires **`unsafe_cast`** (§8.7 `conv.unsafe-cast`). There is no separate
`const_cast`.

`type.readonly.vs-const` — `readonly` (type modifier) and `const` (compile-time
constant, Ch.9) are distinct. A `const` has no storage and no address (`&` of it
is an error) and is scalar-only. Immutable **storage** is `var x readonly T = …`,
which *does* have storage and an address (`&x` → `*readonly T`).

## 7.12 Opaque (forward-declared) types

`type.opaque.forward` — `type Foo` — an identifier with no body (`=`, `struct`,
or underlying type expression) and a following statement terminator — is a
**forward declaration**: it declares that `Foo` is a named type without
specifying its layout. Its full definition may declare `Foo` as any named type:
a struct (`type Foo struct { … }`) or a distinct type over any other type
(`type Foo int`, `type Foo @[]Node`, `type Foo @func(int) int`; §7.3). Placed in
a package's `.bni` interface file with the full definition in the package's
`.bn`, it exports `Foo` **opaquely** (Ch.16). The bare-identifier-then-terminator
shape is the syntax; `type Foo U` (a type expression follows) is instead the
distinct-type form (§7.3).

`type.opaque.alias-rejection` _(Constraint)_ — An alias `type Foo = U` cannot be
the full definition of a forward-declared `Foo` and is rejected: it would make
`Foo` another name for `U` (§7.3 `type.alias.transparency`), not the named type
the forward declaration declares.

`type.opaque.handles` — The pointer and handle types over an opaque type — `*Foo`
and `@Foo` — are first-class: declared, passed, returned, assigned, and
dispatched on. A `.bni` may declare methods on a forward-declared type (with
pointer or managed-handle receivers). This is how callers operate on an opaque
value: through its exported functions and methods. (Use `@Foo` and `make` for
opaque handles; `*Foo` returning the address of a local is a raw-pointer lifetime
error.)

`type.opaque.field-rejection` — Direct field access on a value of opaque type is
**rejected** ("cannot access field on this type"), even where the field exists in
the defining package — the cross-package encapsulation guarantee — and in that
package's own `.bni`, which importers read (§16.5 `pkg.bni.self-contained`). (A
named-distinct type with a *concrete* underlying struct is peeled and its fields
*are* reachable; §7.3. The distinction is whether the underlying is visible.)

`type.opaque.single-source` _(Constraint)_ — A type is declared **full** at most
once per package. The valid forms are: a full `type S struct{ … }` in the `.bni`
(transparent — fields visible everywhere); a forward `type S` in the `.bni` plus
the full body in one `.bn` (opaque export); or a full definition only in a `.bn`
(package-private). A full definition in **both** the `.bni` and a `.bn`, or two
full definitions across `.bn` files, is rejected ("duplicate type definition";
the `.bni`/`.bn` case reports "declared in full in both the .bni and a .bn").
Generics are included; a generic type has no forward declaration (§12
`gen.decl.definition`). A repeated forward declaration is idempotent.

`type.opaque.builtin-rejection` _(Constraint)_ — `make`, `make_slice`, `sizeof`,
and `alignof` on an opaque type are rejected (its layout is unknown), alongside
the field-access restriction above; the gate peels named-distinct, alias, and
`readonly` wrappers, so a distinct type over an opaque type is rejected too. See
§15.2 (`builtin.opaque-gate`). Opaque export is for non-generic types only (§12
`gen.decl.definition`).

`type.opaque.by-value` _(Constraint)_ — A type is **opaque** where its layout is
not available: a pure forward declaration, or an opaque export seen from outside
its package's `.bn` (from another package, or through the package's own `.bni`).
No value of an opaque type can be formed there, so a type that holds one **by
value** — the opaque type itself, or an array, a slice or a struct whose element
or field does, at any depth — is rejected wherever such a value would be needed
or such a type is declared: a variable, a field, an element, a parameter, a
result, a type definition or alias, a composite literal, a dereference, an index
read, a `cast` or `unsafe_cast` target. (A slice needs its element's size to be
indexed.) A distinct type over an opaque type (`type H Foo`) is itself opaque,
not rejected. An opaque type is held through `*Foo` or `@Foo`
(`type.opaque.handles`).

`type.opaque.pointer-to-embedding` _(Constraint)_ — A pointer or handle to a type
that holds an opaque type by value without being opaque itself (`*([2]Foo)`,
`@struct { f Foo }`) is rejected where it is written — as a type, as a part of
one (an element, a field, a pointee) at any depth, or as a builtin's type
operand: no value of its pointee can exist. `*Foo` and `@Foo`, whose pointee is
the opaque type itself, stay first-class. A part of a generic instance's
structure is judged where it is written: its generic's own parts — including the
arguments of the instances its definition writes, except a type parameter in
them, which stands for this use's argument — at the generic's declaration,
whether or not it is instantiated (§12 `gen.mono.check`), and the parts that
come from its type arguments as where the instance is written. The type
arguments are themselves types written there, held to this rule whether or not
the instance uses them.

`type.opaque.signature` _(Constraint)_ — A function signature is held to these
rules wherever it is written, as a function declaration's is: a parameter or
result of a function value type (`*func(Foo) int`, `@func() [2]Foo`,
`*func(*([2]Foo))`) — at any depth of a type, or as a builtin's type operand —
or of an interface method, that a declaration's would be rejected for, is
rejected there. A generic declaration's own signatures are judged at the
declaration, a type parameter in them standing for no opaque type (§12
`gen.mono.check`); a call of a generic function, an instance of a generic
interface, a use of a generic alias (whose target is as if written there) and a
signature in a generic instance's structure judge only the parts that come from
their type arguments, as where the call, the instance or the use is written
(`type.opaque.pointer-to-embedding`). A method of a generic type is a generic
declaration too: each instance of the type compiles its methods, whose
signatures judge only the parts that come from the type arguments, as the
instance's body does. In an instance's body, a type counts as opaque only if it
is opaque both where its generic is written and where the instance is
instantiated: an opaque export that a type argument carries is not opaque there
when the instance is instantiated in that export's package's `.bn`, directly or
through another instance so instantiated.

## 7.13 Type Layout and Representation

The memory layout of every type — sizes, alignment, field offsets, and the
exact word layout of slices, the managed-allocation header, interface values,
and function values — is the cross-mode ABI contract and is specified in its own
section: **[§7.13 Type Layout & Representation](07b-type-layout.md)**.
