# 9. Declarations and Scope

> **Status:** normative · **Maturity:** Stable  
> **Rule-ID prefix:** `decl`

A **declaration** binds a name to an entity — a constant, variable, type,
function, method, interface, or package. This chapter covers constant (§9.1),
variable (§9.2), and short-variable (§9.3) declarations, the `readonly`
modifier on a declaration (§9.4), lexical scope and shadowing (§9.5), the scope
levels and what may be declared at package scope (§9.6), statement scope and
temporary lifetime (§9.7), and declaration and initialization order (§9.8).
Type declarations are covered in §7.3–§7.4 and §7.12; functions, methods, and
`impl` in Ch.10–Ch.11; imports and package structure in Ch.16.

## 9.1 Constant declarations

`decl.const` — A `const` declaration binds a name to a **compile-time constant
value**. A constant has **no storage** and **no address** (`&` of a constant is
an error; §7.11), and its value is computed at compile time (Ch.6).

```
ConstDecl = "const" ConstSpec
          | "const" "(" { ConstSpec ";" } ")" ;   (* grouped — enables iota *)
ConstSpec = identifier [ Type ] "=" Expression
          | identifier ;   (* bare member: repeats the previous spec's type+expr, iota incremented *)
```

`decl.const.scalar-only` _(Constraint)_ — A constant's type shall be a **scalar**:
`bool`, `char`, an integer type, or a floating-point type (or a named-distinct
type over one of these). A non-scalar constant is rejected. Immutable *storage*
of a non-scalar value is expressed with a `readonly` variable instead (§9.4).

`decl.const.iota` — Within a grouped `const ( … )` block, **`iota`** is the
zero-based index of the current `ConstSpec`, starting at 0 and incrementing by
one per spec. It is the basis of the enumeration idiom (Ch.12). A grouped
`const` block binds `iota` for each of its specs, as if the spec's type and
expression — the ones it writes or, for a bare member, the ones it repeats —
were in a block of their own, nested in the scope the group is declared in,
that declares `iota` as the spec's index. The scope rules of §9.5 then apply:
`iota` denotes the index throughout the type and expression, in a function
literal there too, however deeply nested, except within the scope of a
declaration named `iota` written in such a function literal (a grouped `const`
block written there binds its own for its specs); a declaration in a scope
around the group — the scope the group is declared in or one enclosing it, a
file's imports, the package — does not hide it. Code outside the spec, such as
a generic's declaration, is not in that block: `iota` there keeps its own
meaning even when the spec instantiates the generic. A non-grouped `const`
declaration binds no `iota`, so `iota` in one written in such a function
literal is the enclosing spec's index, like any other use there. A bare member
belongs only in a grouped `const` block, after a spec with an expression for it
to repeat: a non-grouped `const` declaration with no expression is an error,
wherever it is written, and so is a grouped block's first spec with no
expression, which leaves the bare members after it nothing to repeat. Outside
every grouped `const` block `iota` has no predeclared meaning: a use there (a
single non-grouped `const X = iota` at package scope or in a function body, for
example) is an `undefined: iota` error unless a declaration named `iota` is in
scope. It is not a universe-scope binding.

`decl.const.acyclic` _(Constraint)_ — A constant's value may not depend on the
constant itself. It depends on the value of each constant its initializer names
outside the operands of `len`, and on what the value of each `len(e)` in it, not
within another's operand, needs (§9.2 `decl.var.type-acyclic`): e's head type,
when e spells its type at its head, or else, throughout e (a function literal's
body included), the type of each variable and the value of each constant it names
outside its array lengths, each type written in it, and the result type of each
function or method it calls, not its parameters' types. So
`const K = len(f(K))`, for `func f(x int) [3]int`, is 3, as is
`const K = len(pick(func() int { return K }))`, while `const K = len([K]int{})`
depends on K through its head's length, and
`const K = len(h(func() int { var a [K]int; return 0 }).arr)` through a type its
operand writes. A constant's declared type is the type its spec writes after
its name or, for a bare member, the one it repeats (`decl.const.iota`); its
value also depends on what that type depends on (§9.2
`decl.var.type-acyclic`). A constant
whose value depends on itself, directly or through other declarations, is an
error ("constant definition cycle"): `const A = B` with `const B = A`;
`const K = len([K]int{})`; `const K = len(D)` with `var D = S{k: K}.a`, whose
initializer spells no type at its head; `const A W[[A]int8] = 3`, for
`type W[T any] int8`, through an array length its declared type writes.

