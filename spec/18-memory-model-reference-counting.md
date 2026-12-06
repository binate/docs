# 18. Memory Model: Reference Counting and Object Lifetime

> **Status:** mixed · **Maturity:** Stable axioms (the ownership-transfer convention is DECIDED); move is an optimization, not a guarantee  
> **Rule-ID prefix:** `mem`

Binate manages memory by **reference counting** — not a garbage collector, and
not ownership/borrowing. A **managed** value (`@T`, `@[]T`, `@func`, `@Iface`)
owns a reference to a reference-counted allocation; a **raw** value (`*T`,
`*[]T`, `*func`) **borrows** and holds **no** count. This chapter defines the
object lifecycle (§18.1–§18.2), copy and assignment semantics (§18.3), temporary
and scope lifetime (§18.4), ownership transfer (§18.5), the move optimization
(§18.6), and the no-leak contract with its user-error escape hatches (§18.7). The
byte layout of the management header is §7.13; this chapter specifies behavior.

Where a rule is most error-prone, prose is supplemented by an **operational**
rule over an abstract machine state — a heap of managed allocations with a
reference count `rc(o)` per allocation `o`. Where both are given, **the prose is
authoritative** (§4.6).

## 18.1 The reference-counting invariant and the axioms

`mem.invariant` — The governing invariant is **`rc(o) == 0` means dead**: every
live reference to a managed allocation `o` is reflected in `rc(o)` (except an
**immortal** static-managed allocation, whose count is a fixed sentinel — §18.2).
An allocation
with any live reference has `rc(o) > 0`; when `rc(o)` reaches 0 the allocation is
destroyed (§18.2). A fresh allocation (`make`, `make_slice`, `box`) begins with
`rc = 1`.

`mem.axioms` — The model rests on five axioms; the compiler emits reference-count
operations so they always hold:

1. **Alive → positive count.** A managed allocation with any live reference has
   `rc > 0`. After `make(T)`, `rc = 1`.
2. **Zero count → destroy.** When `rc` reaches 0, the destructor **must** run
   (release managed fields, then free); this is not optional and cannot be
   skipped.
3. **Copy → acquire.** Whenever a managed value is **copied** — variable
   declaration, assignment, argument passing, return, and field or element store
   — the copy is *acquired* (its referent's count is incremented, or, for an
   aggregate, its managed fields are). There are no exceptions (the "slow path").
4. **Move → release the source.** The only way to elide a copy is a **move**,
   which transfers the existing reference to the destination and leaves the
   source with no live reference to release. Moves are an **optimization** (§18.6).
5. **Assignment is copy-then-destroy.** `x = v` acquires `v` and then destroys
   the value previously in `x`, **in that order** (§18.3).

`mem.managed-vs-raw` — A **managed** value owns one reference for as long as it is
live; copying it adjusts the referent's count (§18.3). A **raw** value is a
borrow that holds **no** count — it does not keep its referent alive and does not
participate in reference counting (§7.8). Returning a freshly-allocated raw slice
or pointer from a function is therefore almost always wrong: the allocation it
borrows is released when the owning managed value dies.

## 18.2 Object lifecycle: allocation, header, destruction

`mem.header` — Every managed allocation carries a two-word **management header**
— `{refcount, free_fn}` — stored immediately before the payload, at a negative
offset (the layout is `type.layout.header`, §7.13). There is **no destructor
pointer** in the header: a value's destructor is determined by its static type
(or, for an interface value, carried in its vtable), while `free_fn` is the
allocator's deallocation step. The payload of a fresh allocation is
**zero-initialized**.

`mem.refinc` — Acquiring a reference increments the count. Acquiring a `nil`
reference, or one to an **immortal** allocation (`mem.immortal`), is a no-op.

`mem.refdec` _(operational)_ — Releasing a reference is, for a non-nil, non-immortal
allocation `o`:

```
if rc(o) == 0: abort        # over-release detected before decrement
rc(o) := rc(o) - 1
if rc(o) == 0:
    destroy(o)      # run o's destructor (mem.destructor)
    free(o)         # o's free_fn deallocates the header+payload
```

Releasing `nil` or an immortal allocation is a no-op. Releasing an allocation
whose count is **already 0** is a defined abort (an over-release / double-release
detector), not silent corruption.

