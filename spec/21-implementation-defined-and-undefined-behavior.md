# 21. Implementation-defined, Unspecified, and Undefined Behavior

> **Status:** normative · **Maturity:** contracts Stable (one open reconciliation gap: optional int64/float availability — §21.4)  
> **Rule-ID prefix:** `behavior`

This chapter is the **single collected catalogue** of every point where the
language deliberately leaves a behavior **unpinned, parameterized, or
unconstrained** — a reverse index in the spirit of the C standard's Annex J.
**Every item has its normative home in an earlier chapter**; this chapter does
not re-define them. It **classifies** each item and **points back** to its home
(rule-ID + section), so a reader can see the whole behavior-latitude surface in
one place and a conformance test can cite a single catalogue entry.

`behavior.catalogue` — Where this chapter and an item's home chapter could be
read to differ, **the home chapter governs** the precise rule; this chapter is
authoritative only for the **classification** and the cross-mode-agreement
constraint (§21.3).

## 21.1 The behavior-latitude taxonomy

`behavior.taxonomy` — Each catalogued behavior falls into one of these classes
(defined in Ch.3 and used consistently):

- **target-invariant** — the same on every target (e.g. a managed-slice is
  *exactly* four words; field order).
- **target-parameterized** — determined by the compilation target's `TargetInfo`
  (pointer/int width, alignment), fixed once the target is fixed (e.g. the
  *absolute* size of a managed-slice; struct offsets).
- **implementation-defined** — the implementation **shall** fix and document a
  choice; **both execution modes must agree** on it for a target (§21.3, §21.4).
- **unspecified** — the implementation may choose, need not document, and the
  choice is **not** a target-pinned promise (§21.5).
- **undefined** — outside the language's guarantees entirely; **user error**, not
  a promised trap (§21.6).
- **backend-private** — an internal realization detail observable by neither a
  conforming program's result nor the cross-mode contract (e.g. whether a
  reference-count adjustment is inlined or a library call).

The implementation-defined class carries the extra **cross-mode-agreement** axis
the dual-mode design needs: a target-parameterized-but-fixed choice on which the
two modes **must agree** is distinct from a truly **backend-private** one.

## 21.2 What is *not* here

`behavior.not-undefined` — Binate's **undefined** class is **deliberately narrow**
— essentially the raw-pointer / `unsafe_*` / `bit_cast` / refcount-aliasing escape
hatch (§21.6). In particular the following are **defined**, not undefined, and are
catalogued under §21.7–§21.8, **not** §21.6:

- integer `+`/`-`/`*` overflow → **two's-complement wraparound** (§13.3);
- division / remainder by zero and signed `MIN / -1` → **defined panics** (§13.4);
- index / slice out of bounds → a **defined panic** (§13.9);
- a **non-negative** shift count ≥ width → a **defined** result; a **negative**
  shift count → a compile-time error (constant) or a **defined panic** (runtime)
  (§13.5);
- float operations including division by zero and `NaN` comparisons →
  **defined** IEEE-754 (§13.3, §13.6);
- out-of-range / `±Inf` / `NaN` float→integer conversion → **defined saturation**
  (§21.7).

## 21.3 The cross-mode agreement rule (the master ABI invariant)