`decl.const.redeclare` _(Constraint)_ — Declaring with `const` a name already
declared in the **same** block scope — a parameter, an earlier declaration of the
block, or an earlier member of the same group — is an error ("redeclared in this
scope"), as for `var` (`decl.var.redeclare`). A `const` in an inner block may
instead shadow an outer name (§9.5).

## 9.2 Variable declarations

`decl.var` — A `var` declaration binds a name to **storage** of a given type. A
variable has an address: `&x` yields `*T` (or `*readonly T` for a `readonly`
variable; §9.4).

```
VarDecl  = "var" VarSpec
         | "var" "(" { VarSpec ";" } ")" ;   (* grouped *)
VarSpec  = identifier Type [ "=" Expression ]
         | identifier "=" Expression ;
```

`decl.var.zero-init` — A variable declared without an initializer is
**zero-initialized**: numeric types to 0, `bool` to `false`, pointers and
function values to `nil`, slices to the empty (no-backing) value, and aggregates
field/element-wise. With an initializer `= e`, `e` shall be assignable to the
variable's type (Ch.8); the type may be omitted when it is inferred from `e`.

`decl.var.extern` — In a package interface file (`.bni`), a `var X T`
declaration with **no initializer** declares an exported variable whose storage
and initial value are provided by the package's implementation (`.bn`); it is a
declaration, not a definition (Ch.16).

`decl.var.extern.no-init` _(Constraint)_ — A `var` declaration in a package
interface file (`.bni`) has **no initializer**: `var X T = e` or `var X = e`
there is an error, since the declaration only declares the variable
(`decl.var.extern`).

`decl.var.redeclare` _(Constraint)_ — Declaring with `var` a name already
declared in the **same** block scope is an error ("redeclared in this scope").
(A declaration in an inner block may instead shadow an outer one; §9.5.) At
**package** scope, two top-level declarations with the same name — of any kind —
are likewise an error.

`decl.var.type-acyclic` _(Constraint)_ — A package-level variable's type may not
depend on the variable itself. Its type is its declared type, or else its
initializer's. An initializer that spells its type at its head has that type
before its operands are checked: a function literal (a function value of its
signature), a composite literal of a written type (not `[...]T`), a `cast` or
`bit_cast` (its target type), and a call of a function of the package or of an
imported one, of a generic function's instance, of a method of a package
variable, or of a function literal written where it is called (the function's
one result; for a method, the method's result and, of the variable's type, the
declarations the method is found through, as below). A generic function's
instance needs only the type arguments its result reads, as a call needs none
of its parameters' types: with `func P2[U any, T any]() T`, the head type of
`P2[[K]int8, [3]int8]()` is `[3]int8`, whatever K is. Any other
initializer's type depends, throughout the initializer (a function literal's
body included), on the type of each variable and the value of each constant it
names outside its array lengths, on each type written in it, and on the result
type of each function or method it calls, not on its parameters' types. A type
depends on each variable whose type, and each constant whose value, the value of
an array length written within it needs. The value of `len(e)` needs e's type,
found as an initializer's is: the type e spells at its head, or else, throughout
e (a function literal's body included), the type of each variable and the value
of each constant it names outside its array lengths, each type written in it,
and the result type of each function or method it calls. So `len(v)` needs v's
type, `len(pick(func() int { return len(v) }))` only pick's result's,
`len(h(func() int { return len(v) }).arr)` v's and h's result's, and
`len(f(Z).arr)`, for `func f(x [len(V)]int) S`, f's result's, not V's type. Of
e's type, `len(e)` needs
only the array its length is read from — through a named type's underlying
type, an alias or `readonly` — not the types that array holds: with
`type S struct { x [len(V)]int }` and `var V [3]S`, S's x is a `[3]int`, whatever
S holds, while with `type S [len(V)]int` and `var V S`, S's length would need
itself, and has no value (§7.5 `type.array.form`). A call of a method of a
package variable needs, of the variable's type, only the type declarations the
method is found through (one pointer level included, §10.6
`func.method.auto-deref`), not the array lengths written in them nor the types
they hold: with `func (t T) m() [3]int8`, `var W T`, `type J = [len(V)]int8` and
`var V [len(W.m())]J`, V is a `[3]J` even with `type T [len(V)]int8`, and with
`var V = W.m()` V is a `[3]int8`. A field selected on a package variable,
directly or on a field selected so (`W.b`, `W.s.b`), needs, of the variable's
type, only the type declarations the field is found through (one pointer level
included, §13.8 `expr.member`) and the field's own type, not the other fields'
types: with `type T struct { a [len(V)]int8; b [3]int8 }` and `var W T`,
`var V = W.b` is a `[3]int8`, and with `b [3]J` in its place,
`type J = [len(V)]int8` and `var V [len(W.b)]J`, V is a `[3]J`. A field
selected on the way has its type needed too, a named type through its
declaration alone and any other whole: with
`type T struct { s struct { b [3]int8; c [len(V)]int8 } }`,
`var V [len(W.s.b)]int8` needs s's whole type, whose c needs V. A variable
whose type depends on itself, directly or through
other variables, is an error ("variable type cycle"): `var v [len(v)]int`;
`var u = [len(u)]int{}`;
`var w = h(func() int { var a [len(w)]int; return 0 }).arr`, through a type its
initializer writes; `var a [len(b)]int` with `var b [len(a)]int`;
`var b = [len(a)]int{}` with `var a = b`; `var a = len([len(b)]int{})` with
`var b = h(a).arr` (b's initializer spells no type at its head, so b's type
depends on a's, whatever h's parameter). Not a cycle: `var b = [len(a)]int{}`
with `var a = h(b)`, for `func h(x [4]int) [3]int` — a's type is h's result,
`[3]int`, so b is a `[3]int`, which h's parameter then rejects. A cycle made
only of reads of values is §17.2 `prog.init.var-cycle`'s.

## 9.3 Short variable declarations

`decl.shortvar` — Inside a function, `:=` declares one or more variables with
types inferred from the right-hand side:

```
ShortVarDecl = IdentifierList ":=" ExpressionList ;
```

The left-hand side is a list of identifiers. A multi-valued right-hand side
(a single call returning several values) distributes positionally to the
left-hand names; otherwise the right-hand side has one expression per name, and
each name takes the value of the expression in its position. Every right-hand
expression is evaluated, left to right, before any name is bound, so a name the
statement declares is not in scope in its own right-hand side — an occurrence
there denotes the binding already in scope (`x := x + 1`; `a, b := b, a`
exchanges the values of `a` and `b`). A blank identifier `_` on the left is
skipped — the corresponding right-hand value is still evaluated, but no name is
bound. Each non-blank name is bound in the current scope with the right-hand
value's (default; Ch.6) type; a right-hand `nil`, which has no default type, is
an error (§7.7 `type.nil.literal`).

`decl.shortvar.no-new-name-rule` — Unlike Go, `:=` does **not** require that at
least one name on the left be new, and re-using a name already bound in the same
scope rebinds it rather than being an error. (The redeclaration errors of
`decl.var.redeclare` and `decl.const.redeclare` apply only to the `var` and
`const` forms.)

`decl.shortvar.duplicate` _(Constraint)_ — A non-blank name may appear at most
once on the left of one short variable declaration: `a, a := 1, 2` is an error
(the first binding could never be used — it is not in scope on the right-hand
side and is replaced at once). `_` may appear any number of times
(`_, _ := f()`).

> _Note (grammar disambiguation)._ A statement beginning with an expression list
> is parsed as an expression list first; the `:=` token then reinterprets the
> left-hand expressions as declared names (disambiguation rule D1, Annex A).

## 9.4 The `readonly` modifier on declarations

`decl.readonly.var` — A variable may be declared `var x readonly T = …`: it has
storage and an address (`&x` → `*readonly T`) but the value at that location is
**not writable through that variable** — `x` cannot be reassigned or mutated
through `x`. This is how immutable *storage* of any type (including non-scalars,
which `const` cannot express) is written. `readonly` here is the type modifier
(§7.11), not the `const` declaration.

`decl.readonly.param` — The **outermost** `readonly` on a function **parameter**
type is local discipline only: it documents that the parameter is not reassigned
in the body and is **not** part of the function's signature (it is ignored for
signature matching and function-value assignability; §7.11). Element-level
`readonly` inside a parameter type *is* significant.

