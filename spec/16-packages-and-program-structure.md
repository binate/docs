# 16. Packages and Program Structure

> **Status:** mixed · **Maturity:** Stable core (build constraints §16b are an arch/os MVP)  
> **Rule-ID prefix:** `pkg`

A **package** is the unit of compilation and the unit of namespacing. This
chapter covers source files and the package directory (§16.1), the package clause
(§16.2), imports (§16.3), the exported surface and visibility (§16.4), the `.bni`
interface-file contract (§16.5), and package resolution and identity (§16.6). The
annotation system, build constraints, and the foreign-function boundary are in
[§16.7–§16.9](16b-build-constraints.md). Program initialization, the `main` entry,
and termination are Ch.17.

## 16.1 Source files and the package directory

`pkg.files` — A package is a **directory of `.bn` implementation files**, a
single **`.bni` interface file** that sits beside that directory (same parent,
same base name), or **both** (the implementation directory may additionally
carry assembly files, §16.10 `pkg.asmfile`):

```
pkg/
  foo.bni        # the interface file (the package's public surface)
  foo/           # the implementation directory
    a.bn
    b.bn
```

All `.bn` files of a package declare the same package string (§16.2) and are
**merged** (in sorted filename order) into one logical package. A package needs at
least **one** of the two surfaces: a `.bni`-only package (no implementation
directory) and an implementation-only package (no `.bni`) are both valid; only
the absence of **both** is an error (a message of the form `package "<path>"
not found`).

`pkg.files.test` — A file whose name ends in `_test.bn` is **excluded** from its
package unless that package is being built for testing (Ch.20); test files thus
do not contribute to the normal package surface.

`pkg.source.nesting` — A source file's expressions, statements and blocks
**nest**, each one level deeper than the construct it is directly part of: a
function's or function literal's body block than the function or literal, a
statement than its block, an expression than the statement or declaration it is
part of, and an operand, a parenthesized expression, an argument, an index or a
composite literal's element than its expression — an element in brackets after
an expression counts as an expression whether it is an index or a generic type
argument, which the syntax does not tell apart. A block statement is a statement
holding a block, two levels; a `switch` case clause's body is a block (§9.5
`decl.scope.block`), one level deeper than the `switch`; a `for` statement's
init and post statements are one level deeper than the `for`; and the `if` after
an `else` is one level deeper than the `if` before it. Binary operators are
left-associative and postfix operators apply left to right (§13.2
`expr.associativity`), so in `a + b + c` the `a` is one level deeper than the
`c`: a chain of n binary operators of one precedence, or of n selectors, calls
and indexes (`a.b(c)[d]`), holds its first operand n levels deeper than the
chain. Type expressions do not nest by this count — a type's own nesting is
bounded by `type.named.depth` (§7.3) — except that a parenthesized type's type,
which adds no type depth, is one level deeper than its parentheses; an
expression within a type, such as an array's length, is one level deeper than
the construct the type is part of. An implementation may bound the nesting
depth; the bound is implementation-defined and at least 256 (§21.4), and a
source file nesting more deeply may be rejected (§2.2
`conf.implementation.limits`).

## 16.2 The package clause

`pkg.clause` —

```
SourceFile    = [ Annotation ] PackageClause ";" { ImportDecl ";" } { TopLevelDecl ";" } ;
PackageClause = "package" string_literal ;
```

Every source file begins with a package clause (after an optional leading
annotation block, §16.7 — the package-clause annotation slot is the build-constraint
file gate of §16.8; the canonical `binate.ebnf` carries this slot). The package name
is a **string literal** — the
package's **import path** — not an identifier: `package "pkg/binate/parser"`. The
string is the same one used to `import` the package; there is no separate short
package identifier (the qualifier used at a call site comes from the import path,
§16.3). A missing or misplaced package clause is a syntax error.

`pkg.clause.path` _(Constraint)_ — A package path, the string of a package clause
and of an import, is one or more **segments** separated by `/`, each a non-empty
sequence of ASCII letters, decimal digits and `_` (`pkg/binate/parser`,
`my_lib/v2`). Any other path is an error: one with an empty segment (a leading,
trailing or doubled `/`) or with another character (`pkg/ev.il`, `pkg/my-lib`). (A
package path is spelled into the symbol names of what its package declares, which
draw on that set alone.)