`behavior.cross-mode` _(normative)_ — Where a target supports **both** execution
modes, the **compiled** and **interpreted** modes **shall** agree **exactly** on
the observable layout and behavior of every program on that target — including
every **implementation-defined** choice in §21.4 (notably **word size** and every
type's byte layout). This is the **master ABI invariant**; any layout divergence
is **silent data corruption** (§7.13.13 `type.layout.keystone`, §19.3
`exec.contract`).

`behavior.cross-mode.scope` — The agreement binds the **result** of every
**defined** operation. **Three** things lie outside it (and so **may** differ across
modes): an **undefined** operation (§21.6), which is unconstrained; the
observable **form** of a **defined abort** whose form is mode/target-dependent
(§21.5, e.g. nil-interface dispatch) — there, the *fact* of the abort is
guaranteed but not its precise form; and an **unspecified** value that a
reinterpretation of a value's bytes reads (§21.5, e.g. a non-capturing function
value's data word through `bit_cast`). A divergence on the **defined** result of any
**defined** operation is a **non-conformance** (§21.9), never sanctioned latitude.

## 21.4 Implementation-defined behavior

`behavior.impl-defined` — The implementation **shall** fix and document each of
the following per target; **both modes shall agree** (§21.3). Structure is stated
**target-invariantly** (a managed-slice is *exactly* four words) while absolute
magnitudes are **parameterized** by `TargetInfo`.

| Item | Class | Home |
|------|-------|------|
| Pointer / `int` / `uint` width (the **word size** `W`) — 4 or 8 bytes | impl-defined (modes must agree) | §7.13.1 `type.layout.target-info`; §7.13.2 `type.layout.scalar` |
| Scalar alignment; `MaxAlign` clamp | target-parameterized | §7.13.1, §7.13.2 `type.layout.scalar` |
| Struct field **offsets** and total **size** (the field **order** and layout **algorithm** are target-invariant) | target-parameterized | §7.13.3 `type.layout.struct` |
| Raw slice = 2 words `{data, len}`; managed-slice = 4 words `{data, len, backing, backingLen}` | structure target-invariant; sizes parameterized | §7.13.5–7.13.6 `type.layout.slice-raw`, `type.layout.slice-managed` |
| Interface value = 2 words `{data, vtable}`; function value = 2 words `{vtable, data}` (**reverse** order) | structure target-invariant; sizes parameterized | §7.13.8 `type.layout.iface-value`, §7.13.9 `type.layout.func-value` |
| Management header = 2 words `{refcount, free_fn}` at a negative offset | structure target-invariant; size parameterized | §7.13.7 `type.layout.header` |
| How a by-value aggregate parameter travels (registers, stack memory, or a pointer to a copy) | per the target's platform C convention | §7.13.11 `type.layout.byval-cutoff` |
| The **immortal sentinel** refcount value (a deeply-negative count) | impl-defined; currently unfinalized | §18.2 `mem.immortal`; §7.13.7 `type.layout.immortal` |
| Panic **message text**, **exit code**, and diagnostic **output stream** | impl-defined (modes must agree) | §17.4 `prog.terminate`; §17.5 `prog.panic.defined` |
| **Symbol decoration** / name mangling (observable in consequence; the scheme is informative) | impl-defined | §16.6 `pkg.identity`; Annex B |
| **Byte order** (endianness) of multi-byte scalars (currently little-endian; `TargetInfo` has no endianness field yet) | impl-defined (modes must agree) | §7.13.12 `type.layout.byte-order` |
| Maximum **length of the shortest chain of generic instantiations** reaching an instantiation, each named from the previous one (an implementation limit, `conf.implementation.limits`; at least 128) | impl-defined (modes must agree) | §12.3 `gen.mono.instances` |
| Number of further **generic instantiations checked for a shorter chain** to one first reached through a chain longer than the bound above (an implementation limit, `conf.implementation.limits`; at least 256) | impl-defined (modes must agree) | §12.3 `gen.mono.instances` |
| Maximum **number of generic instantiations one instantiation names**, directly or not, through fields, methods' signatures and interfaces (an implementation limit, `conf.implementation.limits`; at least 4096) | impl-defined (modes must agree) | §12.3 `gen.mono.instances` |
| Maximum **length of a chain of generic instantiations worked out one inside another**, each named in the fields, the signature, a method's signature, an interface extended, the alias target or a type parameter's constraint of the one before, or in a declaration worked out between them, whether or not a shorter chain reaches them (an implementation limit, `conf.implementation.limits`; at least 128) | impl-defined (modes must agree) | §12.3 `gen.mono.nesting` |
| Maximum **length of a chain of functions' and methods' result types worked out one inside another**, each needed by an array length in the result type of the one before (an implementation limit, `conf.implementation.limits`; at least 128) | impl-defined (modes must agree) | §9.8 `decl.order.nesting` |
| Maximum **nesting depth of a type**, and of type expressions as written, as §7.3 counts them (an implementation limit, `conf.implementation.limits`; at least 256; the current implementation allows 1024) | impl-defined (modes must agree) | §7.3 `type.named.depth` |
| Maximum **nesting depth of a source file's expressions, statements and blocks**, as §16.1 counts it (an implementation limit, `conf.implementation.limits`; at least 256; the current implementation allows 512) | impl-defined (modes must agree) | §16.1 `pkg.source.nesting` |
| Maximum **combined size** of a function's results, and of the values a function literal captures, each kept in one record (an implementation limit, `conf.implementation.limits`; at least `2^(8W−1) − 1` bytes, the largest type, §7.13.1 `type.layout.max-size`) | impl-defined (modes must agree) | §10 `func.return.count`; §10.10 `func.closure.capture` |
| Maximum **size of a function's frame** — the storage one call of it keeps: its locals, the temporaries and records it holds in memory, and the space its calls' arguments take (an implementation limit, `conf.implementation.limits`; at least enough for one local of the largest type, `2^(8W−1) − 1` bytes, §7.13.1 `type.layout.max-size`, beside the frame's own fixed overhead; the current implementation allows a frame of up to `2^(8W) − 1` bytes, the address space, except that its LLVM backend on x86-64 rejects a frame past `2^31 − 1` bytes — short of that minimum, and unlike its other modes there — because LLVM cannot address a larger one) | impl-defined (modes must agree) | §7.13.1 `type.layout.max-size`; §18.4 `mem.scope-exit` |

`behavior.impl-defined.endianness` — The **byte order** (endianness) of
multi-byte scalars is **implementation-defined**: an implementation **shall** fix
and document a single byte order per target, and both modes **shall agree** on it
(§21.3). It is observable through `bit_cast` and the representation built-ins
(Ch.15) — §7.13.12 `type.layout.byte-order`. The current implementation fixes
byte order as **little-endian** on every target, and `TargetInfo` carries no
endianness field yet; adding a `TargetInfo` endianness field (the path to
big-endian/cross-endian targets) and big-endian support is a tracked
implementation follow-up (Annex C), not done.

`behavior.impl-defined.optional-scalars` _(Draft — reconciliation gap)_ — The
design treats the **64-bit and floating-point** scalar types (`int64`, `uint64`,
`float32`, `float64`) as **optional**, available subject to target/hardware
support (the hosted-vs-freestanding conformance split, §2, §19.6). The authored
type chapter (§7.2) currently lists them among the predeclared scalars
**unconditionally**, with no availability caveat — so this latitude has **no
normative home** yet. The gap is to be closed by either adding a target-availability
caveat to §7.2 (recommended) or dropping the optionality from the design; **not
yet resolved** (Annex C).

## 21.5 Unspecified behavior

`behavior.unspecified` — The following are **unspecified**: an implementation may
choose freely, need not document the choice, and the choice is **not** a
target-pinned promise. A program whose result depends on one is conforming but not
portable (§2.1 `conf.program`). Padding contents and a non-capturing function
value's data word can be read only through a reinterpretation of a value's bytes
(`bit_cast`).

| Item | Home |
|------|------|
| The order in which an expression's operands are evaluated where it is not pinned — e.g. the two operands of an arithmetic, bitwise or comparison operator. Pinned: index and sub-slice operands (§13.9 `expr.index.eval-order`), a call's callee and arguments (§10.3 `func.call.eval-order`), the short-circuit operators (§13.7 `expr.logical`), every assignment (§14.4 `stmt.assign.eval-order`) | §13.1 |
| The order in which a scope's managed locals are released at scope exit (not observable — a block's deferred blocks, §14.13, run **before** its releases, so no user code runs between them; the impl uses declaration order within a scope) | §18.4 `mem.scope-exit` |
| Whether a **move** is applied — only **intermediate** refcounts (as read by reflection) may differ; *when* an allocation is freed is identical | §18.6 `mem.move.optimization`; §18.5 `mem.return` |
| The observable **form** of a defined abort whose form is mode/target-dependent — nil-interface dispatch faults silently in compiled native code but diagnoses-and-exits under the VM (the *fact* of the abort is defined) | §19.5 `exec.divergence`; §17.5; §11.11 `iface.dispatch.nil` |
| The **contents** of inter-field **padding** bytes over a value's lifetime (distinct from allocation, where a fresh payload is **zero-initialized** — §18.2, §15.2) | §7.13.3; §18.2 `mem.header` |
| The **data word** of a **non-capturing** function value — a function reference's, a method expression's or a non-capturing literal's (what the vtable's `call` receives; the managed form counts it when it is not null) | §7.13.9 `type.layout.func-value`; §10.8 `func.value.repr`; §10.9 `func.lit.noncapturing` |
| Whether a reference-count adjustment is **inlined** or realized as a runtime **call** (backend-private; the net effect is fixed) | §18.7 `mem.no-leak` |
| Whether identical **read-only static literals** share one storage location (sound because they cannot be mutated) | §13.10 `expr.composite`, `expr.composite.slice` |

