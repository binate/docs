# 11. Interfaces, impl, and Self

> **Status:** mixed · **Maturity:** language rules Stable (except §11.12 `iface.assert.slice` and §11.4 `iface.construct.value-borrow`, both Provisional — implemented, design may still change); implementation-conformance mixed (the CRITICAL dispatch defects are resolved; a MAJOR alias-receiver hold (§11.3) and the 32-bit-ARM platform gap (§11.11) remain)  
> **Rule-ID prefix:** `iface`

Binate interfaces are **nominal**: a type satisfies an interface only through an
explicit, separate `impl` declaration — there is no structural/duck typing. This
chapter covers interface declarations (§11.1), interface values (§11.2), `impl`
and satisfaction (§11.3), constructing an interface value (§11.4), `any`
(§11.5), interface extension (§11.6), aliases (§11.7), cross-package rules
(§11.8), the `Self` type (§11.9), the primitive-impl carve-out (§11.10),
dynamic dispatch (§11.11), and type assertions and type switches (§11.12).

## 11.1 Interface declarations

`iface.decl` — An interface is declared at **package scope** as `interface Name
{ method-signatures }`. There is **no** `type X interface { … }` form and **no**
anonymous interface type. Each element is a method **signature** — a name and a
`Signature` (§10), with no receiver and no body; method names must be unique. A
signature's parameter and result types may reference the interface being
declared and may use `Self` (§11.9). An empty body is allowed (§11.5).

```
InterfaceDecl    = "interface" identifier [ TypeParams ] [ ":" InterfaceList ] "{" { MethodSig ";" } "}"
                 | "interface" identifier [ TypeParams ] "=" TypeName ;   (* alias — §11.7 *)
MethodSig        = identifier Signature ;
```

## 11.2 Interface values

`iface.value.spelling` — An interface used as a **value** is written `*Iface`
(raw) or `@Iface` (managed); a **bare interface name is not a usable value type**
(`var s Iface` is an error directing to `*Iface`/`@Iface`). A bare interface name
appears only in an interface-value type, an `impl` clause, an alias, or an
extension clause (§7.10).

`iface.value.repr` — Both forms are **two words** `{data, vtable}` (§7.13
`type.layout.iface-value`); the managed `@Iface`'s data pointer is
reference-counted (it needs destruction). Interface-value type identity is
**nominal** — two interface-value types agree iff they wrap the same interface
(same package and name) and have the same kind.

`iface.value.no-readonly-slot` — There is no inner `readonly` slot on an
interface value (no `*readonly Iface`). An outer `readonly @Iface` / `readonly
*Iface` is a read-only **handle** view of the whole value (the ordinary
`readonly` modifier wrapping the value type; §7.11); read-only **dispatch** is
expressed through `readonly` receivers in the impl (§11.3). A pointer *to* an
interface value (`@(*Iface)`, etc.) follows ordinary pointer rules.

## 11.3 `impl` declarations and nominal satisfaction

`iface.impl.form` — An `impl` declaration is `impl R : I, J, …` — the keyword, a
single receiver type `R`, a colon, and a non-empty comma-separated interface
list. It has **no body** and declares no methods (methods are declared
separately, Go-style); it is a relational assertion that the receiver shape `R`
itself satisfies each listed interface: as a type argument, `impl *P : I` makes
`*P` satisfy `I`, not `P` or `@P` (§12.4 `gen.satisfy`), while an interface value
is constructed through it from a `P` or `@P` source by receiver smoothing (§11.4).
`R` may be any of the five receiver shapes
(`T`, `*T`, `*readonly T`, `@T`, `@readonly T`; §10.4) and must reduce to a
**named** type (or, in `pkg/builtins/lang`, a universe primitive; §11.10). For a
**generic** type, `R` **binds** the type's parameters and the interface list may
reference them — a **parameterized-receiver impl** (`impl *Cursor[T] :
Iterator[T]`; §12.1 `gen.impl.generic-recv`).

`iface.impl.unique` _(Constraint)_ — An interface may appear only once in an
`impl`'s interface list: `impl R : I, I` is an error, as is `impl R : I, A` for
an alias `A` of `I` (§11.7 `iface.alias`). A parameterized-receiver impl's list
is checked at the impl, where a repeat whatever its type arguments is an error
(`impl *R[K] : Tag[K], Tag[K]`), and as each instance of it has it, its binders
bound to the instance's type arguments (§12.3 `gen.mono.check`):
`impl *Box[K] : Tag[K], Tag[int]` is an error for `Box[int]` only.

`iface.impl.nominal` _(Constraint)_ — Satisfaction is **nominal and explicit**: a
type satisfies an interface **only** if a matching `impl` is declared. Having all
the right methods is never sufficient on its own — there is no duck typing. (The
sole universal interface is `any`, which needs no impl; §11.5.)