`mem.destructor` — When `rc` reaches 0, the **destructor** runs **before** the
allocation is freed. It **recursively releases** the allocation's managed
contents — each managed field of a struct, each managed element of an array, and
— when a managed-slice **backing's** last reference is released — each managed
element across the **backing length** (§7.6, §7.13) — which may cascade further
destructions. The freeing step then returns
the memory. Destruction is **deterministic**: it happens exactly when the last
reference is released, not at some later collection point.

> _Note._ A managed-slice's element destruction is tied to the **backing's** last
> reference: sub-slices share one backing and one count, so the elements are
> released once, when that shared backing's count reaches 0 (§7.6). A length-0
> slice has **no backing** (§7.7) and therefore no reference and a no-op
> destructor. More generally, a managed-slice with an **unowned** backing — null,
> or an immortal-sentinel static-managed allocation (§7.13.6
> `type.layout.slice-managed.backing`) — releases as a no-op and is never freed
> (any managed elements it holds must themselves be immortal).

> _Note._ Destruction recurses: when a destructor's release of a managed field or
> element brings that value's count to 0, that allocation's destructor runs inside
> the first one. So releasing the last reference to a long chain nests one
> destruction per link — it is the chain's length (a tree's depth) that counts, not
> the number of values — and, like any recursion that deep, can exhaust the stack. A
> program that builds very long chains releases them a link at a time, each while
> the rest of the chain is still referenced, so that each release stops at its link.
> For a list of `@Node` values linked through `next`, assigning the head its
> successor does that, since the store acquires the successor before it releases the
> old head (§18.3 `mem.assign.copy-then-destroy`):
> ```
> for head != nil {
>     head = head.next
> }
> ```
> A deep tree is released the same way, holding the subtrees still to release in a
> list of their own.

`mem.immortal` — An **immortal** value carries a sentinel count (a deeply-negative
refcount) marking it as outliving **every reference** to it: acquire and release
both short-circuit on that count (no increment, no decrement, no free), so it is
never freed through the reference count. The contract is **lifetime**, not storage
class. The canonical producers are **static-managed** allocations — values emitted
into the program image rather than heap-allocated, such as string-literal backing
(§6.6) and package descriptors (Ch.20), which are additionally **read-only** (never
mutated) — but the mechanism applies to **any** value guaranteed to outlive its
references, including on a target with **no** program-image / read-only-data
section, where an immortal reference is how such data is held at all. (The
null-backing managed-slice view of §7.13.6 realizes the same lifetime contract by a
*different* mechanism — an absent backing pointer rather than a sentinel count.)

## 18.3 Copy semantics and assignment

`mem.copy` — Per Axiom 3, every place a managed value crosses into a new
location — `var`/`:=` initialization, assignment, argument passing, `return`, and
stores into struct fields and slice/array elements — **acquires** it: a managed
scalar's referent is reference-incremented, and an aggregate with managed fields
is copied field-wise (acquiring each managed field). This is unconditional in the
slow path; a move (§18.6) may elide the acquire only for an expiring source.

`mem.assign.copy-then-destroy` _(operational)_ — A store into an already-occupied
managed location follows **acquire-before-release**:

```
acquire(v)             # retain the new value first
old := *slot
release(old)           # then release the prior occupant (mem.refdec)
*slot := v
```

Acquiring before releasing makes a self-aliasing store safe: in `x = x` or
`s[i] = s[i]` the new value is the old value, and retaining it before the release
prevents it from being freed mid-store (the counts net to zero). Initializing a
**fresh** location (a `var`/`:=` declaration, a literal element, a range-variable
bind) has no prior occupant and so **skips the release** half.

## 18.4 Temporary and scope lifetime

`mem.temporary` — A managed value produced while evaluating a statement but not
bound to a named location (a `make`/`box`/`make_slice` result or a managed call
result used as a temporary) is an unnamed local of that statement's implicit
scope; it is **released at the end of the statement** (§9.7). A discarded managed
call result is therefore released, not leaked. A composite literal's storage is
likewise a statement temporary, except where §13 `expr.composite.lifetime` keeps
an addressed one alive with a `var` / `:=` binding. A deferred block's statements
have temporaries of their own, released at the end of each statement, as any
statement's are (§14.13 `stmt.defer`). An operand of `&&` or `||` is part of its
statement, so its temporaries too are released at the statement's end, whether
or not the other operand is evaluated; and a compound statement's header's
belong to the whole statement (§9.7 `decl.scope.statement.header`).