## 21.6 Undefined behavior

`behavior.undefined` — The following are **undefined**: **user error**, outside
the language's guarantees, **not** a promised trap. Behavior is unconstrained and
**may differ** across modes and within a mode (§21.3 places undefined operations
outside the cross-mode agreement). An implementation **shall not** suppress a
reference-count release to "rescue" a use-after-free — doing so trades a
detectable fault for a silent leak, which is worse (§18.7).

| Item | Home |
|------|------|
| Using a **raw borrow** (`*T`, `*[]T`, `*func`) after the managed value it borrows from is released — a **use-after-free** (a raw copy of a non-capturing function value excepted, §10.9 `func.lit.noncapturing`) | §18.7 `mem.raw-uaf` |
| Calling a capturing **`*func`** closure (a function literal or a method value) after the frame that holds its closure record has ended — a use-after-free of the record | §10.10 `func.closure.allocation`; §18.7 `mem.raw-uaf` |
| Releasing, while evaluating a later operand, a managed value an earlier operand of the same expression or statement read (or the object a location it designates lies in), before its use completes — e.g. `f(s, g())` where `g` reassigns `s` | §18.7 `mem.operand-release` |
| Dereferencing a **dangling** `*T` (a freed object, or a local whose block has exited), or breaking refcount invariants through **raw aliasing** | §18.4 `mem.scope-exit`; §18.7 `mem.cycles`, `mem.determinism` |
| Accessing an object through managed pointers of **two distinct pointee types** — a `@A` and a `@B` made to designate one object by `bit_cast`, `unsafe_cast`, or raw reconstruction. Distinct managed pointer types otherwise designate **disjoint** objects, which an implementation may rely on when optimizing | §18.7 `mem.managed-provenance` |
| `bit_cast(T, x)` out of contract — a **same-size** reinterpret whose source **alignment** does not meet the target's, or that **violates a type invariant** (e.g. a slice `len` / element-size mismatch). A **different**-proximal-size `bit_cast` is a compile-time **error**, not UB. | §8.6 `conv.bit-cast`; §15.3 `builtin.bit-cast` |
| `unsafe_cast(T, x)` with a **false assertion** — `*T → @T` where the pointee has no management header at `−2W`, or an **unchecked interface narrowing** (`@I → @T` / `*I → *T`, `T` concrete) to the wrong dynamic type | §8.7 `conv.unsafe-cast`; §15.3 `builtin.unsafe-cast` |
| Using a **`bool`** object whose byte is not `0` or `1` — made by `unsafe_cast(bool, i)` of an `i` outside `{0, 1}`, a container retype, `bit_cast`, or raw memory (a **constant** `unsafe_cast` or `bit_cast` operand outside `{0, 1}` is a compile-time error instead) | §8.7 `conv.unsafe-cast` |
| `unsafe_div` / `unsafe_rem` on a **zero** or signed **`MIN / -1`** divisor (the guard-free `/` and `%`) | §13.4 `expr.arith.unsafe`; §15.8 `builtin.internal` |
| `unsafe_index(c, i)` with an **out-of-range** index (the bounds-check-free indexed access) | §15.6 `builtin.unsafe-index`; §13.9 `expr.index.bounds` |
| Behavioral **mode-dependence** of a defined operation **beyond** the one-indirection cost of crossing modes (any such dependence is otherwise a defect, §21.9) | §19.4 `exec.interop.funcval` |
| An **assembly-file definition** of a declared Binate function that violates the declared signature's obligations — its calling convention, its parameter/result representations, or its reference-counting duties | §16.10 `pkg.asmfile.semantics` |

