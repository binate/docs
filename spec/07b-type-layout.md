# 7.13 Type Layout and Representation

> **Status:** normative · **Maturity:** Stable (the cross-mode ABI contract)  
> **Rule-ID prefix:** `type.layout`  
> Part of Ch.7 ([Types](07-types.md)).

This section defines the in-memory **layout** of every type: sizes, alignment,
field offsets, and the exact word layout of slices, the managed-allocation
header, interface values, and function values. Layout is the **cross-mode ABI
contract**: compiled and interpreted execution share one heap and call each
other through function pointers, so they **shall** use byte-identical layout
(§7.13 `type.layout.keystone`). It is defined once, parameterized by the target
(`type.layout.target-info`), and used by every compiler backend, the
interpreter, and the runtime.

## Latitude

Each layout fact is classified (§3.1):

- **target-invariant** — fixed on every target: the composite **word counts**
  and **field orders** below, the struct padding/alignment **algorithm**, the
  rule that a managed-slice's first two words equal a raw slice.
- **target-parameterized** — a function of `TargetInfo`: every absolute byte
  size, offset, and alignment (all derive from `PointerSize`/`IntSize`/`MaxAlign`).
- **implementation-defined** — **byte order (endianness)**
  (`type.layout.byte-order`): fixed and documented per target, identical across
  modes. Currently little-endian on every target; `TargetInfo` carries no
  endianness field yet.
- **unspecified** — the contents of padding bytes (§7.13.3) and the data word of a
  non-capturing function value (§7.13.9 `type.layout.func-value`): only a
  reinterpretation of a value's bytes (`bit_cast`) can read them, and a program
  whose result depends on them is not portable (§2.1 `conf.program`; §21.5
  `behavior.unspecified`).
- **backend-private** — concrete type-representation spellings (e.g. LLVM
  `i8*`/`%Struct`), instruction selection, register allocation, calling-convention
  register choices, and binary/debug formats (Annex B).

## 7.13.1 The target description

`type.layout.target-info` — Layout is parameterized by a target description:

```
TargetInfo {
    PointerSize int    // bytes per pointer: 4 (32-bit) or 8 (64-bit)
    IntSize     int    // bytes per `int`/`uint`; equals PointerSize
    MaxAlign    int    // caps scalar alignment; typically == PointerSize
}
```

`SizeOf`, `AlignOf`, `FieldOffset`, and the struct-layout computation are
defined once over this description (the single authoritative layout used by every
backend, the bytecode interpreter, and the runtime). Below, `W` denotes `PointerSize` (the word size; `IntSize == W`).

`type.layout.max-size` — A type's size shall not exceed the maximum value of the
target's `int`, `2^(8W−1) − 1` bytes (`2^31 − 1` on a 32-bit target, `2^63 − 1` on
a 64-bit one): offsets and lengths within an object are `int` values, and `len` of
a byte array is its size (C implementations bound an object by `PTRDIFF_MAX` for the
same reason). A program that forms a larger type — a declared type, a variable's,
field's, element's or pointee's type, a generic instance's type argument (whether
or not the instance lays it out), or a `sizeof` / `alignof` operand — is rejected
(compile-time error); a type whose size depends on a type parameter is judged for
each instantiation the program names (§12.3 `gen.mono.check`). The bound is
target-parameterized: a type may be valid for a 64-bit target and too large for a
32-bit one.

## 7.13.2 Scalars

`type.layout.scalar` — Scalar sizes (bytes): `bool` = 1; `int`/`uint` = `W`
(target word size); `int8`/`uint8`/`char`/`byte` = 1, `int16`/`uint16` = 2,
`int32`/`uint32` = 4, `int64`/`uint64` = 8; `float32` = 4, `float64` = 8. A
scalar's natural alignment equals its size, **clamped to `MaxAlign`**. Thus on a
32-bit target with `MaxAlign` = 4, `int64` and `float64` are 8 bytes but align to
4. (`int`/`uint` align to `W`.)