## 9.5 Blocks and lexical scope

`decl.scope.block` — A **block** is a (possibly empty) sequence of declarations
and statements in braces; function bodies, the bodies of `if` and `for`, and each
`switch` case clause's body are blocks (Ch.14); the variables a `for` statement's
header declares are scoped to that statement (§14.9 `stmt.for.scope`). The scope of
a name declared in a block extends
from the declaration to the end of the innermost enclosing block.

`decl.scope.shadow` — A declaration in an inner block may **shadow** a name from
an enclosing scope (including a predeclared universe name); within the inner
block the inner name is the one in scope. Shadowing is permitted and is **not
currently diagnosed**.

> _Open._ The design intent is that shadowing, while permitted, be flagged by an
> advisory diagnostic — necessarily a **lint** concern, since the compiler emits
> errors only, never warnings (§1). No shadowing lint exists yet; this rule
> describes the implemented behavior.

`decl.blank` — The **blank identifier** `_` never binds a name. It may appear in
any declaring position — a `const`, `var`, `type`, `interface` or `func`
declaration; a parameter, result or receiver name; a short-variable, range or
type-switch binder; a type parameter or receiver binder (§12.1); an import alias
(§16) — and there it declares **nothing**: any number may appear in one scope,
and `_` never becomes a name that can be referred to (not even as `pkg._`). A
blank declaration is still **checked** — its type, initializer, signature, body
or methods — so it can serve as a compile-time assertion that its constituents
are valid; a blank `var`'s initializer is still evaluated; a blank declaration
in a `.bni` exports nothing and needs no counterpart in a `.bn`. `_` is never an
operand: reading it (`x := _`) is an error; as an assignment target it discards
the value (§14 `stmt.assign.blank`). A struct field named `_` is unnamed padding
(§7.4 `type.struct.decl`). A **method** or an **interface method** may not be
named `_`: a method exists to be called by name, or to fill a method set.