> _Note._ A reference **cycle** of managed values **leaks** — the one "leak" a
> conforming program may exhibit — and is **user error**, not undefined behavior
> (§18.7 `mem.cycles`). Raw pointers are the sanctioned escape hatch for breaking
> a cycle.

## 21.7 Explicitly well-defined carve-outs

`behavior.well-defined` — Two areas where a C-family language would leave behavior
implementation-specific or undefined are, in Binate, **pinned to a single defined
result identical across every backend and the VM** — deliberately closing a
hardware-divergence gap.

- **Out-of-range / `±Inf` / `NaN` float→integer conversion saturates**
  (`conv.cast.float-int-saturation`, §8.5). The ratified contract (2026-06-12):
  a value above the target integer type's range (including `+Inf`) → that type's
  **MAX**; below its range (including `-Inf`) → its **MIN** (`0` for unsigned);
  **`NaN` → 0**; an in-range value truncates toward zero. This is normalized once
  in shared IR-gen so every backend and the VM inherit it, refining Go (which
  leaves the result implementation-specific but panic-free). **Realized and
  conformant** in the current tree.
- **Defined arithmetic** (§13.3–§13.6): integer `+`/`-`/`*` **two's-complement
  wraparound**; integer `/` truncates toward zero and `%` takes the sign of the
  dividend; **defined** over-shift for a non-negative count (`0` for logical,
  sign-fill for arithmetic `>>`; not hardware-masked — a negative count instead
  panics, §13.5); IEEE-754 float arithmetic (division by zero →
  `±Inf`/`NaN`, no panic) and **defined** `NaN` comparison (`<`/`==` false, `!=`
  true).