`iface.impl.coverage` _(Constraint)_ — For each listed interface `I`, `R`'s named
type must provide a method of the same name for **every** method in `I`'s full
method set (its own methods plus all inherited from extended parents; §11.6).
The provided method matches iff, after dropping its leading receiver, the
non-receiver parameter and result counts are equal, each type is **identical**
to the interface method's corresponding type with `Self` substituted by the type
it stands for in the impl (§11.9 `iface.self`), and both agree on whether the
final non-receiver parameter is **variadic** (§10.3 `func.variadic.identity`). The
impl method's declared receiver kind must be reachable from `R`'s declared
receiver kind by the same safe-direction smoothing as a method call (§10.5),
except that an impl on a **value** receiver (`T`, `readonly T`) cannot use a
method with a raw-pointer receiver (`*T`, `*readonly T`): the impl has no value
whose address a call could take. Such a type writes `impl *T : I`. Where
a parameterized `impl`'s receiver or interface list holds an array length that
depends on its binders, the coverage is checked for each instance of it, with the
length known (§12.3 `gen.mono.check`): `impl *Box[K] : Eq[[sizeof(K)]uint8]`,
with `func (b *Box[K]) eq(o [8]uint8) int`, covers `Eq[[8]uint8]` for
`Box[int64]` and is an error for `Box[int32]`.

> _Note._ Since `Self` is the receiver type, a method satisfies a `Self`-using
> interface for one receiver shape: `Compare(o P)` serves `impl P : Comparable`,
> `Compare(o *P)` serves `impl *P : Comparable`, and one type cannot have both
> impls. A method returning a `Self` value (`Clone() Self`) belongs on `impl P`:
> on `impl *P` it returns a `*P`.

> _Open / known gap (MAJOR)._ An `impl` whose receiver is a **type alias** (e.g.
> `type AB = *Box; impl AB : Getter`) is **rejected** ("impl receiver must be (a
> wrapper around) a named type"). This is a deliberate hold, not merely a missing
> peel: peeling the alias so the impl type-checks currently produces a **runtime
> SIGSEGV** at dispatch (the vtable/closure lowering does not peel the alias), so
> rejecting is the safe behavior until that is fixed (`iface.impl.alias-receiver`;
> Annex C). A parallel hold applies to **method values** on an alias
> receiver (Ch.10); the two are the same underlying alias-peeling gap, not an
> `impl`-only case.

## 11.4 Constructing an interface value

`iface.construct.no-implicit` — Constructing an interface value from a
non-interface source admits **no implicit copy** and **no implicit `box`**; the
source must be pointer-shaped (`*T` or `@T` — a pointer **type**, not a named type
defined over one, `iface.construct.named-pointer`), with any required conversion
written explicitly. (Rationale: an interface value can outlive its source, so the language
refuses to silently capture a reference or copy.) Whether `*T`/`@T` may construct a
given `*Iface`/`@Iface` is **impl-gated** (§11.3). The **one** relaxation is an
implicit *address-of* when a **value** source constructs a **raw** `*Iface`
(`iface.construct.value-borrow`, Provisional); a **managed** `@Iface` is never
constructed implicitly (the source must be `@T`, or an explicit `box(t)`).

