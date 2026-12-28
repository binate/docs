# 12. Generics and Enumerations

> **Status:** mixed · **Maturity:** language rules Stable (v1 scope), including methods on generic types (§12.1 `gen.method.generic-recv`)  
> **Rule-ID prefix:** `gen`

This chapter covers **generics** — type-parameterized functions, structs, and
interfaces, including methods and impls on generic types (§12.1–§12.5) — and the
**enumeration** idiom (§12.6). Several v1 restrictions (no **method-level** type
parameters, no conditional impls, no type inference) are deliberate scope
choices, relaxable later, not instability.

## 12.1 Type parameters and constraints

`gen.typeparams` — A **function**, a **type declaration** (of any underlying
type: a struct, an array, a pointer, a slice, a function value, …), or an
**interface** (an interface alias included: §11.7 `iface.alias.generic`) may
declare **type parameters** in a bracketed list after its name, each with a
constraint:

```
TypeParams    = "[" TypeParamDecl { "," TypeParamDecl } "]" ;
TypeParamDecl = identifier Type ;   (* the Type is checker-restricted — see gen.constraint *)
```

The parameter names are **distinct** — no two parameters of one declaration have
the same name — except that any number of them may be the **blank identifier**
`_`, which declares that type parameter **without naming it**
(`func two[_ any, _ any]() int`); `_` is not in scope as a type in the
declaration.

`gen.typeparams.scope` — A type parameter is in scope throughout the declaration
it parameterizes, its whole type-parameter list included: every constraint in the
list may name every parameter of it, a later one too (`type W[T Eq[U], U any]`),
and a parameter shadows a type of the same name declared outside the declaration.

`gen.constraint` — A type parameter's **constraint** is a **single named
interface** or the bare universal `any` (§11.5). There is **no `+` operator** to
combine constraints: to require that a type argument satisfy several interfaces,
declare a combined interface that **extends** them (§11.6) and use it as the
constraint. A `[T any]` parameter is **unconstrained** — it may be used to store
and move `T` values, but no method may be called on a `T` (there are none). The
surface grammar accepts any `Type` in the constraint position; the restriction to
`any` or a named interface is enforced by the **type-checker**, which rejects any
other form with a diagnostic (`ConstraintName` is not a distinct grammar
production).

`gen.constraint.self` _(Constraint)_ — A type parameter's constraint may not name
that type parameter itself (`func f[T Eq[T]](x T)`, `type S[T Eq[T]] …`), even
where a type of that name is declared outside (`gen.typeparams.scope`). An
interface whose methods take or return the type that satisfies it writes that
type `Self` (§11.9 `iface.self`): with `interface Eq { Same(o Self) bool }`, a
`[T Eq]` parameter's `x.Same(y)` takes a `y` of type `T`.

`gen.no-generic-methods` _(Constraint)_ — A method may not declare **its own**
type parameters — there is no `[…]` after the method name (unlike a free
function; `MethodDecl` has no `TypeParams` slot). A would-be *generic method*
(`func (v Vec[T]) map[U](…)`, where `map` introduces a fresh `[U]`) is rejected
at the declaration with "methods cannot have type parameters": a vtable slot
would have to vary per instantiation of `U`, so such a method is undispatchable —
use a generic **free function** instead (§10.1). This does **not** forbid a
method on a generic *type* (next rule), whose type parameters come from the
**receiver**, not the method.