## 21.8 The closed set of defined panics

`behavior.panics` — A **small, closed set** of conditions are **defined,
non-recoverable runtime panics** — they are **not** undefined behavior, cannot be
caught, and abort the program with an implementation-defined diagnostic and exit
code (§17.4, §21.4). The set (normative home §17.5 `prog.panic`):

| Defined panic | Home |
|---------------|------|
| Index / slice out of bounds (on a length-carrying value) | §13.9 `expr.index.bounds` |
| Integer division / remainder by **zero** | §13.4 `expr.arith.divzero` |
| Signed **`MIN / -1`** overflow | §13.4 `expr.arith.minover` |
| **Negative** shift count (runtime) | §13.5 `expr.shift.negative` |
| `make_slice` with a length **out of range** (negative, past the target's `int`, or a byte size past it) | §15.2 `builtin.make-slice` |
| Dispatch through a **nil interface value** — defined abort; observable *form* is mode/target-dependent (§21.5) | §11.11 `iface.dispatch.nil` |
| `panic(msg)` — defined abort | §15.7 `builtin.panic` |

A panic-triggering operand that is a **compile-time constant** is rejected at
compile time instead of producing a runtime panic (§17.5, §13.4).

## 21.9 Tracked non-conformances (defects ≠ unstable rules)

`behavior.defects` — A known **miscompile** makes the **implementation**
non-conformant; it does **not** make the **language rule** unstable. The spec
states each rule normatively in its home chapter; the catalogue of current
non-conformances — with per-mode xfail status — lives in **Annex C**. These **shall not** be read as sanctioned
unspecified/undefined latitude. The principal current items (each
defined-in-intent, defective-in-realization) include:

- **Taking the address of a literal** (`&5`) is **not diagnosed** — a
  *missing-diagnostic* defect, since a literal has no storage and the construct is
  **intended to be rejected** (§13.8 `expr.unary.addr-literal`). It is a
  constraint-not-enforced defect, **not** sanctioned undefined behavior.
- **Tagless-`switch` case expressions are not type-checked** to be boolean (a
  non-boolean `case` is wrongly accepted); the intended rule is boolean cases
  (§14.10 `stmt.switch.tagless-bool`).
- `==`/`!=` on **struct/array** values rejected ("not yet implemented") though the
  intended rule is element-wise comparison (§13.6 `expr.compare.aggregate`). (Slices,
  interface values, and function values are **by design** never comparable — a
  Constraint, not a defect.)
- A **cap** on the argument count of a cross-mode function-value call (the general
  cross-mode dispatch mechanism is in place, §19.5).

> _Note (permanent carve-out, not a defect)._ The bytecode VM performs **no**
> foreign-function calls: `__c_call` is a **compiled-mode-only** facility and will
> not be interpreted (§16.9, §19.5). This is a deliberate, permanent boundary, not
> a pending fix.