## 9.6 Scope levels and package-scope declarations

`decl.scope.levels` — There are these scope levels, innermost last:

- **universe** — the predeclared scalar **type** names (Ch.5), the predeclared
  interface `any` (Ch.7), and the predeclared function `panic` (§15.7) — all of
  which may be shadowed by an inner declaration. (The constant
  keywords `true`/`false`/`nil` and the builtin-operation keywords such as
  `make`/`len` are reserved, not shadowable; and `iota` denotes a spec's index
  only inside a grouped const block, and is not a universe binding; §9.1.)
- **package** — the names declared at the top level of a package, visible
  throughout the package's `.bn` files; a name the `.bni` declares is visible in
  the `.bni` too and is exported, while one only a `.bn` declares is not visible
  in the `.bni` (§16.4 `pkg.export`, §16.5 `pkg.bni.self-contained`).
- **file** — the names a source file's imports bind, visible throughout that file
  and in no other (§16.3 `pkg.import.scope`).
- **block** — names declared inside a function body or a nested block (§9.5).

`decl.scope.package-decls` — At **package scope** the permitted declarations are:
type declarations (§7.3–§7.4, §7.12), function and method declarations and `impl`
declarations (Ch.10–Ch.11), interface declarations (Ch.11), `const` and `var`
declarations (§9.1–§9.2), and (at file scope) `import` declarations (Ch.16).

`decl.type.package-only` _(Constraint)_ — `type` declarations are package-level
only; a function-local `type` declaration is a parse error (§7.3).

## 9.7 Statement scope and temporary lifetime

`decl.scope.statement` — Each statement establishes an implicit innermost scope
for the **temporaries** produced while evaluating it. A temporary managed value
created during a statement lives until the end of that statement, at which point
it is released (its destructor runs; Ch.18). This statement boundary is the unit
of temporary lifetime.

`decl.scope.statement.header` — The temporaries a compound statement's header
produces belong to the compound statement: they live until its end, its body
included. So an `if` statement's condition's temporaries, an `else if`'s
included, live until the end of the `if` statement; a `switch` statement's tag's
and case expressions', and a type switch's subject's (§14.10), until the end of
the switch; and a range loop's operand's until the loop exits (§14.9
`stmt.for.in.operand`). A `for` condition is evaluated before each iteration,
and each evaluation's temporaries live until the end of the iteration it begins
— after the body, before the post statement — or, for the evaluation that ends
the loop, until the loop is left. However the statement or the iteration is left
— at its end, or by a `break`, `continue` or `return` — the header's
temporaries are released once, after the deferred blocks of the blocks left
(§14.13 `stmt.defer.exit`).

> _Note._ The full reference-counting semantics of temporaries — including that
> a raw borrow of a temporary's backing must not outlive the statement (a
> use-after-free is programmer error, not suppressed) — are specified in Ch.18
> (`mem.temporary`).

## 9.8 Declaration and initialization order

`decl.order.forward` — Within a package, declarations may appear in any order; a
declaration may refer to a name declared later in the package. Forward
references resolve through the retained/deferred-validation model rather than
requiring prototypes (Ch.17). A non-interactive program is fully validated
before execution begins.

`decl.order.init` — Packages are initialized in **dependency order** (a package's
imports are initialized before it; the dependency graph is acyclic), and a
package's own top-level `var` initializers likewise run in dependency order
(§17.2 `prog.init.order` / `prog.init.var-cycle`). There is **no `init()`
function**: a package has no implicit initializer hook beyond the
initialization of its package-level variables. Program startup and the `main` entry point are specified
in Ch.17.

`decl.order.nesting` _(Constraint)_ — Working out a function's or method's
result type can need another's worked out first, and that one another, and so
on: with `const Z = len(V0.M())`, `var V0 *I0` and
`interface I0 { M() [len(V1.M())]int8 }`, Z's value needs the result type of
I0's M (`len(e)` needs the type e spells at its head, §9.2
`decl.var.type-acyclic`), whose array length needs the result type of I1's M,
and so on. An implementation may bound the length of such a chain of result
types worked out one inside another. The bound is implementation-defined and at
least 128 (§21.4). Which result types are worked out inside which is the
implementation's: one that works out the result types a declaration needs
before the declaration itself does not nest them, so a program with a longer
chain may be accepted.