`gen.method.generic-recv` _(Constraint)_ — A method **on a generic type** binds
the type's parameters through its **receiver**, written as an identifier list on
the base type: `func (it *Cursor[T]) Next() (T, bool)`, `func (m *HashMap[K, V])
get(k K) (V, bool)`. The bracketed names are **binding** occurrences — fresh
type-parameter names, **not** type arguments — and each **shall not** name a
predeclared or in-scope type: a bracket entry that resolves to a type
(`Cursor[int]`) would be a **specific-instantiation** receiver, which is
**rejected** (`gen.no-conditional-impls`, §12.4). Predeclared names like `int` are
ordinary identifiers (§5), so this is a semantic check.
The names are **distinct** — no two positions bind the same name — except that any
number of positions may be the **blank identifier** `_`, which binds that type
parameter **without naming it** (`func (p *Pair[_, V]) Second() V`); `_` is not in
scope as a type in the signature or body.
The binders' **constraints are inherited** from the type's declaration **by
position** (they are not restated; an unconstrained `[T any]` type yields an
unconstrained `T`, on which no method may be called — `gen.constraint`): a
constraint that refers to another of the type's parameters (`type W[X any, C
Cont[X]]`) refers to the binder at that parameter's position, whatever the binders
are named (`func (w *W[_, D])`). Their count **must equal** the type's arity. The names are in scope for the whole signature and body; the
method itself introduces no type parameter (`gen.no-generic-methods`). Each
`(type, type-argument)` instantiation **monomorphizes** the method to a concrete
signature (`Cursor[int].Next() (int, bool)`; `gen.mono`), so it occupies a fixed
vtable slot and dispatches like any method.

`gen.impl.generic-recv` _(Constraint)_ — An `impl` may have a **parameterized
receiver** that binds the type's parameters (binder names, not type arguments,
per `gen.method.generic-recv`), and its interface list may reference them:
`impl *Cursor[T] : Iterator[T]` asserts that `*Cursor[T]`
satisfies `Iterator[T]` for **every** `T` (§11.3 `iface.impl.form`). The
method-shape match (`iface.impl.coverage`) is verified **abstractly** at the `impl`
declaration with the binders held abstract, exactly as for a non-generic impl;
the constraints of the instantiations in its interface list are satisfied through
the type's parameters' constraints, checked once at the `impl` declaration (§12.3
`gen.mono.check`); an instantiation `Cursor[A]` is checked against the type's own
constraints where it is written (`gen.satisfy`, §12.4), and the concrete
`(*Cursor[int], Iterator[int])` vtable is resolved per monomorphized instantiation.
A **conditional** impl (an extra constraint beyond the type's own) and a
**specific-instantiation** impl (concrete receiver arguments) are **both**
disallowed (`gen.no-conditional-impls`, §12.4): the parameterized form is the
single mechanism, so no impl-overlap can arise.

> _Note (object-safety)._ A parameterized impl of a generic interface stays
> **object-safe**: `iface.self.object-safety` (§11.9) forbids only `Self` in a
> non-receiver position, which the interface's *own* type parameter (`Iterator`'s
> `T`) does not trigger — post-monomorphization `Iterator[int]`'s methods are
> concrete, so a `*Iterator[int]` value dispatches normally.

> _Note._ A generic-*method* declaration (a method with its own `[…]`) is
> **diagnosed at the declaration** — rejected with "methods cannot have type
> parameters", not deferred to a confusing call-site error.

## 12.2 Instantiation

`gen.instantiate` — A generic is **instantiated** by writing its name followed by
explicit **type arguments**: `Name[T1, T2, …]`. There is **no type inference** —
the type arguments are always written at the instantiation site (`sort[int](xs)`,
`var v Vec[int]`).

`gen.instantiate.type` — An instantiation of a generic type declaration
`type N[P₁, …] U` is a **distinct named type** (`gen.mono`) whose underlying type
is `U` with each type parameter replaced by its type argument, laid out, copied and
operated on as that underlying type, with the methods declared on `N`
(`gen.method.generic-recv`): for `type Pair[T any] [2]T`, `Pair[int32]` is a named
type over `[2]int32`, indexed as an array; for `type List[T any] @[]T`, `List[int]`
is a named managed-slice of `int`. The underlying type may name the instantiation
itself through an indirection (`type Tree[T any] @[]Tree[T]`), but not by value
(`type.named.value-acyclic`).

`gen.instantiate.alias` — A generic **alias** declaration `type L[P₁, …] = U`
declares no type: an instantiation `L[A₁, …]` **is** `U` with each type parameter
replaced by its type argument — identical to that type written out, with its
methods and impls. For `type L[T any] = Box[T]`, `L[int]` is `Box[int]`; the
target may fix or reorder the parameters (`type IntMap[V any] = Map[int, V]`) or
be any type (`type Sl[T any] = @[]T`, or a struct literal). An alias that reaches
itself with no defined type in between (`type R[T any] = @[]R[T]`) is an invalid
recursive alias. A generic alias is not a method or `impl` receiver
(`func.method.receiver-base`): a receiver binds the parameters of the generic type
it names, which an alias's target may fix (`gen.no-conditional-impls`). An
interface alias may be generic too (§11.7 `iface.alias.generic`).

`gen.decl.definition` _(Constraint)_ — A generic type declaration has an
underlying type: one with none (`type L[T any]`, an opaque or forward
declaration) is rejected — in a `.bni`, a `.bn`, or at the REPL prompt — since a
use instantiates a generic type from its definition, which an importer of an
opaque type never has. A package hides an instantiation's layout behind a
**non-generic** opaque type instead: `type H` in the `.bni`, defined in a `.bn` as
a distinct type over the instantiation, `type H L[int]` (§7.12).

`gen.instantiate.disambiguation` — The form `name[…]` is disambiguated between a
type-argument list and an index expression by what `name` resolves to: if it
resolves to a generic declaration, `[…]` is a type-argument list; if it resolves
to an indexable value (a slice or array), `[…]` is an index (§13). This ambiguity
arises **only in expression position**, where the parser emits a combined node and
the type-checker resolves it; in **type-syntax** position (e.g. `var v Vec[int]`)
`Name[…]` is unconditionally a type-argument list — there is no value indexing in
type syntax. The full set of disambiguation rules (D1–D11) is consolidated in
Annex A once authored.

## 12.3 Monomorphization and constraint dispatch

`gen.mono` — Each distinct **(generic declaration, type-argument tuple)** is
**monomorphized** into its own specialized code, and is a **distinct type** (two
instantiations with the same type arguments are the same; with different
arguments are different). There is **no run-time generic dispatch** — a generic
body is specialized per instantiation.

`gen.mono.constraint-call` — A call **through a constraint** in a generic body
(`t.M(…)` where `t : T` and `T`'s constraint declares `M`; or `t` is a raw or
managed pointer to `T`, which the call looks through as through a pointer to a
named type, §10.6 `func.method.auto-deref`, so that it is `(*t).M(…)` — but not a
value of a named pointer type over `T`, which has only its own methods, §7.3
`type.named.methods-not-inherited`) is type-checked
against the **constraint interface's** abstract signature at body-check time, and
lowered at instantiation time to a **direct call** to the concrete method named
by the type argument's `impl` — **no vtable, no indirection** (unlike interface
dispatch, §11.11). The instantiated body has the shape of hand-written code over
the concrete type.

`gen.mono.instances` _(Constraint)_ — The instantiations a program **names** are:
every instantiation whose type arguments contain no type parameter, written anywhere
in the program's source — in any declaration at any scope, including a function or
method body (whether or not it executes), a signature, a struct field, a variable
or constant declaration, a type or alias declaration, an `impl` declaration's
receiver or interface list, a constraint, a type argument, and a package interface
file (`.bni`) — and, for each instantiation so named, every instantiation its
generic declaration names with its type parameters bound to the type arguments:
for a generic function, in its signature and body; for a generic struct, in its
fields, in the signature and body of **every** method declared on it (whether or
not the program calls it), and in each parameterized `impl` of it
(`gen.impl.generic-recv`); for a generic interface, in its method signatures and
the interfaces it extends; and for a generic of any kind, in its type parameters'
constraints. Neither way names an instantiation whose type arguments
contain `Self` (`Box[Self]` in an interface method signature): `Self` stands for
each implementing type, whose own instantiation (`Box[P]` for `impl P : I`,
`Box[*P]` for `impl *P : I`) its implementing method names (§11.9
`iface.self.constraint`). The set of instantiations a program
names **shall be
finite**: if an instantiation the program names names, directly or through other
generics, instantiations of its own generic with ever-growing type arguments
(`func f[T any]() { f[@T]() }`, `type L[T any] struct { next @L[@T] }`), the set
is infinite, which is a compile-time error. A generic struct is rejected at its
declaration, whether or not the program names an instantiation of it, if following
fields alone — its own, with its type parameters abstract, then those of each
generic-struct instantiation named there, and so on — reaches instantiations with
ever-growing type arguments (`L` above, or `type E[T any] struct { e E[[1]T] }`):
none of its instantiations could be named. So is a generic interface whose parents
alone — its own, then those of each generic-interface instantiation they name, and
so on — reach instantiations with ever-growing type arguments
(`interface A[T any] : B[Opt[T]]` with `interface B[T any] : A[T]`). An
implementation may bound, for each instantiation the program names, the length of
the shortest chain of instantiations reaching it, each named from the previous one
and starting from one written in the program (which counts as one) — whichever
chain names it first; the bound is implementation-defined and at least 128
(§21.4), and an instantiation whose shortest chain is longer is a compile-time
error (§2.2 `conf.implementation.limits`). An implementation that reaches an
instantiation through a longer chain may stop looking for a shorter one once it
has checked a further number of instantiations without finding one; that number
is implementation-defined and at least 256 (§21.4). It may likewise
bound the number of instantiations one instantiation names, directly or not,
through fields, methods' signatures and interfaces alone — an array length that
depends on a type parameter can make that set grow without any type argument
growing in shape, as `next *N[[sizeof(T) + 1]uint8]` does; that bound is
implementation-defined and at least 4096 (§21.4).

> _Note._ Every method of a named generic-struct instantiation is included because
> a method on `Box[T]` is promised for every `T` its constraint admits (there are
> no conditional impls, `gen.no-conditional-impls`), and whether a method is
> reachable through an interface's vtable depends on `impl`s anywhere in the
> program. A consequence: the body of a generic in a `.bni` is part of its
> package's interface — a change to it can break a program that names the
> generic.

`gen.mono.nesting` _(Constraint)_ — Working out an instantiation — a generic
type's fields and methods' signatures, a generic function's signature, a generic
interface's method signatures and the interfaces it extends, a generic alias's
target — can need an instantiation it names worked out first, and that one
another, and so on: `S0[int]` holding an `S1[int]` by value needs the fields of
`S1[int]`, and the signature of `G0[int]`, for
`func G0[T any]() [len(G1[T]())]T`, needs that of `G1[int]`. The chain can run
through other declarations worked out in between: a variable, constant, type or
function named there whose type, value or result type names the next
instantiation (`func G[T any]() [len(X)]T` with `var X [len(H[int]())]int`).
So can checking an instantiation's type arguments against its type parameters'
constraints, which follows its working out (§12.4 `gen.satisfy.order`): a
constraint resolved for the type arguments can need an instantiation it names
worked out and then checked against its own constraints, and so on — except an
instantiation whose check is already under way on the chain, which is worked out
and not checked again there, and is no further link
(`func G[U I[[len(G[A]())]int]]()` checking `G[A]`). With
`interface I[X any] { Get() [3]int }`, a type `A` and
`func G[V any, U I[[len(G[[1]V, A]())]int]]() [3]int8`, checking `G[int, A]`'s
type argument `A` against `U`'s constraint needs `G[[1]int, A]`, whose check needs
`G[[1][1]int, A]`, without end (an infinite set, `gen.mono.instances`).
An implementation may bound the length of such a chain of instantiations, each
named in the fields, the signature, a method's signature, an interface extended,
the alias target or a type parameter's constraint of the one before, or in a
declaration worked out between them, which counts as nothing. The chain starts at
an instantiation written in the program, or at a generic declaration, checked with
its type parameters as its
arguments; either counts as one. It counts an instantiation whose type arguments
contain type parameters, as a generic declaration's own fields and signatures
name it (`S1[T]` in `type S0[T any] struct { s S1[T] }`), except an instantiation
of a generic type other than an interface as the element type of a raw or managed
pointer. The bound is implementation-defined and at least 128 (§21.4). It is not
a bound on the shortest chain (`gen.mono.instances`): which
instantiation is worked out inside which can depend on the order of the
declarations and uses that name them, so a program with a longer chain may be
accepted in one order and rejected in another, even though a shorter chain
reaches every instantiation in it.

`gen.mono.check` _(Constraint)_ — In a generic declaration (including a method or
`impl` on a generic type), a construct is **dependent** when checking it needs a
fact that depends on a type argument:
- `sizeof` or `alignof` of a type in which a type parameter occurs (directly, or
  in an element, field or pointee type, a type argument, or an array length),
  `len` of an array whose length is such a value, and a constant expression or
  array length using such a value;
- the rules that consume such a value: the fit of such a constant to the type its
  context requires (§6.4 `const.expr.fit`, including a constant `cast`, §8.5
  `conv.cast.const-not-laundered`), array type identity and assignability where a
  length is such a value (§7.5 `type.array.form`, `type.array.value`; §8.1), the
  positions an array literal of such a length fills (§13.10
  `expr.composite.array`, `expr.composite.array.indexed`), and the size equality
  `bit_cast` requires (§8.6);
- the judgments that compare a generic's instances — an interface's included — by
  their type arguments, where a type argument holds an array whose length is such
  a value: whether a type argument satisfies its constraint (§12.4 `gen.satisfy`),
  whether a type implements an interface and whether an `impl`'s methods cover it
  (§11.3 `iface.impl.coverage`), whether an interface extends another (§11.6
  `iface.extend`), whether two of an interface's parents, or of an `impl`'s
  interfaces (§11.3 `iface.impl.unique`), are one and whether methods an
  interface inherits conflict, and the identity and assignability of such
  instances, a function type's parameters and results included:
  `*G[[sizeof(T)]uint8]` and `*G[[8]uint8]` are one type exactly where `sizeof(T)`
  is 8;
- a use of a type in which a type parameter occurs that requires its layout — a
  by-value variable, field, parameter or result, `make` or `make_slice` — which the
  opaque-type gate restricts (§7.12 `type.opaque.by-value`,
  `type.opaque.builtin-rejection`, §15.2 `builtin.opaque-gate`), and a pointer or
  function value type in which one occurs, which the rules on forming a type
  restrict (§7.12 `type.opaque.pointer-to-embedding`, `type.opaque.signature`);
- the validity of a `cast`, `bit_cast` or `unsafe_cast` whose source or target type
  is one in which a type parameter occurs (§8.9 `conv.typeparam`), and of a type
  assertion or type-switch case whose target names a type parameter (§11.12
  `iface.assert.typeparam`);
- the type a function literal takes from the target of a `cast` or `unsafe_cast`
  in which a type parameter occurs (§10.9 `func.lit.inferred-default`), and with it
  where a capturing literal's closure record lives (§10.10
  `func.closure.allocation`): each instantiation's literal has its own target type,
  so `cast(T, func(x int) int { return x + k })` is a raw closure kept in the frame
  where `T` is a `*func` and a managed closure where it is a `@func`.

At the declaration, a judgment of that kind holds when it holds with every such
length matching any length — and is then deferred — and is an error there when it
fails even so: whatever lengths the type arguments give, `Eq[[sizeof(T)]uint16]`
is not `Eq[[8]uint8]`, nor is `G1[[sizeof(T)]uint8]` a `G2[[8]uint8]`.

The check of a generic declaration against its type parameters' constraints — made
at the declaration, whether or not the program instantiates it — decides every
other rule once, for all its instantiations, and **defers** the
dependent constructs: each is checked for every instantiation the program names
(`gen.mono.instances`), with the type parameters bound to the type arguments, and
a violation is a compile-time error. In that check:
- names resolve where the generic is declared;
- the `impl`s, visibility and opacity of a type supplied by a root instantiation's
  type arguments are those at that root — the instantiation written in the program
  that the chain of instantiations started from; a type written in a generic's own
  declaration is judged where it is written;
- whether a type argument built from the declaration's type parameters (`g[T]`,
  `g[W[T]]`, `g[*T]`) satisfies its constraint is not re-established: it was
  decided at the declaration (§12.4 `gen.satisfy`), so `g[*T]` for a constrained
  `g` is rejected there even if the generic is never instantiated — except where
  an array length that depends on a type parameter takes part, a dependent
  construct each instantiation decides for its type argument: with `T` bounded by
  `Eq[[8]uint8]` and `g`'s constraint `Eq[[sizeof(U)]uint8]`, `g[T, U]` holds
  for an instantiation whose `T` satisfies `Eq[[8]uint8]` exactly where
  `sizeof(U)` is 8.

An instantiation named through several chains is checked for each. A method or
`impl` of a generic type that only its package's `.bn` declares is
package-private (§16.4 `pkg.export`): an instantiation has it, and it is checked
for that instantiation, only through a chain rooted in that package — one whose
root instantiation is written in the package's own `.bn` or `.bni` — not through
one rooted in another package, which sees the generic through its `.bni` alone.
A generic of
which the program names no instantiation is **not** checked for its dependent
constructs, even ones no type argument could satisfy. A violation found in a named
instantiation (this rule, §8.9 `conv.typeparam`, §11.12
`iface.assert.typeparam`, or `gen.mono.instances`) is
reported at the instantiation written in the program, and identifies the position
of the violating construct in the generic and the chain of instantiations that led
to it. An interactive interpreter checks an instantiation when an input names it
(`conf.implementation.timing`).

> _Example._
> ```
> func scale[T any]() uint8 { return cast(uint8, sizeof(T) * 100) }
> scale[int8]()    // accepted: 100 fits uint8
> scale[int64]()   // compile-time error: 800 does not fit uint8
> ```

> _Note._ Both branches of an `if` whose condition depends on a type parameter are
> checked for every instantiation: `if sizeof(T) == 4 { … bit_cast(uint32, t) … }
> else { … bit_cast(uint64, t) … }` fails at least one branch's size check for
> every `T`, so no instantiation of it is accepted.

> _Implementation note._ The current implementation chooses the `impl`s in view
> for a deferred construct by where the construct is written and by the
> instantiations that led to it, not per type as this rule does, and so accepts
> some programs this rule rejects. In a chain rooted in a package `P`, every
> `impl` private to `P` (§16.4 `pkg.export`) is in view for every type a deferred
> construct judges when:
> - the construct is written in `P`'s `.bn`; or
> - the last instantiation of the chain named in `P`'s `.bn`, the construct's own
>   instantiation, and each instantiation between them have type arguments that
>   mention the named type of such an `impl`'s receiver (for a generic type, any
>   instance of it).
>
> Either way, they then serve a type this rule judges without them: one written
> outside `P`'s `.bn`, which this rule judges where it is written, and one
> supplied by a root instantiation written in `P`'s `.bni`, which it judges at
> that root.
>
> With
> ```
> // lib's .bni
> interface Tag[X any] { tag() int }
> func In[V Tag[[sizeof(X)]uint8], X any](v V) int { return v.tag() }
> type T struct { n int }
> func (t @T) tag() int
> impl @T : Tag[[8]uint8]
> func Out[V any, X any](v V) int { return In[@T, X](make(T)) }
>
> // lib's .bn
> func (t @T) tag() int { return t.n }
> impl @T : Tag[[4]uint8]
> ```
> `Out[@T, int32]` written in `lib`'s `.bn` is accepted, though the `@T` that
> `Out` writes is a `Tag[[4]uint8]` only through the private `impl`;
> `Out[int64, int32]` written there is rejected, as this rule requires, since its
> type arguments do not mention `T`. The check at a generic's declaration is
> unaffected: without the public `impl`, `Out` is rejected there.

## 12.4 Constraint satisfaction

`gen.satisfy` _(Constraint)_ — A type argument `A` satisfies its constraint
interface `I` (with the instantiation's type arguments substituted into `I`) iff it
is:
- a type with a matching **`impl A : I`**, or an `impl A : J` for a `J` that
  extends `I` (§11.6 `iface.extend.transitive`), that is **visible** at the
  instantiation site — nominal and explicit, no duck typing (§11.3) — as at an
  interface-value construction site (§11.8 `iface.construct.visible-impl`: an
  `impl` only a package's `.bn` declares is visible only there). The impl's
  receiver is `A` itself, with no receiver smoothing and with `readonly`
  significant below the outermost level: `impl *P : I` makes `*P` satisfy `I`, not
  `P`, `@P` or `*readonly P`. A parameterized impl whose receiver is `W[K]` or a
  receiver shape of it (`*W[K]`, `@W[K]`, `*readonly W[K]`, …; §12.1
  `gen.impl.generic-recv`) is such an impl for the same shape of every `W[A₁, …]`,
  its binders bound to `W`'s type arguments; it is the only kind of impl that can
  match a type built from type parameters or `Self`;
- a type parameter of the enclosing generic declaration whose constraint is `I` or
  extends `I`; or
- `Self`, in an interface method signature, as §11.9 `iface.self.constraint`
  provides.

Satisfaction consults `I`'s **full** method set, including methods inherited from
extended interfaces (§11.6). Every type argument satisfies `any` (§12.1). An
`impl`'s coverage of `I`'s methods was verified where the `impl` was declared, or
for each of its instances where it depends on a length that depends on its
binders (§11.3 `iface.impl.coverage`); satisfaction only confirms the relation. A
type argument that does not satisfy its constraint is a compile-time error naming
the constraint it misses. Where the type argument is built from type parameters or
`Self`, the error is reported at the declaration that writes it, whether or not
that declaration is instantiated — or, where an array length that depends on a
type parameter takes part, at each instantiation that misses (§12.3
`gen.mono.check`).

> _Example._ `func sort[T Orderable](xs *[]T) { … xs[i].Compare(xs[j]) … }`
> instantiated at `T = int` works because `pkg/builtins/lang` provides
> `impl int : Orderable` (§11.10); `int.Compare` is called directly.

`gen.satisfy.order` — Working out an instantiation (§12.3 `gen.mono.nesting`)
checks none of its type arguments against a constraint: a type argument is
checked once its instantiation is worked out, and an instantiation the check needs
is worked out and checked inside it, on the chain `gen.mono.nesting` bounds,
unless its own check is already under way there. So a constraint may need the
instantiation whose type argument it checks — a function's result type, a type's
fields or size, an interface's method signatures, an alias's target — or one whose
own constraint needs that one; neither is a cycle. With
`interface I[X any] { Get() [3]int }` and `impl A : I[[3]int]`, `G[A]` checks `A`
against `I[[3]int]` for `func G[U I[[len(G[A]())]int]]() [3]int8`, whose result
type is `[3]int8`; so does `B[A]` for
`type B[T I[[len(B[A]{}.a)]int]] struct { a [3]int; t T }`; and so do `G1[A]`
and `G2[A]` for `func G1[U I[[len(G2[A]())]int]]() [3]int8` and
`func G2[U I[[len(G1[A]())]int]]() [3]int8`. (A type parameter still may not
appear in its own constraint: §12.1 `gen.constraint.self`.) An instantiation a
constraint needs that cannot be worked out is that instantiation's error, reported
where it is named (§12.3 `gen.mono.check`), and no type argument is checked
against the constraint. A cycle met in forming a constraint is an error of the
declarations on it: a result type that depends on itself (§10.1
`func.result.acyclic`), or an array length that needs itself (§9.2
`decl.var.type-acyclic`).

`gen.no-conditional-impls` _(Constraint)_ — Neither a **conditional** impl (one
carrying an extra constraint beyond the type's own, so it applies only for certain
type arguments) nor a **specific-instantiation** impl (concrete type arguments in
the receiver, `impl Cursor[int] : …`) is allowed in v1. An `impl` on a generic type
uses only the **parameterized** form, which binds the type's parameters and applies
for *all* of them (§12.1 `gen.impl.generic-recv`) — the single mechanism, so no
impl-overlap can arise. (A **plain** type implementing a generic *interface*
instantiation — `impl IntBox : Container[int]` — is unrelated and allowed: its
receiver is not a generic instantiation.) These restrictions are v1 scope choices,
relaxable later.

## 12.5 Cross-package generics

`gen.crosspkg.body` — A consumer package monomorphizes a generic by specializing
its **body**, so the body must be available across the package boundary.
Therefore a **generic** declaration (`func f[T …]`, `type Vec[T …] struct{…}`,
`interface Container[T …] {…}`) carries its full **source-text body** in the
package's `.bni` interface file; **non-generic** declarations remain
signature-only (§16). This is the C++ "template definitions in the header"
model.

> _Note._ Binary-only distribution remains viable for everything except
> generics. `.bni` body versioning across compiler/package versions is out of
> scope for v1.

## 12.6 Enumerations

`gen.enum.no-first-class` — Binate has **no first-class enum type**. An enumeration
is expressed as a **named integer type** together with a grouped `const` block
using `iota` (§9.1):

```
type Opcode uint8

const (
    OpAdd Opcode = iota   // 0
    OpSub                  // 1
    OpMul                  // 2
)
```

The members are typed constants of the named type. Converting between the named
type and its underlying integer (or another integer type) requires an explicit
`cast` (it is a distinct type; §7.3). There is **no exhaustiveness checking** on
such a type.

`gen.enum.bitflags` — A bit-flag set uses `1 << iota`:

```
type Flags uint32

const (
    FlagRead  Flags = 1 << iota   // 1
    FlagWrite                      // 2
    FlagExec                       // 4
)
```

> _Note._ Discriminated (tagged) unions are a separate, future feature; they are
> not provided by this idiom (see Annex D once authored).