## 7.13.3 Structs

`type.layout.struct` — A struct's fields are laid out in declaration order. Each
field is placed at the lowest offset, at or above the running offset, that meets
the field's alignment (inserting padding before it as needed). The struct's
alignment is the maximum field alignment (minimum 1). The struct's size is the
offset past the last field, rounded up to the struct's alignment (trailing
padding). An empty struct (no fields) has size 0. The field **order** and this
**algorithm** are target-invariant; the resulting byte offsets and sizes are
target-parameterized.

## 7.13.4 Arrays

`type.layout.array` — An array `[N]T` occupies exactly `N × SizeOf(T)` contiguous
bytes at stride `SizeOf(T)` (no inter-element padding); its alignment is `T`'s
alignment. A zero-length array has size 0. Contiguity and the stride
(`= SizeOf(elem)`) are target-invariant.

## 7.13.5 Raw slices

`type.layout.slice-raw` — A raw slice `*[]T` is **always 2 words**:

| Offset | Word | Field |
|--------|------|-------|
| `0` | 0 | `data` — raw pointer to the first element of the view |
| `W` | 1 | `len` — element count (target `int`) |

Size `2W`, alignment `W`. The `nil`/empty raw slice is `{null, 0}`.

## 7.13.6 Managed-slices

`type.layout.slice-managed` — A managed-slice `@[]T` is **always 4 words**:

| Offset | Word | Field |
|--------|------|-------|
| `0` | 0 | `data` — raw pointer to the **view** start |
| `W` | 1 | `len` — element count of the view (target `int`) |
| `2W` | 2 | `backing` — managed pointer to the backing allocation **start** (reference-counted; may differ from `data` after sub-slicing) |
| `3W` | 3 | `backingLen` — total backing element count (for destructor iteration) |

Size `4W`, alignment `W`. The **first two words are byte-identical** to a raw
slice — which is what makes the `@[]T` → `*[]T` decay (§7.6) a field extraction.
A length-0 managed-slice has no backing: `{null, 0, null, 0}` (§7.7).

`type.layout.slice-managed.backing` — The `backing` word records whether the
slice **owns** a reference-counted allocation. The backing is **owned** — its
`RefDec` frees it when the count reaches 0, running the element destructor across
`backingLen` (§18.2) — **iff** `backing` is **non-null** *and* the allocation's
reference count is a normal **positive** value. It is **unowned / immortal** —
`RefInc`/`RefDec` are no-ops and it is never freed — in either of two forms:

- **`backing == null`** (no managed header): the slice is either empty
  (`{null, 0, null, 0}`, §7.7) **or** a non-owning **view of effectively-immortal
  storage** — storage that outlives **every reference** to the slice — with a
  non-null `data`. The operational contract is purely lifetime-based: an unowned
  backing makes `RefInc`/`RefDec` no-ops and is never freed (§18.2 `mem.immortal`),
  and it does **not** require the storage to be static, read-only, or in a program
  image. Immortal static read-only data — a compiled `@[]readonly char` literal
  (the environment-lifetime note below) — is the **canonical example, not the
  definition**: the same mechanism represents any effectively-immortal storage, and
  on a target with no read-only-data section it is how such data is held at all.
  Soundness rests on the borrow discipline (§18.1 `mem.managed-vs-raw`, §18.7
  `mem.raw-uaf`): a null backing is a borrow carried in a managed slice's owning
  slot, so — the reference-count machinery being inert — the **producer** must
  guarantee the referent outlives every reference, exactly as for a raw borrow.
- **`backing != null` carrying the immortal sentinel**: the backing is a
  **static-managed** allocation whose `{refcount, free_fn}` header (§7.13.7) holds
  the deeply-negative `STATIC_REFCOUNT` sentinel, so the refcount operations
  short-circuit on the negative count (§18.2 `mem.immortal`).