`mem.scope-exit` — A managed local is released when its **block** scope exits
(§9.5), after the deferred blocks scheduled on the block have run (§14.13
`stmt.defer.exit`). On a normal exit, each managed local declared in the block is
released; on an exit via `return`/`break`/`continue`, each block the construct
leaves exits in turn, innermost first — its deferred blocks, then its releases
(§14.13 `stmt.defer.exit`; the `return` path, §18.5). A managed local created and
dropped inside a loop body is thus balanced each iteration. The **storage** of every
local declared in a block — managed or not — likewise ends when that execution of
the block exits: a loop body's locals are new storage each iteration, and a raw
pointer that still points at a local after its block has exited is **dangling**
(dereferencing it is undefined, §21.6 `behavior.undefined`).

> _Note._ The order in which a scope's managed locals are released is not
> observable: a block's deferred blocks (§14.13) run **before** its releases, and a
> destructor's only effect is to release further references (§18.2) — so no user
> code runs between one block's releases, and their order does not affect the
> result. (An enclosing block's deferred blocks run between the inner and the outer
> block's releases, `stmt.defer.exit`.)

## 18.5 Ownership transfer

`mem.ownership.transfer` — Each managed value carries its reference count as the
number of live references. When a value is passed between contexts — **return**,
**assignment**, **argument** — ownership of one reference is transferred, leaving
the invariant (`mem.invariant`) intact on both sides.

`mem.return` — A `return` of a managed value delivers **exactly one** owning
reference to the caller; after the return the caller owns that reference. The
callee's own locals are released as it unwinds (§18.4). Two consequences worth
naming:

- Returning a **package global** (or any value that outlives the function)
  delivers a *new* reference: the object's count **rises by one** (the global
  keeps its own; the caller gets another).
- Returning a **freshly allocated** value delivers its sole reference: the count
  is **unchanged** by the round trip (the caller's new reference replaces the
  expiring temporary's). Whether the implementation realizes this as a **move**
  (transfer with no acquire) or via the slow path (acquire the return value, then
  release the temporary as it expires) is the optimization choice of §18.6 and is
  not observable; the implementation moves every fresh return — a `make`, `box`
  or `make_slice` result, a literal's managed copy, or a call result, of every
  managed kind and of a struct or array with managed fields.

`mem.param` — For the duration of a function body, the callee **owns** a reference
to each managed parameter, which it releases at scope exit (unless the parameter
is returned, `mem.return`). The **caller** passes a **borrow** — its own reference
is unaffected by the call — and each side's references are independently balanced.
(Mechanically, the callee acquires that reference on entry for `@T`/`@[]T`/`@func`;
for an `@Iface` parameter the caller instead acquires exactly one reference at the
call site, which the callee releases at exit — for a statement temporary as for any
other argument, the temporary keeping its own until the end of its statement
(§18.4 `mem.temporary`). The observable net contract is the same either way.)

`mem.borrow-arg` — A managed value passed where a **raw** parameter is expected
(`@T` → `*T`, §8.4) is passed as a **borrow**: no count is taken, and the value
must remain alive for the **duration of the call**, which the caller's own
reference guarantees.

## 18.6 The move optimization

`mem.move` — A **move** transfers an existing reference from source to destination
without an acquire/release pair, eliminating a redundant increment-then-decrement.
A move is valid **only when the source is expiring** — it will not be used again
— which holds for a statement temporary and for the last use of a local at a
`return`. A statement temporary expires at the end of its statement, so it is moved
only into a destination that lives at least that long — a variable it initializes
or is assigned to, a location it is stored into, a `return`'s result, another of the
statement's temporaries (a composite literal's field) — never into a call's
parameter, which the callee releases when it returns. It is **never** valid for a
value used again, a shared reference, or a package global.

`mem.move.optimization` — A move is an **optimization, not a language
guarantee**: the **observable behavior — when an allocation is freed — is
identical** to the slow path; only **intermediate** reference-count values (as
read by reflection) may differ. Whether to expose move as a first-class language
operation is an open question; a `move` built-in has been proposed but is not
part of the language.

## 18.7 The no-leak contract and the escape hatches