`iface.construct.managed` — A `@T` constructing a `@Iface` takes its **own**
reference (the interface value's data slot is reference-counted; Ch.18). A `@T`
may instead construct a raw `*Iface` (a borrow — no reference taken). A **raw
`*T` cannot construct a `@Iface`** (it would invent a reference count).

`iface.construct.box` — A **value**-typed source must be made pointer-shaped
first: write `&t` (a `*T` borrow) to construct a `*Iface`, or `box(t)` (which
heap-allocates a managed copy, yielding `@T`; §15) to construct a `@Iface`. For a
raw `*Iface`, the `&t` may be left **implicit** in the positions
`iface.construct.value-borrow` (Provisional) permits; the `box(t)` for a `@Iface` is
always explicit.

`iface.construct.named-pointer` — A **named type over a pointer or an interface
value** (`type H @Node`, `type PS *S`, `type X @J`) is a **value** type for
construction, as every named type is: only a pointer *type* (`*T` / `@T`, possibly
behind an alias or `readonly`) is pointer-shaped. A value `h` of type `H` constructs a
raw `*I` / `*any` through the implicit borrow (`iface.construct.value-borrow`: `&h` for
an addressable `h`, a temporary otherwise), and a managed `@I` / `@any` only from
`box(h)`; widening a bare `h` into a managed interface value is a compile error, as is
`cast(*I, h)` / `cast(@I, h)`, as for any value. Either way the interface value's data
word points at an `H` object and its dynamic type is `H` (§11.12): `.(@H)` / `.(*H)`
recover that object, `.(H)` copies the `H` out, and `H`'s value-receiver
methods are called with the `H` loaded from it. To box the pointee instead, convert
first: `cast(@Node, h)` (or `var n @Node = h`, §7.3 `type.named.assignability`) gives
an `@Node`, whose dynamic type is `Node`. (`H` has only its own impls, never its
pointee's — §7.3 `type.named.methods-not-inherited`.) A raw interface value built from
a named pointer variable borrows the **variable**, not its pointee, so it dangles once
the variable does (§18.7 `mem.raw-uaf`).

`iface.construct.value-borrow` — A **value**-typed source (not `*T`/`@T`)
constructing a **raw** `*Iface` (including `*any`) is admitted via an **implicit
borrow** — so `fmt.Print("hi", 42)` and `Opts{Any: v}` need no explicit `&`. It
applies only to a genuinely value-typed source; a `*T`/`@T` source is unchanged
(`iface.construct.managed` — a borrow, no reference taken). Two cases:

- An **addressable** source (an lvalue — a variable, field, or element) borrows by
  an implicit **address-of**: `Opts{Any: x}` is exactly `Opts{Any: &x}` — the same
  `*T` borrow, lifetime, and use-after-free contract (§18.7 `mem.raw-uaf`), in
  **any** position an explicit `&x` is permitted. A composite literal, or a field
  or element of one, is addressable and borrows the same way — so, like its
  explicit `&`, it is rejected in a storing position (§13
  `expr.composite.addr-store`), and in a local `var` / `:=` initializer the literal
  lives as long as the binding (§13 `expr.composite.lifetime`).
- A **non-addressable** source (a literal, an expression, a call result, a
  function name, or a generic function's instance — §10.9 `func.ref.decay`) is
  **materialized into a temporary** and borrowed. Because a temporary is released
  at the **end of its statement** (§18.4 `mem.temporary`), this is permitted
  **only** where the borrow cannot outlive it: an **argument** position, or a
  **local `var`/`:=` initializer**, alone or in a `var ( … )` group (the temporary
  co-scopes with the new binding). In a position that stores into a location
  outliving the statement — an **assignment**, a **field or element store**, a
  **`return`**, or the initializer of a named **package-level `var`** (which runs as
  an assignment in the init function, §17 `prog.init.vars`) — it is a
  **compile error** (a stack temporary would dangle at the statement's end); such a
  store must name a longer-lived source, or `box(t)` for a heap copy.

Construction **borrows; it does not copy** (unlike Go's interface conversion): a
stored raw interface value observes later mutations of its source and — being a raw
borrow — dangles if it outlives that source (§18.7). A **managed** `@Iface` from a
value is **never** implicit; it requires explicit `box(t)` (`iface.construct.box`),
since an implicit managed box would be a hidden heap allocation.

> _Provisional — implemented; the design may still change
> (`proposal-implicit-any-borrow`)._ The enabling "boxing" half of the `fmt`
> library's `...*any` form (§15.7 note, §10.3);
> its dual is the slice/scalar **recovery** in a type switch (§11.12
> `iface.assert.slice`). Because the implicit lvalue borrow carries **no visible
> `&`**, an escaping raw interface value built from a local is a use-after-free that
> reads like value construction — a `bnlint` rule should flag it (the compiler emits
> no such diagnostic; unused/dangling detection is a lint concern, not a compiler
> one).

## 11.5 The empty interface `any`

`iface.any` — `any` is the single predeclared **universal** interface (an
interface with empty package and name and no methods). It is used only as `*any`
or `@any` (a two-word interface value, **not** `void*` — the opaque byte pointer
is `*uint8`; §7.8). Bare `any` is rejected as a value type, except in a generic
constraint position, where it means **no constraint** (§12).

`iface.any.universal` — `any` is satisfied by **every** type with **no `impl`
required**, and any interface value upcasts to `*any`/`@any`. A *user-declared*
empty interface (`interface Empty {}`) is, by contrast, a **distinct nominal**
interface that **still requires an explicit `impl`** — zero methods does not mean
"anything fits" (Binate interfaces are nominal, not structural; `iface.impl.nominal`).

## 11.6 Interface extension

`iface.extend` — An interface may **extend** one or more others:
`interface X : P1, P2 { own-methods }`. `X` is a **distinct** interface whose full
method set is the recursive concatenation of each parent's full method set
(preorder, declaration order) followed by `X`'s own methods, deduplicated by
name. The ancestor graph must be acyclic (self-extension is an error), and a
method appearing in two ancestors with **conflicting** signatures is an error
(same-name, same-signature through a common ancestor is allowed — a harmless
diamond). Every interface implicitly extends `any`.

`iface.extend.transitive` — A single `impl R : Child` **transitively** satisfies
all of `Child`'s ancestors: `*R`/`@R` may be used wherever an ancestor interface
value is expected, and ancestor methods dispatch.

`iface.extend.upcast` — A descendant interface value **upcasts** to an ancestor
interface value (`*Child` → `*Parent`, `@Child` → `@Parent`) as a static,
compile-time-known, nominal relation (the **upcast** needs no runtime query; the
opposite **downcast** direction — narrowing a value back to a descendant
interface or a concrete type — is a runtime **type assertion**, §11.12). The
upcast preserves the data pointer and adjusts only the vtable pointer to the
ancestor's nested sub-vtable. Upcasting is admitted only when the source
interface is a (transitive) descendant of the target.

## 11.7 Interface aliases

`iface.alias` — `interface X = Y` declares `X` as an **alias** that is the
**same** interface as `Y` (the same interface object, method set, and identity);
`impl T : X` is indistinguishable from `impl T : Y`, and a method dispatches
through either name. This is distinct from `interface X : Y {}` (§11.6), which
declares a **new** interface extending `Y`. A regular `type X = Y` alias may not
name an interface on its right-hand side; `interface X = Y` is the only
interface-aliasing form.

`iface.alias.generic` — An interface alias may declare **type parameters**
(§12.1 `gen.typeparams`): `interface A[P₁, …] = I` declares no interface, and an
instantiation `A[A₁, …]` **is** the target `I` with each type parameter replaced
by its type argument — the same interface as that instance written out, wherever
an interface is named: an interface-value type, an `impl` clause, an extension
clause, a constraint, an alias's target. For `interface A[T any] = Getter[T]`,
`A[int]` is `Getter[int]`, and `impl *S : A[int]` is `impl *S : Getter[int]`; the
target may fix or reorder the parameters (`interface IntKeyed[V any] = Map[int,
V]`), as a generic type alias's may (§12.2 `gen.instantiate.alias`). The target is
checked where the alias is declared, as a generic declaration's types are: a type
argument built from the alias's type parameters must satisfy its constraint there
(§12.4 `gen.satisfy`). An alias that reaches itself with no interface declared in
between (`interface R[T any] = Getter[*R[T]]`) is an invalid recursive alias. As
for any generic, the alias's name without type arguments names no interface (§12.2
`gen.instantiate`).

## 11.8 Cross-package interfaces and impl placement

`iface.crosspkg.no-orphan` — There is **no orphan rule**: an `impl R : I` may be
declared in **any** package that has both `R` and `I` in scope — `R`'s package,
`I`'s package, or a third package. Duplicate `impl R : I` declarations across
packages are permitted; each emits a vtable under a canonical name keyed on the
`(R, I)` pair (with `weak_odr` linkage), and the linker keeps one. (This nominal
+ explicit model with vtable deduplication is what stands in for an orphan rule.)

`iface.crosspkg.method-package` _(Constraint)_ — A **method** may be declared
only in the package that defines its receiver's named type ("cannot define
methods on types from other packages"; §7.3). This is independent of where an
`impl` lives — the `impl` may be in any package, but the methods it relies on
must have been declared in `R`'s defining package.

`iface.construct.visible-impl` _(Constraint)_ — At each interface-value
construction site the checker requires a **visible** matching `impl` (in the
current package or transitively imported); otherwise it is a compile error. An
`impl` only a package's `.bn` declares is package-private (§16.4 `pkg.export`):
it is visible only in that package's `.bn` files, not in another package or in
the package's own `.bni` (§16.5 `pkg.bni.self-contained`).

## 11.9 The `Self` type

`iface.self` — Within an interface method signature, **`Self`** denotes the
implementing type. It is valid **only** there (in parameter and result types,
including inside composite types such as `*Self`, `@[]Self`, `(Self, Self)`) — not
in the receiver position, not in an extension parent list, and nowhere outside an
interface declaration. In an `impl R : I`, `Self` stands for the receiver type
`R` with only an outer `readonly` dropped — `P` for `impl P : I` and for `impl
readonly P : I`, `*P` for `impl *P : I`, `*readonly P` for `impl *readonly P : I`,
`@P` for `impl @P : I` — and the impl method's signature must match with every
`Self` substituted by it (§11.3 `iface.impl.coverage`).

`iface.self.object-safety` _(Constraint)_ — A method whose interface signature
mentions `Self` in any non-receiver position is **object-unsafe**: it **cannot be
called through an interface value** (a compile error directing to a generic
constraint). `Self`-using methods are a generic-only capability — reachable only
where the concrete type is statically known, so the constraint-method call can
substitute `Self` (§12). An interface value of such an interface may still be
held, stored, and passed; only the `Self`-using method cannot be dispatched
through it.

`iface.self.constraint` _(Constraint)_ — Where `Self` itself is a type argument in
a method signature of an interface `I` (`*Box[Self]`, for `type Box[T C]`), it
satisfies the constraint `C` iff `I` is `C` or extends `C`, directly or
transitively (§11.6) — as a type parameter whose constraint is `I` would (§12.4
`gen.satisfy`). This is decided once, at the declaration of the interface that
declares the method, and holds in every interface that inherits it. For a generic
interface it is decided with the interface's type parameters abstract: in
`interface G[U any] : Eq[U] { Put(b *B[Self]) int }`, with `interface Eq[T any]`
and `type B[T Eq[int]]`, `Self` does not satisfy `Eq[int]`, not even for
`G[int]`. Where an array length that depends on those type parameters takes part,
it is decided for each instance the program names, `Self` bounded by that
instance, with the length known (§12.3 `gen.mono.check`): in
`interface I3[U any, X any] : Eq[[sizeof(U)]uint8] { m(x *K[Self, X]) int }`,
with `type K[T Eq[[sizeof(X)]uint8], X any]`, `Self` satisfies `K`'s constraint in
`I3[int64, int64]` and not in `I3[int64, int32]`. A type built from `Self` is
judged by `gen.satisfy` like any other:
`W[Self]` satisfies `C` through a parameterized `impl W[K] : C`, and `*Self`
satisfies no constraint but `any`.

> _Note._ An implementing method spells each such instantiation with the type
> `Self` stands for (`*Box[P]` for `impl P : I`, `*Box[*P]` for `impl *P : I`;
> §11.3 `iface.impl.coverage`), and that instantiation is checked where the method
> is declared, like any other (§12.4).

## 11.10 The primitive-impl carve-out and canonical interfaces

`iface.canonical.carveout` — Exactly one package, **`pkg/builtins/lang`** (§20.1),
may declare methods and impls on the universe primitives (`int`, the sized
integers, `bool`, `float32`, `float64`); no other package may. It provides the
**canonical interfaces**:

| Interface | Methods |
|-----------|---------|
| `Stringer` | `String() @[]char` |
| `Comparable` | `Compare(other Self) int` |
| `Orderable : Comparable` | (adds none — asserts a total order) |
| `Hashable : Comparable` | `Hash() uint` |

Each of the 13 primitive scalar types implements `Stringer`, `Orderable`, and
`Hashable` (and `Comparable` transitively). The table above is the normative
statement of these signatures until §20.1 is authored — §20.1 (`pkg/builtins/lang`)
will become the normative home for the canonical-interface signatures, with this
section naming them and the carve-out. (Verified against
`ifaces/core/pkg/builtins/lang.bni`.)

`iface.canonical.auto-available` — Calling a canonical **method** on a primitive
(`x.String()`, `x.Compare(y)`) requires **no import** — the compiler force-loads
`pkg/builtins/lang` so the impls attach to the primitive types. Naming the
interface **type** (`*lang.Stringer`) still requires importing the package.

> _§20.1._ The canonical floating-point `Compare` implements the IEEE total order
> — every `NaN` sorts above `+Inf` and all `NaN` compare equal, and `-0.0 < +0.0`
> — and `float` `Hash` canonicalizes `NaN`, so it is consistent with
> `Compare`-equality.

## 11.11 Dynamic dispatch

`iface.dispatch` — A method called through an interface value is dispatched
**dynamically**: the method's slot is resolved at compile time, and the
implementation is loaded from the value's vtable at run time and called with the
value's data pointer as the receiver. The vtable's offset-0 **any-block** holds
the type's destructor and its `*TypeInfo` (§7.13.8, §7.13.14 `type.layout.typeinfo`);
methods occupy the following slots in declaration order. There is no receiver
smoothing on this path (it was validated when the `impl` was declared); a
`readonly` wrapper on the interface value is peeled before dispatch. The
observable result is normative; the vtable layout is informative (Annex B).

`iface.dispatch.nil` — Dispatching a method through a **nil** interface value (one
that was never given a concrete value, so its vtable word is null) is a **defined
non-recoverable abort** — one of the closed set of runtime panics (§17.5). Its
*observable form* is target-dependent: the bytecode VM detects it and aborts with
a diagnostic, while a compiled backend faults on the null-vtable dereference (and
on a target with no memory protection the dereference may not fault at all). Use
`present` (§15.5) to test an interface value before dispatching through it.

> _Implementation-conformance note._ The interface dispatch machinery — including
> **multi-return interface methods** (the idiomatic `(T, @Error)`), transitively
> re-exported interfaces, and sub-word multi-return — was the subject of several
> CRITICAL defects that are now **resolved**: the machinery is mode-agnostic and
> verified XPASS on the dev-host-runnable conformance modes (LLVM, the bytecode VM,
> and the native aarch64/x64 backends). Two residuals remain. (1) The 32-bit
> **ARM** backend has not yet been verified to conform for multi-return / sub-word
> interface dispatch (a separate 32-bit ABI issue, not runnable on the dev host;
> Annex C). (2)
> The transitive-re-export test is additionally blocked on the `builder-comp-int-int`
> mode by an **unrelated** multi-package double-interpretation crash — not an
> interface-dispatch defect (Annex C).
> The language rules above are Stable; these are platform/mode-conformance gaps
> (recorded in Annex C).

## 11.12 Type assertions and type switches

A **type assertion** recovers a concrete type — or a narrower interface — from an
interface value at run time (the **downcast** direction; the static upcast is
§11.6 `iface.extend.upcast`). Binate stays **nominally and openly** typed: no sum
types, no exhaustiveness checking; an assertion is an **explicit, opt-in** runtime
query, not an implicit one.

`iface.assert` — A **type assertion** applies to an interface-value operand `x`
(`*I`/`@I`, including `*any`/`@any`; asserting a non-interface value is an error)
and names a target — either a **nameable** type with a mandatory recovery kind, or
a **slice** type (`iface.assert.kind`, `iface.assert.slice`; a func / array /
struct / `Self` target is a compile error). The **dynamic type** of `x` is the type recorded when `x`
was constructed (§11.4) — a named type, or a structural one for a name-less box (§7.13.14): the boxed value's type with its `*`/`@` and any handle
`readonly` stripped and aliases peeled, but **named-distinct wrappers preserved** (a
boxed `Celsius` records `Celsius`, not `float64`; §7.3) — together with whether the
boxed **object** is `readonly` (`iface.assert.readonly`) and whether the box was made
from a managed or a raw pointer (`iface.assert.origin`). A target matches as follows:
- **Concrete target** `T`: succeeds iff `x`'s dynamic type is **exactly** `T` —
  nominal type identity, not assignability (a stored `Celsius` matches `.(Celsius)`
  and **not** `.(float64)`). Each generic instantiation is a distinct type with its
  own identity (`List[int]` ≠ `List[float]`; §12). The match is on the base type,
  independent of the recovery kind; on a box of a `readonly` object, a target that
  would drop the object's `readonly` misses (`iface.assert.readonly`).
- **Interface target** `J`: succeeds iff `x`'s dynamic type **satisfies** `J` — it
  has an `impl … : J` anywhere in the program, **or** an `impl` for any
  (transitive) **descendant** of `J`, since a descendant impl transitively
  satisfies its ancestors (`iface.impl.nominal`, `iface.extend.transitive`) — on a
  box of a `readonly` object, only an impl a `readonly` object may reach
  (`iface.assert.readonly`), and on a box made from a raw pointer, only an impl a
  raw pointer may supply (`iface.assert.origin`). The query runs at run time over
  every `impl` in the program (`iface.rtti`), so an `impl` private to another
  package's `.bn` (§16.4 `pkg.export`) counts, although it could not construct the
  value at the assertion (§11.8 `iface.construct.visible-impl`) — for an
  instantiation of a generic type, such an `impl` of the generic counts only when
  a chain rooted in its package names the instantiation (§12.3 `gen.mono.check`).
  Recovers a `*J`/`@J`. `any` is satisfied by every present `x`.

The two syntactic forms differ only in how a **miss** is handled:
- As an **expression**, `x.(K T)` yields the recovered value; a miss is a
  **non-recoverable abort** (a defined runtime panic, §17.5). Binate has no
  `recover`, so — unlike Go's catchable panic — this ends the program; use it only
  where the type is a guaranteed invariant.
- In a **two-target** short declaration or assignment, `v, ok := x.(K T)` is the
  **comma-ok** form — the single assertion expression yields **two** values,
  reusing the multi-value-RHS machinery of a two-result call: a miss sets
  `ok = false` and leaves `v` the zero/unset value, and never aborts. This is the
  errors-as-values form and the one to prefer.

`iface.assert.kind` _(Constraint)_ — The recovery kind (`@`, `*`, or a bare value)
is **mandatory** in every assertion and type-switch case, and its legality follows
the managed→raw ownership direction (§7.6 `type.slice.ownership` /
`type.slice.decay`: you may borrow from anything but may never fabricate a
reference count):

| `x` is | `x.(@T)` | `x.(*T)` | `x.(T)` (value copy) |
|--------|----------|----------|----------------------|
| `@I`   | ✓ retain (RefInc) | ✓ borrow (no refcount churn) | ✓ copy out |
| `*I`   | ✗ (no reference to share) | ✓ borrow | ✓ copy out |

The same table governs interface targets (`@J`/`*J`). Recovering `*T` from a `@I`
is a **borrow** with no refcount traffic — the intended low-churn path — valid
only for the **lifetime of the box** it was taken from (bounded by `x`'s own
reference for a `@I`, or by whatever keeps the referent alive for a `*I`); using it
after that is a use-after-free (§18.7 `mem.raw-uaf`). A `@`-recovery from a raw
`*I` is rejected at compile time. A **value** recovery (`x.(T)`) copies the pointee
out field-wise, acquiring any managed fields (Axiom 3, §18.3 `mem.copy`); a value
recovery from a **typed-nil** box (`iface.assert.absent`) would dereference a nil
pointer, so use a `*T`/`@T` recovery plus `present` to inspect a possibly-nil box.
On the recovered handle, **element-level** `readonly` may be **added** but not
**dropped** (a one-way capability, §7.11 `type.readonly.lattice-element`) — for the
boxed object itself, by `iface.assert.readonly`; an outer/handle `readonly` is
freely choosable.

`iface.assert.readonly` — A box records whether its **object** — what its data
word points at — is `readonly`: it is when the pointer it was constructed from has
a `readonly` pointee (after aliases are peeled), as for `&c` or the implicit borrow
(`iface.construct.value-borrow`) of a `readonly` variable `c`, a `*readonly T` or
`@readonly T` source, or `box(c)` of a `readonly` value (an `@readonly T`). A
recovery may **add** the object's `readonly` but never **drop** it (§7.11
`type.readonly.lattice-element`):
- a concrete target with a mutable pointee, `.(*T)` / `.(@T)`, **misses** on a box
  of a `readonly` `T` object; `.(*readonly T)`, `.(@readonly T)` and the value copy
  `.(T)` match a box of a `readonly` or a mutable `T` object;
- an interface target `.(*J)` / `.(@J)` matches a box of a `readonly` object only
  if a `readonly` object of its dynamic type may be widened to `J` statically
  (§11.3): the impl of `J`, or of a descendant of `J`, binds a read-only receiver
  (`*readonly T`, `@readonly T` or `readonly T`; §10.5 `func.method.object-const`).
  An impl over a mutable receiver does not qualify, even when the methods `J` needs
  only read. The recovered interface value is still a box of the `readonly` object,
  as is any upcast of it (§11.6), so a later `.(*T)` from it misses too.

A type-switch case (`iface.typeswitch`) matches by the same rule, and the miss
message of the expression form (§17.5) names the dynamic type `readonly <T>`. Only
a **named** dynamic type has this record: a name-less box keeps its element
`readonly` in its structural identity (`iface.assert.slice`), and a named type over
a `readonly` type (`type RI readonly int8`) is read-only at its own outermost level
(§7.11 `type.readonly.named`), so a recovered `*RI` refuses writes already.

`iface.assert.origin` — A box records whether it was made from a **managed**
pointer — an `@T` source, including `box(v)` — or from a **raw** one — a `*T`
source, `&v`, or the implicit borrow (`iface.construct.value-borrow`) of a
variable. An interface target `.(*J)` / `.(@J)` matches a box made from a raw
pointer only through an `impl` a raw pointer may supply — a value, `*T` or
`*readonly T` receiver — never through one whose receiver is `@T` or
`@readonly T`: its methods hold a reference to the object, which a raw pointer
cannot give (the object may be a local or global variable, with no reference
count). A box made from a managed pointer matches through every `impl`, also
when it is reached through a `*I` borrowed from an `@I`. The record is the
box's own: an interface value recovered from it (`.(*J)`) or converted from it
(§11.6) keeps it. A type-switch case (`iface.typeswitch`) matches by the same
rule. The record is no part of the box's dynamic type (§7.13.14): a concrete
target ignores it — `.(*T)` and `.(T)` match a box of a `T` made either way, and
`.(@T)` is recovered only from an `@I`, which is always a box made from a managed
pointer. A box of a readonly object records both (`iface.assert.readonly`), and
an `impl` matches it only when it qualifies under each rule.

`iface.assert.slice` — A **slice** type is admitted as an assertion /
type-switch target — `x.(*[]char)`, `case @[]readonly char:` — even though a slice
is unnamed. It is the **one** composite target admitted; a func / array / struct /
`Self` target stays a compile error (`iface.assert`). A slice
target matches by **structural identity**: the identity of a slice type is the
tuple `{ managed | raw, element-readonly?, element-type }`, applied **recursively**
to the element (so `@[]@[]char` is distinct from `@[]char`). Thus `@[]char`,
`*[]char`, `@[]readonly char`, and `*[]readonly char` are **four distinct**
identities, and a box of one matches **only** its own spelling. The match is
**exact**, not by assignability: a `@[]char` box does **not** match `case
@[]readonly char:` (adding element-`readonly` is an implicit *conversion*, §8.3,
not a change of the boxed value's dynamic type), exactly as a stored `Celsius`
does not match `.(float64)`. Because a slice value is multi-word — a raw slice 2
words (`type.layout.slice-raw`), a managed-slice 4 (`type.layout.slice-managed`) —
it cannot occupy the one-word interface `data` slot (§7.13.8): a slice is boxed as
a **pointer to its header**, and recovery reads that pointer and copies the slice
out **by value** (acquiring a managed-slice's backing per Axiom 3, `mem.copy`). The
managed/raw distinction is therefore carried by the **slice type spelling itself**
— the leading `@`/`*` on a slice target is the slice's own managed/raw marker, not
a separate recovery-kind prefix, and a slice target's recovery is always by value.
The `TypeInfo` backing a slice's structural identity reuses the ordinary record
layout (§7.13.14 `type.layout.typeinfo`), its **name** field carrying the
structural spelling and its **destructor** the slice's element-drop.

> _Provisional — implemented._ The **design** of `iface.assert.slice`
> is **ratified** (`proposal-slice-type-identity`): both the **exact-match**
> identity — element-`readonly` and managed-vs-raw are *distinct* (the sound choice;
> collapsing them would silently drop/add `readonly` or confuse the 2-word/4-word
> representations) — and the **grammar** are settled, and the `AssertTarget`
> production (§11.12 grammar; canonical `binate.ebnf`) carries the slice-type
> alternative. The rule is **Provisional** on the stability axis (§4.4): implemented
> and conformance-green (design may still change). The enabling use is fmt's `...*any`
> fast-path (§15.7 note): a string is a raw
> char-slice, so recovering a string operand needs a slice target. Because the four
> string spellings are distinct identities, a formatter enumerates one `case` per
> spelling it accepts — a library concern, not a language one.

`iface.assert.typeparam` — In a generic declaration (including a method or `impl`
on a generic type), an assertion or type-switch case whose target names a type
parameter — `x.(T)`, `x.(*T)`, `x.(@T)`, `case *T:` — is **dependent** (§12.3
`gen.mono.check`): it is checked, and at run time matches, as the assertion its
instantiation spells, for each instantiation the program names. A bare target `T`
recovers a value **of type `T`**: aliases and an outermost `readonly` of the type
argument are read through, and when what remains has an outermost `@` or `*` (a
managed or raw pointer, slice or interface value), that is the recovery kind and
the rest is the target (`T = @U` makes `x.(T)` the assertion `x.(@U)`, `T =
*[]char` makes it `x.(*[]char)`); otherwise it is a value recovery (`T = U` makes
it `x.(U)`). The recovered value keeps the outer `readonly` (it is freely
choosable, `iface.assert.kind`): `T = readonly *U` makes `x.(T)` the assertion
`x.(*U)` recovered into a read-only handle. A named type argument is not read
through (`type P readonly *U` makes `x.(T)` the value recovery `x.(P)`). A written
kind applies to the type argument as written (`x.(@T)` with `T = U` is `x.(@U)`;
`x.(readonly T)` with `T = *U` recovers as `T = readonly *U` does). A target that is illegal
for an instantiation (`iface.assert.kind`, `iface.assert.slice` — e.g. `x.(@T)`
with `T = @U`) is a compile-time error. A type parameter's constraint does not
make a target legal or illegal.

> _Example._ `func as[T any](x @any) T { return x.(T) }`: `as[@Thing](a)` asserts
> `a.(@Thing)`, `as[Celsius](a)` copies out a `Celsius`, `as[readonly *Thing](a)`
> borrows `a.(*Thing)` into a read-only handle, and `as[[2]int](a)` is a
> compile-time error (an array is not an assertion target).

`iface.assert.absent` — An interface value has two "empty" states (§15.5
`builtin.present`), and neither is a `nil` case — interface values are **not
nil-comparable** (§13.6 `expr.compare.incomparable`):
- **unset** (`present(x)` is `false`; the **vtable** word — word 1, §7.13.8 — was
  never filled, so there is no vtable and hence no reachable `*TypeInfo`): it has
  **no dynamic type**. An assertion tests the **vtable word first**; a null vtable
  short-circuits to a miss (comma-ok → `ok = false`; the expression form aborts)
  and a type switch runs the `default`. Only a **non-null** vtable is then
  dereferenced to read the any-block `*TypeInfo` (matching `iface.dispatch.nil`).
- **typed-nil** (`present(x)` is `true`; a nil pointer was boxed, so the dynamic
  type *is* set): it **has** a dynamic type and matches that type normally,
  recovering a value whose data is nil (Go's typed-nil; the caller re-tests with
  `present`).

There is **no `case nil`** and no `x == nil`; absence is a `present(x)` concern —
guard with `present` before or around a switch to handle the unset case
distinctly from an unlisted type.

`iface.typeswitch` — A **type switch** dispatches on the **dynamic type** of an
interface value:

```
SwitchStmt     = … | "switch" [ identifier ":=" ] PostfixExpr "." "(" "type" ")"
                   "{" { TypeCaseClause } "}" ;
TypeCaseClause = ( "case" AssertTargetList | "default" ) ":" { Statement ";" } ;
AssertTarget   = ( [ "*" | "@" ] [ "readonly" ] TypeName )   (* nameable-type target *)
               | ( ( "*" | "@" ) "[" "]" Type ) ;            (* slice-type target — iface.assert.slice *)
```

Each `case` lists one or more **assert targets** (`iface.assert.kind` — a recovery
kind plus a nameable type, or a slice type, `iface.assert.slice`), each legal for
the scrutinee (a `*I` switch admits no `@T` case). A concrete-type case matches by
exact dynamic-type identity (a slice case by structural identity); an
interface-type case matches by satisfaction — the same criteria as `iface.assert`.
The **first** matching case runs; there is **no fallthrough** and no duplicate-case
check (§14.10 `stmt.switch.no-fallthrough`), and at most one `default` clause
(§14.10 `stmt.switch.default.single`). Because interface cases can **overlap**
(a type may satisfy several) and the first match wins, order cases
**most-specific first**; no reachability diagnostic is performed. `default` runs
when none matches and also catches an **unset** scrutinee (`iface.assert.absent`).
An optional `v :=` binds the recovered value **per case**: in a single-target case
`v` has that case's type and kind; in a **multi-target** case (`case @A, @B:`) or
the `default`, `v` keeps the scrutinee's interface type (as in Go). The binder
belongs to its case clause's body (§14.10 `stmt.switch.case`): it is released when
that body exits, after the body's deferred blocks (§14.13). Without a binder the
switch is a pure dispatch. There is **no `case nil`**.

`iface.rtti` — Every interface value can recover its dynamic type at run time
through a per-type **`TypeInfo`** record reached from the vtable — the `TypeInfo`
pointer lives in the vtable's offset-0 "any-block" alongside the destructor
(layout §7.13.14 `type.layout.typeinfo`). A **concrete** assertion compares the
scrutinee's `TypeInfo` against the target type's (an identity test). An
**interface** assertion `x.(K J)` instead consults the **distributed satisfaction
registry** (§7.13.14 `type.layout.satisfaction`), keyed on `(dynamic-type, J)`, and
on a hit forms `{data, vtable(T, J)}`. It is **not** a per-type table inside
`TypeInfo`: because `impl` may live in any package (no orphan rule, §11.8
`iface.crosspkg.no-orphan`), no single translation unit sees a type's complete impl
set, so satisfaction entries are emitted **per `impl` site** — one for the impl'd
interface and each of its transitive ancestors (`iface.extend.transitive`) — and
`weak_odr`-deduplicated like the vtables they reference. Type **identity** is a
per-type token whose observable **equality result** — not any particular address —
is the normative, cross-mode-agreeing quantity (`conf.cross-mode.scope`, §2.4):
each engine compares its own `TypeInfo` (pointer-equality *within* a mode, like
vtable/function-value handles, §19.4), and both the identity test and the registry
lookup yield the same result in compiled and interpreted execution. The observable
result is normative; the record/registry layout is informative (Annex B), and the
`TypeInfo` is the record a future **reflection** type-metadata surface is intended
to expose (§20.3, a later phase).

> _Implemented._ Type assertions (`x.(K T)` and the comma-ok form), type switches,
> and the `TypeInfo` RTTI record are implemented and conformance-green in every
> execution mode — the `iface.assert*` / `iface.typeswitch` / `iface.rtti` rules
> and `type.layout.typeinfo`, including the cross-mode agreement of every
> assertion result (a value produced by a compiled package and asserted in the
> bytecode VM resolves to the same result). This includes the **slice** targets of
> `iface.assert.slice` (Provisional; see its note) and **name-less** boxes
> (§7.13.14): a name-less dynamic type boxes as a well-formed interface value, so
> a match over it is a clean miss — or, for a slice, a structural hit — never a
> crash.