## 16.3 Import declarations

`pkg.import` —

```
ImportDecl = [ Annotation ] "import" ImportSpec
           | [ Annotation ] "import" "(" { ImportSpec ";" } ")" ;
ImportSpec = [ identifier ] string_literal ;
```

Imports appear after the package clause and before the top-level declarations
(file scope only — there is no block-scoped import). The import path is a string
literal equal to the imported package's package clause. An import may be written
singly or in a parenthesized group, and may carry an optional **alias**
identifier before the path string. An imported member is referenced
**qualified** as `name.Member`, where `name` is the import path's last segment (or
the alias, when given).

`pkg.import.qualifier` _(Constraint)_ — An import's name is not a value: it appears
only as the qualifier of one of its package's members, `name.Member`. Read as an
expression on its own — `var p = testing`, `f(testing)`, an operand of `==` — it is
an error.

`pkg.import.name` _(Constraint)_ — An import with no alias is named by its path's
last segment, which must then be an identifier (§5.3) that is no keyword (§5.4,
§5.5) and not the blank identifier `_`: `import "pkg/9x"`, `import "pkg/len"` and
`import "pkg/_"` are errors. With an alias each is valid: `import n "pkg/9x"`, or
`import _ "pkg/_"` to import a package for its initialization alone
(`pkg.import.blank`).

`pkg.import.scope` — An import binds its name in the **file scope** of the source
file that declares it (§9.6 `decl.scope.levels`): the name is visible throughout
that file and in no other. The other files of the package, its `.bni` among them,
see none of a file's imports, so a file imports each package it names, whichever of
the package's other files import it too, and two files may bind one name to
different packages. A generic declared in a file resolves its names in that file,
wherever it is instantiated (§12.3 `gen.mono.check`). This holds for every package,
a main program of several files among them.

`pkg.import.conflict` _(Constraint)_ — An import may not bind the name of a
package-level declaration of its package, whether that declaration is in the
importing file or in another: the import does not shadow the declaration, though
file scope lies within package scope; the program is rejected.

`pkg.import.blank` — When the import alias is the **blank identifier** `_` (`import
_ "pkg/foo"`), the import binds **no** qualifier — the package's members cannot be
referenced through it — but the package still joins the import graph (`pkg.acyclic`)
and is **initialized** in dependency order (§17.2 `prog.init.order`). Such a
**side-effect-only** import runs a package's initialization without naming it. It is
intentional, so it is exempt from the `unused-import` **lint** (`bnlint`) — the
compiler itself never diagnoses an unused import (Binate emits no compiler
warnings).

`pkg.import.once` _(Constraint)_ — A source file imports a package **at most once**:
two of its imports with the same path are an error, whatever names they bind — the
same name twice, two different names, or the blank identifier `_` for either or
both. The rule is per file: the files of a package, its `.bni` among them, may each
import the same package, each under a name of its own. An import its build
constraint drops does not count (§16.8 `pkg.build.gate`), so imports of one
package gated to disjoint conditions coexist, as declarations do
(`pkg.build.variants`).

## 16.4 The exported surface and visibility

`pkg.export` — A package's **exported surface is its `.bni`**: a symbol is
visible to importers **iff it is declared in the package's `.bni`**. There are no
per-symbol visibility keywords (no `pub`), and — unlike Go — **identifier
capitalization carries no visibility meaning**. A symbol declared only in a `.bn`
is **package-private**: usable within its own package's `.bn` files (not in its
`.bni`, `pkg.bni.self-contained`), but a cross-package reference to it
is a compile error ("undefined"). This holds for methods too: a method only a
`.bn` declares is package-private even on a type the `.bni` exports — another
package cannot call it, take it as a method value, or bind it in an `impl` —
and only an `impl` in that `.bn` may bind it. So does an `impl` only a `.bn`
declares: it makes its receiver satisfy its interfaces — to construct an
interface value (§11.8 `iface.construct.visible-impl`) or to satisfy a
constraint (§12.4 `gen.satisfy`) — only in that package's `.bn` files, not in
another package or in the package's own `.bni`.