`mem.no-leak` _(Constraint)_ — A conforming implementation **must never** generate
code that leaks: every managed allocation that is created is eventually released.
Reference-count operations are **never elided across a function boundary** — the
reference-count adjustments that balance each managed parameter and returned value
are emitted at the boundary, not optimized away across it (for `@T`/`@[]T`/`@func`
this is the callee's entry acquire; for `@Iface` it is the caller's acquire at the
call site, §18.5) — and a value's destructor is reached through
a type-independent handle, so that a value created in one execution mode and
released in another carries its own counting and cleanup correctly (the dual-mode
interop contract, §19).

`mem.cycles` — Reference counting does **not** collect cycles: a cycle of managed
references keeps its own counts positive and **leaks**. This is **user error**
(Binate is not garbage-collected), and the only acceptable "leak" a program may
exhibit. **Raw** pointers are the sanctioned escape hatch for breaking a cycle —
an unowned reference that holds no count (and carries no safety net: the
programmer ensures the referent outlives it).

`mem.raw-uaf` — Using a **raw borrow** (`*T`, `*[]T`, `*func`) after the managed
value it borrows from has been released is a **use-after-free** — **user error**
and **undefined behavior** (Ch.21), not a compiler defect. So is calling a
capturing `*func` closure after the frame that holds its closure record has ended
(§10.10 `func.closure.allocation`). An implementation **must
not** suppress a release to prevent such a use-after-free: doing so would trade a
detectable fault for a silent leak, which is worse. The discipline is to own with
a managed value (`@[]T`) anything whose lifetime must extend past the borrow,
rather than to keep a raw view alive (§18.1, `mem.managed-vs-raw`). A raw copy of a
**non-capturing** function value is exempt: it stays valid for the rest of the
program's run (§10.9 `func.lit.noncapturing`).

`mem.operand-release` — Evaluating an operand does not acquire a managed value it
reads, nor the managed object a location it designates lies in (`s[i]`, `p.f`):
the program's own references keep them alive. If evaluating a **later** operand
of the same expression or statement — a call that reassigns the variable holding
the only reference, for instance — releases such a value before the operation
that uses it completes, the behavior is **undefined** (Ch.21): `f(s, g())` where
`g` reassigns `s`, or `s[g()] = v`. An implementation **must not** acquire the
operand to rescue this, which would add a reference-count adjustment the source
does not ask for.

`mem.managed-provenance` — A **managed pointer** designates the **base** of an
allocation created as its pointee type: a `@T` comes from `make(T)` or `box`
(§15.2), or is a copy of such a value, and addresses a `T` payload with its own
management header (`mem.header`). The safe language provides **no** way to form a
managed pointer to a **subobject**, or to retype one: `&x` yields a **raw**
pointer (§13.8 `expr.unary.addr`), and neither an implicit conversion (§8.1) nor
a `cast` (§8.5) relates `@A` to `@B` for distinct `A`, `B`. (A managed-**slice**
makes no such claim: `@[]T` carries a separate backing handle, and a sub-slice
addresses the interior of its backing — §7.13 `type.layout.slice-managed`.)

Consequently, managed pointers of **distinct** pointee types designate
**disjoint** objects: in a **defined** program, an access through a `@A` never
reads or modifies the object a `@B` designates, for `A` and `B` not identical.
Identity here is the ordinary type identity of §7, which for structs is
**nominal** and package-qualified (§7.4 `type.struct.named-nominal`) — so two
named structs sharing one layout are distinct, as are same-named structs from
different packages. An implementation **may** rely on this when optimizing:
forwarding or reordering an access across a store through a differently-typed
managed pointer.

Making two such pointers designate one object anyway — with `bit_cast` (§8.6) or
`unsafe_cast` (§8.7), or by reconstructing a managed pointer from a raw pointer —
and then accessing that object through either is **undefined** (Ch.21), alongside
the other raw-aliasing escapes above. The escape hatches remain available; what
is undefined is expecting the two views to stay coherent.

`mem.determinism` — Reference counting is **transparent and deterministic**:
cleanup happens at well-defined points (statement end, scope exit, last
reference), with no background collector and no non-deterministic finalization.
The remedy for an unwanted extra reference is a programmer **ownership** decision
(borrow vs own, move a temporary), not a compiler elision pass — cross-function
elision is excluded precisely because it would break dual-mode interop (§19).

> _Open._ Reference-count operations are **non-atomic**, and the language is
> single-threaded (§14.15); whether counts become atomic if shared-memory
> concurrency is added is an open question.