Consequently a **null backing does not imply an empty slice** (a non-empty view of
effectively-immortal storage also has an unowned backing), and an unowned backing
may be **null *or* a sentinel allocation**. Because an unowned backing's `RefDec`
never reaches 0, its element destructor never runs — so any **managed** elements
held by such a backing must themselves be immortal.

> _Environment-lifetime of a `@[]readonly char` literal._ A `@[]readonly char`
> string/char-slice literal lives **at least as long as its environment**, and its
> `backing` form realizes that lifetime — which **differs by execution mode**. This
> is an accepted mode-specific realization, **not** marshalling or a layout
> divergence (§19.3 `exec.contract.layout`): the 4-word layout and the
> reference-counting mechanism (§18) are identical in both modes, and the value is
> self-describing (its own `backing` + refcount govern `RefInc`/`RefDec`).
>
> - **Compiled** — the environment is the program image, so the literal is
>   **immortal**: `{data, len, null, len}` (a null-backing view of immortal static
>   read-only data; `data` non-null, `backingLen == len`).
> - **Interpreted** — the environment is the **VM instance**, which **interns** the
>   literal and **holds a reference** to it. The backing is therefore a normal
>   **owned** allocation (non-null, positive refcount, `backingLen == len`): the
>   literal is created once and lives at least as long as the VM, independent of any
>   user reference.
>
> **Exchanging** a **managed** reference to such a literal **across environments**
> is safe (the holder's refcount keeps it alive) — including between distinct VM
> instances, possibly routed through compiled code. The one unsafe case is a **raw**
> `*[]readonly char` borrow retained **outside its originating environment** — e.g.
> past the VM instance's teardown — which is ordinary borrow-misuse (Ch.21), not a
> defined cross-mode guarantee.

## 7.13.7 The managed-allocation header

`type.layout.header` — Every managed allocation is prefixed by a **2-word header
at a negative offset** from the payload pointer:

| Offset | Field |
|--------|-------|
| `-2W` | `refcount` — the reference count |
| `-W` | `free_fn` — the deallocation function (allocator-chosen) |

Header size `2W` (16 bytes on a 64-bit target, 8 on a 32-bit target). There is
**no destructor pointer** in the header: a value's destructor is statically
known per type and is supplied at each `RefDec` site, not stored with the object
(interface/closure drop information lives in the relevant vtable; Ch.18).
`free_fn` is the deallocation step, distinct from the destructor (the per-type
destructor logic; Ch.18).

`type.layout.immortal` — Static (immortal) managed data carries a reserved
**sentinel** reference count (a deeply negative value); `RefInc`/`RefDec`
short-circuit on a negative count, so immortal data is never freed (Ch.18). This
lets static data be referred to through managed pointers without ever being
destroyed.

## 7.13.8 Interface values

`type.layout.iface-value` — An interface value (raw `*Iface` or managed `@Iface`)
is **always 2 words**:

| Offset | Word | Field |
|--------|------|-------|
| `0` | 0 | `data` — the held value / managed pointer (the managed form reference-counts it) |
| `W` | 1 | `vtable` — the dispatch table |

Size `2W`, alignment `W`. The vtable begins with an offset-0 **"any-block"** — the
block every interface vtable shares (the fixed-offset upcast target, §11.6) —
holding the destructor handle (the "dtor-first" convention) and a **`*TypeInfo`**
pointer to an RTTI record (§7.13.14) — the concrete type's, or for a box made from
a raw pointer to an object of a declared named type (§11.12 `iface.assert.origin`)
that type's raw-origin variant's, whose canonical record is the type's own;
methods follow (Ch.11, Annex B). The `*TypeInfo` is what a **type assertion**
reads to recover the dynamic type (§11.12 `iface.rtti`). Every **nested**
sub-vtable (a parent's block inside a descendant's vtable, §11.6) carries the
**same concrete-leaf-type** `*TypeInfo` and destructor — the any-block identifies
the value's *dynamic (concrete)* type, not the interface the sub-vtable dispatches
— so an assertion or type switch recovers the concrete type however far the value
has been upcast.

## 7.13.9 Function values

`type.layout.func-value` — A function value (raw `*func` or managed `@func`) is
**always 2 words**, but in the **opposite field order** to an interface value:

| Offset | Word | Field |
|--------|------|-------|
| `0` | 0 | `vtable` — `{dtor, call, call_packed}` (slot 0 destructor, null when there is nothing to destruct; slot 1 the callable shim; slot 2 the same call taking its argument slots from an array, the entry for a call of more than seven slots and for the bytecode interpreter's calls of compiled code — ABI specification §3.1 `abi.dispatch.seam`, §3.5 `abi.dispatch.cross-mode`) |
| `W` | 1 | `data` — the context word `call` receives: a capturing value's closure record; unspecified for a non-capturing value (§10.9 `func.lit.noncapturing`). The managed form reference-counts it when it is not null. |

Size `2W`, alignment `W`. This `{vtable, data}` order is the **reverse** of the
interface value's `{data, vtable}` — a deliberate ABI asymmetry that every mode
must observe.

> _Note (ABI hardening — implementation)._ This field order, and the interface
> value's, are currently encoded as fixed indices in the IR-gen and backends
> rather than as named offset helpers in the shared layout layer (unlike the
> slice and header offsets). Compiled and interpreted modes agree by convention;
> hardening the orders into shared helpers is a tracked follow-up
> (`type.layout.funcval-order-hardening`; Annex C). The orders stated
> here are the normative contract regardless.

> _Note._ A function-value vtable carries **no** `*TypeInfo`: function values are
> not type-asserted (only interface values are; §11.12). RTTI lives only in
> interface vtables (§7.13.8, §7.13.14).

## 7.13.10 Transparent wrappers

`type.layout.transparent` — `readonly T`, an alias of `T`, and a named-distinct
type over `T` are **layout-identical** to `T`: same size, alignment, and field
offsets. `SizeOf`, `AlignOf`, `FieldOffset`, and the struct-layout computation
see through all three wrappers, in any order and to any depth, and give the same
results as for `T`. The wrappers introduce no representation change (§7.3, §7.11).

## 7.13.11 Aggregate parameter passing

`type.layout.byval-cutoff` — An aggregate value (struct, array, slice,
managed-slice, function value, or interface value) passed as a parameter is
passed **by value**: the callee observes its own copy. It travels as the
target's **platform C calling convention** passes an aggregate of its size and
alignment, so a by-value aggregate crosses to and from C code unchanged. An
aggregate of **at most 16 bytes** travels in registers where the platform
convention puts it there; one **larger than 16 bytes** travels as the platform
passes a large aggregate — in stack memory (x86-64), split across registers and
the stack (arm32), or as a pointer to a copy (aarch64). Sizes are measured with
the target-aware `SizeOf`, after peeling transparent wrappers. This is a single
layout fact that IR-gen and every backend must agree on; the ABI specification
gives the per-target rules.

## 7.13.12 Byte order

`type.layout.byte-order` — The byte order (endianness) of multi-byte scalars is
**implementation-defined** (§21.4 `behavior.impl-defined`): an implementation
**shall** fix and document a single byte order per target, and — where both modes
exist — its compiled and interpreted modes **shall agree** on that order
(§7.13.13 `type.layout.keystone`). Byte order is observable through `bit_cast` and
the representation-introspection built-ins (Ch.15), so a per-target choice that
disagreed across modes would be a conformance violation.

The current implementation fixes byte order as **little-endian** on every target,
and `TargetInfo` (§7.13.1 `type.layout.target-info`) carries **no** endianness
field. A complete, target-parameterized layout description (needed to describe a
big-endian or cross-endian target) requires adding an endianness field to
`TargetInfo`; doing so — and adding big-endian support — is a tracked
implementation follow-up (Annex C), not yet done.

## 7.13.13 The cross-mode agreement requirement

`type.layout.keystone` — *(normative; the master ABI invariant)* A conforming
implementation's compiled and interpreted modes **shall** use byte-identical
layout for every type on a given target — every word count, field order, size,
offset, alignment, the header layout, and the by-value cutoff above. Because
compiled and interpreted code share one heap and pass values across the mode
boundary without marshalling (Ch.19), any divergence silently corrupts data.
High-level slice and array operations lower to primitive load/offset sequences
that **encode** this layout (data pointer = word 0, length = word 1, element
stride = `SizeOf(elem)`), so a backend cannot independently choose a different
representation. This requirement is the reason layout is a language-level
contract rather than a backend decision (Ch.2, Annex B). It applies equally to the
type-information record below (§7.13.14), which is likewise shared across modes.

## 7.13.14 Type-information (RTTI) record

`type.layout.typeinfo` — Each concrete type that can appear as the dynamic type of
an interface value has one static **`TypeInfo`** record, referenced by the
`*TypeInfo` pointer in every interface vtable's any-block (§7.13.8). It is the
substrate for **type assertions and type switches** (§11.12 `iface.rtti`) and, as
a later phase, for the reflection type-metadata surface (§20.3) — the KIND
discriminator and struct field table below are its first installment. A `TypeInfo`
carries:

| Field | Meaning |
|-------|---------|
| identity | a per-type token; a concrete assertion tests **equality** of the target's `TypeInfo` and the scrutinee's **canonical** one (below; pointer-equality *within* a mode) — the equality *result*, not any particular address, is what is observable |
| destructor | the type's destructor handle (the same one the vtable any-block holds) |
| size, align | `SizeOf`/`AlignOf` of the type (the target's values) |
| name | the type's name, as a `*[]readonly char` into static storage |
| kind | a coarse **KIND** discriminator (values pinned below) telling a reflective reader how to interpret a value's bytes; the exact width comes from `size` (or a field's size) |
| fields | for a struct, its field table — one entry per field carrying the field's name, byte offset, KIND, and size; a reference to a further `TypeInfo` (the field type's own record for a struct field, the **element** type's record for an array/slice field, or the **pointee**'s record for a pointer field — null when there is none or it is not a struct); and, for an array/slice/pointer field, the **element** (or pointee) KIND and size (so a reflective reader can walk the elements, or follow the pointer). Empty for a non-struct |
| element | for a pointer, array or slice type, the same three facts a field of that type carries: the **pointee**'s or **element**'s KIND and size, and a reference to its `TypeInfo` when it is a struct (else null) — so a reflective reader follows a boxed value of a named pointer type (§11.4 `iface.construct.named-pointer`) to its pointee, as it does a pointer field. Empty for any other type |
| canonical | a reference to the record of the dynamic type of a box carrying this record — the record itself, except for a raw-origin variant's (below), which names its type's own. It is the record a concrete assertion compares and a reflective reader of the boxed value reads |

The **KIND** values are a cross-artifact contract — the compiler emits them and
stdlib readers (`pkg/builtins/reflect`, `pkg/stdx/fmt`) match them — so, like the
`iropcode` enum, they are **pinned here and MUST NOT be renumbered**: `0` other,
`1` int (signed), `2` uint (unsigned; incl. `char`/`uint8`), `3` float, `4` bool,
`5` string (a `char`-slice), `6` struct, `7` array, `8` slice (non-`char`),
`9` pointer, `10` interface, `11` function. (A bare `char`/`uint8` field is `uint`
— a number, like Go `byte`; a `char`-slice is `string` — text.)

A box of a `readonly` object of a named type `T` (§11.12 `iface.assert.readonly`)
has `T`'s **readonly variant** as its dynamic type, a type of its own here: its
record has `T`'s contents under the name `readonly <T>`, and its vtables are
`T`'s under the variant's identity. A box made from a raw pointer to an object of
a declared named type `T` (§11.12 `iface.assert.origin`) carries `T`'s
**raw-origin variant** — of `T`'s readonly variant, for a readonly object: a
record with that type's contents, and vtables only for the impls a raw pointer
may supply. Its dynamic type is still that type, whose record the variant's names
as its canonical one, so the record a concrete assertion compares and reflection
reads does not depend on how a box was made, and "exactly one `TypeInfo` per
type" below counts canonical records.

There is **exactly one** `TypeInfo` per type **program-wide** (not per module) so
that the **result** of an identity comparison **agrees across compiled and
interpreted execution** — the record is part of the cross-mode agreement contract
(§7.13.13 `type.layout.keystone`; `conf.cross-mode.scope`, §2.4). Each engine may
use its own native `TypeInfo` for a type and compare by pointer-equality *within*
its mode (the same self-describing-handle model as vtable and function-value
handles, §19.4); it is the boolean *result* that must coincide, not a shared
address. The record's exact field order is **informative** (Annex B); normative are
its contents and the cross-mode agreement of every assertion result. Interface
**satisfaction** is *not* carried in `TypeInfo` — see `type.layout.satisfaction`.

> _Note (name-less types; Provisional — implemented,
> `proposal-slice-type-identity`)._ A type with **no nominal identity** — a slice,
> any other unnamed composite (unnamed struct / array / function type), a pointer, or
> an interface value (the pointee of `&g` for `g @Getter`) — can
> still be **boxed** into `any` (`conv.assignable` case 7), so it too needs a
> well-formed any-block, and boxing one produces a **valid** `TypeInfo` (not a
> half-built box). **Slices** carry a **distinct structural** `TypeInfo` per slice
> spelling — keyed on `{ managed | raw, element-readonly?, element-type }`, so
> `@[]char` and `*[]int` compare unequal — the identity behind the slice assertion
> targets of §11.12 `iface.assert.slice`. The **other** name-less types (struct /
> array / function, pointer, interface value) carry an opaque record: no assertion
> target can name them (§11.12 `iface.assert`), so a concrete assertion over such a
> box is a **guaranteed miss** that falls to `default`, never a crash — and an
> interface target misses an interface-value dynamic type too (`.(*Getter)` names the
> interface, not the boxed `*Getter` value; only `*any` / `@any` matches). A named
> wrapper recovers one (`type GetterRef *Getter`, boxed by its address, asserted
> `.(*GetterRef)`). The record **layout
> is unchanged** in every case: a slice's `name` field is its structural spelling,
> its destructor the slice's element-drop.

`type.layout.satisfaction` — Interface **satisfaction** (which interfaces a type
implements) is resolved through a **distributed registry** keyed on
`(concrete type, interface)`, **not** a table inside `TypeInfo`. Because `impl`
declarations may live in **any** package (no orphan rule, §11.8
`iface.crosspkg.no-orphan`), no single translation unit — not even the type's
defining package — sees a type's **complete** impl set, so a per-type satisfaction
table cannot be built. Instead **each `impl T : I` site** emits a satisfaction
entry for `I` **and every transitive ancestor of `I`** (computable there from `I`'s
extension declaration, §11.6), mapping `(T, K)` to the corresponding sub-vtable
`vtable(T, K)`; entries are `weak_odr`-deduplicated exactly like the `(T, I)`
vtables they reference. An impl that binds a read-only receiver (`*readonly T`,
`@readonly T` or `readonly T`) emits the same entries for `T`'s readonly variant
(§7.13.14), mapping to the variant's vtables; no other impl does (§11.12
`iface.assert.readonly`). An **interface** assertion `x.(K J)` looks up
`(dynamic-type, J)` in this registry and, on a hit, forms `{data, vtable(T, J)}`
(§11.12 `iface.rtti`). The registry's search structure is **informative** (Annex B);
normative is that its lookup **result agrees across modes** (§2.4) and covers
exactly the satisfaction relation (`iface.impl.nominal` + `iface.extend.transitive`).