> _Note._ Capitalizing exported names (and lower-casing private ones) is the
> recommended **style**, but it is a convention only — the compiler determines
> visibility solely from `.bni` membership. A package with no `.bni` exports
> nothing through an interface (its surface is taken from the `.bn` directly only
> where that is the package's sole surface).

## 16.5 The `.bni` interface-file contract

`pkg.bni` — The `.bni` declares the package's public API. It is parsed like a
`.bn` with **one** difference (§16.5.1), and each declaration kind has a defined
meaning at the boundary:

- **`type`** — A type fully defined in the `.bni` is the **authoritative**
  definition (it is not redefined in the `.bn`). A body-less `type Foo` is a
  **forward / opaque** declaration (`pkg.bni.opaque`, §7.12): the full definition
  is private to the `.bn`, and importers may hold a `@Foo`/`*Foo` but cannot
  access its fields or take its size.
- **`const`** — A `const` is declared in **exactly one** of the `.bni` (→
  exported) or the `.bn` (→ package-private), **never both**: there is **no
  extern `const`** (a constant has no storage to link — it resolves at each use
  site). A `.bni` `const` carries its full initializer expression, which
  resolves against the `.bni` alone (`pkg.bni.self-contained`): it may name the
  `.bni`'s other constants and the exported constants of packages the `.bni`
  imports, but not a constant only the `.bn` declares.
- **`var`** — A `.bni` `var X T` (with **no initializer**) is an **extern**
  declaration: the storage lives in the package's `.bn`, which must define `X`
  with an **identical** type (including any `readonly` modifier). (So `var` *can*
  be extern; `const` cannot.) A `.bni` `var` carries no initializer
  (`decl.var.extern.no-init`, §9.2).
- **`func`** — A non-generic function is **signature-only** in the `.bni` (its
  body lives in the `.bn`). A **generic** function carries its full **source-text
  body** in the `.bni` (§16.5.1), and is not defined again in the `.bn`
  (`pkg.bni.generic.once`).
- **`interface`** — declared in the `.bni` as part of the surface. An **`impl`**
  may also appear in a `.bni`, where it is part of the surface; one only a `.bn`
  declares is package-private (`pkg.export`). Either may be in a *different*
  package from the interface (the impl-split pattern, Ch.11).

`pkg.bni.consistency` _(Constraint)_ — The `.bn` definition must **match** its
`.bni` declaration. A return-type or extern-var-type mismatch between the two is a
compile error (an importer reads the type from the `.bni`, so a divergent `.bn`
would be misread).

`pkg.bni.self-contained` _(Constraint)_ —
A package can ship as its interface plus a compiled library (§16.5.1
`pkg.bni.generic`), so its `.bni` resolves names without the package's `.bn`
files: seen from the `.bni`, the package scope (§9.6 `decl.scope.levels`) holds
only the names the `.bni` itself declares. An identifier resolved in scope
anywhere in a `.bni` declaration — a type, a function or method signature, a
constant's initializer, an `impl` or a generic body — therefore denotes a name
the declaration binds itself (a type parameter, receiver, parameter, result or
local; §9.5), a name the `.bni` declares (not a member an `expose` re-exports,
§16.5.2 `pkg.expose.surface`), a package the `.bni` itself imports (§16.3
`pkg.import`), `iota` in a grouped `const` block (§9.1 `decl.const.iota`), or a
predeclared name (`term.predeclared-name`). A name only a `.bn` declares is
package-private (§16.4 `pkg.export`) and is not in scope in the `.bni`, although
the `.bni` and the `.bn` belong to the same package: a use of it there is
undefined (a message of the form `undefined: <name>`) or, if the name is also
predeclared, denotes the predeclared entity.

A selector `x.name` in a `.bni` declaration (§13.8 `expr.member`) reaches what it
reaches from another package: only a method the `.bni` declares (§16.4
`pkg.export`), and no field of a type the `.bni` declares opaque; nor may the
`.bni` form a value of, or take the size of, such a type (§7.12). Likewise an
`impl` in the `.bni` binds only methods the `.bni` declares, and an `impl` only
the `.bn` declares makes no type satisfy an interface there (§16.4
`pkg.export`). A `.bni`'s generic bodies are monomorphized in its importers
(§16.5.1), and its `impl`s are checked by importers that read only the `.bni`,
so they see the package exactly as an importer does.

### 16.5.1 Generic bodies travel in the `.bni`

`pkg.bni.generic` — The single parse-time difference between a `.bni` and a `.bn`
is that a **generic** declaration carries its body in the `.bni` while a
non-generic function does not. A consumer **monomorphizes** an imported generic
from that source-text body (Ch.12) — the "template in the header" model. This is
the **one exception to binary-only distribution**: a package can otherwise ship
as interface + compiled library with no source, but a package exporting a generic
must ship that generic's body in its `.bni`.

`pkg.bni.generic.once` _(Constraint)_ — A generic function, or a method of a
generic type, whose definition the `.bni` carries is not defined again in the
`.bn`: a second definition of the same name (for a method, on the same receiver
base type) is a compile error (a message of the form `generic function <name> is
defined in both the .bni and the .bn`). One that only the `.bn` defines is
package-private (§16.4 `pkg.export`).

### 16.5.2 Whole-package re-export (`expose`)

`pkg.expose` — An `expose` declaration in a package's `.bni` re-exports another
package's **entire exported surface** as part of this package's surface:

```
ExposeDecl = "expose" string_literal ;
```

Written `expose "P"` in package **A**'s `.bni`, it makes every member of package
**P**'s exported surface (§16.4) part of A's surface, so a consumer that
`import`s A may reference P's member `X` as `A.X`. `expose` is a **contextual
keyword**: it is recognized only as the lead-in of a top-level declaration and
is an ordinary identifier everywhere else, so it reserves nothing language-wide
(§5). A **forwarder** — a `.bni` with one or more `expose` declarations and no
implementation directory — is a valid `.bni`-only package (§16.1); a package may
equally combine its own declarations with `expose`s to present several packages
as one surface (an aggregator). The two motivating uses are **refactor/rename**
(promote `pkg/stdx/foo` to `pkg/std/foo` and leave `pkg/stdx/foo.bni` as
`expose "pkg/std/foo"`, so existing `import "pkg/stdx/foo"` consumers keep
compiling against the same entities and migrate at leisure) and **internal
structuring**.

`pkg.expose.bni-only` _(Constraint)_ — `expose` is permitted **only in a
`.bni`** — it defines part of the package's public surface, which lives in the
`.bni` (§16.4). An `expose` in a `.bn` is a compile error (a message of the form
`expose is permitted only in .bni interface files`).

`pkg.expose.identity` — Re-export is by **identity, never a copy**: the member
reached as `A.X` **is** P's original entity `X` — the same *type identity* for a
type, the same *storage* for a `var`, the same *symbol* for a `func`, the same
*value* for a `const`. Consequently code written against `A.X` and code written
against `P.X` name one entity and interoperate. (An exposed **interface** shares
P's interface type identity directly — no alias node is synthesized — and a
type's `impl`s dispatch through the exposed type without re-export, since impl
and type identity already key on the resolved target package, Ch.11.)

`pkg.expose.surface` — `expose` extends **only A's exported surface**; it does
**not** bring P's names into A's own scope. It is **not** an import, and Binate
has no dot-import — references are always qualified (§16.3). If A's `.bni` or
implementation needs to *use* P, it writes an ordinary `import "P"` separately
(`pkg.bni.self-contained`).
An exposed package's names therefore can never collide with A's package-private
(`.bn`-only) names.

`pkg.expose.flat` — Re-exported members appear **flat**: a consumer sees `A.X`,
not `A.P.X` (a package is neither a value nor a member of another package).

`pkg.expose.transitive` — `expose` is **transitive**: if P exposes Q, then a
package A that exposes P also re-exports Q's members. Injection proceeds in
dependency order, so a chain `A → P → Q` surfaces Q's members through A.

`pkg.expose.conflict` _(Constraint)_ — A name reachable through **two** `expose`
declarations for **two different** declarations, or through an `expose` **and** A's
own exported declaration of the same name, is a **compile error** that names both
origins — a message of the form `X: exposed by both "P" and "Q"` (two exposes) or
`X: exposed by "P" conflicts with this package's own declaration of the same name`
(expose vs. own declaration). (Because `expose` is surface-only, A's private names
are never involved in a collision.) Two `expose` declarations of the **same**
package are not such a conflict: a repeated `expose "P"` is idempotent (it
re-exports nothing new; `bnlint`'s `doubled-expose` rule flags it). Nor are two
`expose` declarations that reach **one** declaration by different paths,
`expose "P"` beside `expose "Q"` where Q's `.bni` itself exposes P
(`pkg.expose.transitive`), or two forwarders that each expose P: re-export is by
identity (`pkg.expose.identity`), so the name denotes P's entity either way.

`pkg.expose.dep` — `expose "P"` makes A **depend on** P: P is loaded, checked,
and initialized before A, exactly as an `import` edge would (Ch.17). `expose`
and `import` edges share one import graph, so a cycle involving an `expose` is
rejected by the acyclicity constraint (§16.6, `pkg.acyclic`). A **pure forwarder
has no initializer and defines none of the members it exposes**: A's edge makes P
part of the program and every `A.X` resolves to P's entity, so a program that
reaches P only through A uses P's own entities, initializer and impls. What a
pure forwarder does emit is what any package emits: its `__Package()` accessor
and reflection descriptor (`pkg.package-accessor`), which describe none of the
exposed members (`pkg.expose.reflect`), and its share of the satisfaction
registry (§7.13.14 `type.layout.satisfaction`, whose layout is informative): its
part of the registry's search structure and, as any package that reaches an
interface may, a weak copy of the token that stands for that interface in the
registry's `(dynamic-type, J)` keys, which the link coalesces.

`pkg.expose.reflect` — An exposed member is reflected under its **home
package**: `A.X` is described by P's reflection descriptor entry for `X`
(Ch.20), not by a copy synthesized in A — a direct consequence of
`pkg.expose.identity` (a pure forwarder emits no descriptor entries for the
members it exposes).

## 16.6 Package resolution and identity

`pkg.resolve` — An import path is resolved to files on disk by searching a list
of **roots**. The interface (`.bni`) and the implementation directory are
resolved on **two independent search paths** (so a package's interface and
implementation may come from different roots), each **first-match-wins**. The
**project root** is highest priority, so a project-local package **shadows** an
external one of the same path.

`pkg.resolve.public` — By convention, an import path beginning with **`pkg/`**
names a **searchable ("public")** package found via the full search path; a
non-`pkg/` path names a package that is **local** to the project. This is a
layout convention realized by where the search roots point, not a rule the loader
hard-codes.

`pkg.identity` — A package's identity — and therefore the identity of the types
it declares and the symbols it links — is its **full import path**, not the
path's last segment. Two packages whose paths share a last segment (e.g.
`pkg/alpha/widget` and `pkg/beta/widget`) are **distinct**, and a type named
`Box` in one package is a different type from a `Box` in another
(`main.Box ≠ pkg/dep.Box`); a cross-package assignment between same-named,
different-package types is rejected (§7).

`pkg.acyclic` _(Constraint)_ — The package **import graph must be acyclic**. An
import cycle is a compile error (a message of the form `import cycle: <path>`).

`pkg.package-accessor` — Every package additionally has a compiler-synthesized
`__Package()` accessor — present in every package without any `.bni` declaration —
that returns the package's reflection descriptor (Ch.20). (The `main` package and
program entry are Ch.17.)

> _Implementation note._ Under the bytecode VM the accessor is bytecode, and the
> descriptor it returns lives in memory the VM owns (§20.3 `pkg0.reflect.vm-gap`).
