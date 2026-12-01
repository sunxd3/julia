# Design note: `Core.GeneratedFunctionTransform` on `xs/gft`

This note records what the branch implements and why, for the people working on it. It
describes `xs/gft` at commit 19 (`aa2cb52ad5`), which removes the `transform` and
`Compiler.transform_ir` that commit 13 added, and was checked against the code and a build of
it on 2026-11-30; [What was checked](#what-was-checked) lists the evidence and what has none.
The proposal for maintainers is a separate, shorter text:
[RFC: Core.GeneratedFunctionTransform](https://ampcode.com/artifacts/rfc-core-generatedfunctiontransform-01befbab-7c0c-402e-9cc2-aca08d49e5ad).
This file is not for upstream.

## Status

| Part | State |
| :--- | :--- |
| Standalone generated-function fixes (PR 1) | Implemented, tested in the suite |
| Foreign `CodeInstance` isolation (PR 2) | Implemented and tested, except the guard in `irinterp`'s `concrete_eval_invoke`, which is not on the branch |
| The default method: `GeneratedFunctionTransform(gen)` compiles the call `f(args...)` (PR 3) | Implemented, tested in the suite |
| A tool's own `generate_transformed_body` method returning `(ir, edges)` or a body (PR 4) | Implemented, tested in the suite, documented in the docstring, `NEWS.md` and the devdocs. `gft-examples/toyad.jl` is written this way (40 checks) |
| `GeneratedFunctionTransform(transform, gen)` + `Compiler.transform_ir` (commit 13) | Removed in commit 19. Left for a later PR |
| Depth bound for nested generation | Not implemented |

Decided on 2026-11-30: one extension point ships, `Compiler.generate_transformed_body`, as
unofficial interface that can change. `transform` with `Compiler.transform_ir`, which made the
lookup and wrote the edges for the tool, adds safety and no capability, and is left for a later
PR. An earlier decision the same day had kept both.

## Architecture

A method opts in by setting its generator to a `Core.GeneratedFunctionTransform`. The generator
obtains a `CodeInstance` `ci` owned by `cache_owner(interp)` and returns a lowered stub whose
body `invoke`s it and whose `edges` hold it. There are two ways to obtain `ci`, and both are
methods of `Compiler.generate_transformed_body`:

| | Who derives the code | Home of `ci` | Stub |
| :--- | :--- | :--- | :--- |
| **Default method** | The compiler: `interp` infers the call `f(args...)` | `f`'s `MethodInstance` | `invoke(f, ci, args...)` |
| **Tool method**, for the interpreter's type | The tool returns `(ir, edges)`, or publishes a `CodeInstance` itself and returns the body | The generated method's own `MethodInstance` | `invoke(self, ci, args...)`, or the tool's body |

```text
Default method: compile a call, overdub(f, args...)

  native caller (owner = nothing)
    └─ :invoke ──▶ foreign_ci  [on f's MethodInstance, owner = MyInterp]
                      ▲
                      │ edge (backedge on f's MethodInstance)
           uninferred_ci  [on overdub's MethodInstance, owner = :uninferred]
             body: invoke(f, foreign_ci, args...)

Tool method: derive a new function, rrule!!(f, args...)

  native caller (owner = nothing)
    └─ :invoke ──▶ foreign_ci  [on rrule!!'s own MethodInstance, owner = ADInterp]
                      ▲            └─ edge ──▶ primal_ci [on f's MethodInstance, owner = ADInterp]
                      │ edge
           uninferred_ci  [on rrule!!'s MethodInstance, owner = :uninferred]
             body: invoke(rrule!!, foreign_ci, f, args...)
```

The generated method's `MethodInstance` also holds the native inference of the stub (owner
`nothing`), which is what gets inlined into native callers. For derived code its cache
therefore has three `CodeInstance`s: the `:uninferred` stub, the tool-owned code, and the
native one. ToyAD shows exactly one tool-owned `CodeInstance` per generated specialization,
for an outer rule and for a rule called from derived code.

Invalidation follows the forward edges upwards: redefining something `f` calls caps
`primal_ci` (derived code), then `foreign_ci`, then the stub, then native callers. The next
call runs the generator again in the new world.

## What the branch adds to the interface

A tool author sees one type and one function. Both are unofficial and can change: neither is
exported or declared `public`, and the type's docstring marks the feature as experimental.

| Name | What a tool does with it | Added in | Documented |
| :--- | :--- | :--- | :--- |
| `Core.GeneratedFunctionTransform(gen)` | Uses it as the generator of an `@generated` method | commit 8 | docstring, devdocs, `NEWS.md` |
| `Compiler.generate_transformed_body(interp, world, method, genargs)` | Optionally adds a method that returns `(ir, edges)` or a body. The default method compiles the call `f(args...)` | commit 8; an extension point since commits 11 and 12 | docstring, devdocs, `NEWS.md` |

A tool method that returns IR also calls compiler functions that are not part of this
interface, as any `AbstractInterpreter` does: in ToyAD `findsup`, `method_table`,
`specialize_method`, `typeinf_ext`, `typeinf_ircode`, `WorldRange` and the `IRCode`
constructors.

No existing `AbstractInterpreter` function gains a method. The generator puts requirements on
four existing ones: `cache_owner` must not be the native compiler's, `codegen_cache` must not
be `nothing`, `get_inference_world` must equal the requested world, and `method_table` is
where the default method makes its lookup.

Internal, though reachable as `Compiler.x`: the owner predicates `is_native_owner` and
`is_foreign_owned`, the engine check `engine_hasreserved`, `publish_codeinst!` and
`fill_codeinst!` (split out of `finish!`), and the helpers in
`Compiler/src/generated_function_transform.jl`. In C, `jl_invoke_codeinst` is new and declared
`JL_DLLEXPORT`, and `jl_engine_hasreserved` gains `JL_DLLEXPORT`.

Two existing internal signatures change without a forwarding method: `refine_effects!` takes
`nargs::Int` where it took the `OptimizationState`, and `call_get_staged` takes a `Bool` where
it took a `RefValue` or `nothing`. `ipo_dataflow_analysis!` keeps its old signature through a
forwarding method.

## The generator

```julia
@eval function overdub(f, args...)
    $(Expr(:meta, :generated_only))
    $(Expr(:meta, :generated, Core.GeneratedFunctionTransform(world -> MyInterp(; world))))
end
```

When a specialization is requested in `world`:

1. `jl_code_for_staged` (`src/method.c`) runs the generator with `ct->world_age = world` and
   `in_pure_callback = 0`. Every other generator runs in `def.primary_world` as a pure
   callback. See [Why the generator is not a pure callback](#why-the-generator-is-not-a-pure-callback).
2. The call method in `base/reflection.jl` builds `interp = gen(world)` and forwards to
   `generated_function_transform_body` of the `Compiler` module `interp` belongs to
   (`invoke_interp_compiler`), so an interpreter written against a separately loaded
   `Compiler` is served by that module.
3. That function checks that `interp` infers in exactly `world`, has a `codegen_cache`, has a
   `cache_owner` that is not the native compiler's (`nothing` or `:trim`), and that the method
   has no keyword arguments. Each failure is an `ArgumentError`.
4. It reserves `(mi, GeneratingBody(owner))` in the inference engine, obtains the body
   (`transformed_body`), and releases the reservation.
5. It checks the body: a `CodeInfo`, valid in `world`, not valid in a world in which one of
   its `CodeInstance` edges is not, and referring to no `CodeInstance` that is not among its
   edges.

`transformed_body` first looks in the cache of `interp` for code of the generated method's
own specialization that is valid in `world`. If it finds some, it invokes that code and
derives nothing. This is how a body is rebuilt after a package image is loaded, and why all
code stored for one `MethodInstance` and owner must be the same function.

### Why the generator is not a pure callback

The inner inference must read the world counter to cap its results and to promote them
under the world lock, as any inference does. Inside a pure callback `jl_get_world_counter`
returns `typemax(UInt)` (`src/gf.c`). Running in the requested world also means `gen`, the
interpreter's methods, the lookup and the inner inference all see one world.

Clearing `in_pure_callback` has a side effect the earlier drafts did not mention: it also
lifts the runtime's guards against `eval`, `include`, method definition and new globals
inside a generator (`src/toplevel.c`, `src/module.c`). Nothing prevents `gen` or an
interpreter method from doing those; they are trusted as compiler code.

## The default method: compile the call with the interpreter

`generate_transformed_body`'s default method takes the first argument as `f`:

1. It looks `f(args...)` up in `method_table(interp)` with `findsup`.
2. It infers, optimizes and compiles the match with
   `typeinf_ext_toplevel(interp, target_mi, SOURCE_MODE_ABI)`, which gives `ci` on `target_mi`.
3. It returns `invoke(f, ci, args...)`, valid in the intersection of `ci`'s world range and
   the lookup's.

Edges of the stub: `svec(ci)`. With an overlay method table
(`isoverlayed(method_table(interp))`) it is `svec(ci, callsig, Core.methodtable)`, because the
lookup may have fallen through to the native table and `ci`'s backedge is only checked
against methods added to the native one (commit 16).

## Tool method: code derived from another function

The default method compiles `f` itself. A tool such as reverse-mode AD needs something else:

- `f(x::Float64)::Float64` and `rrule!!(f, x::Float64)::Tuple{Float64,Pullback}` differ in
  arguments and return type.
- A pullback `(pb::Pullback)(ȳ)` has no source method at all.
- `ADInterp` still infers `f` as `f` to get the primal's IR, so `(mi_f, ADInterp)` cannot also
  hold `rrule!!`'s code.

So derived code is stored on the generated method's own `MethodInstance`, where the stub and
the derived code are the same function.

This is the path the docstring, `NEWS.md` and the devdocs describe. An interpreter adds a
method to `Compiler.generate_transformed_body(interp, world, method, genargs)` that returns
either:

- `(ir::IRCode, edges)`: the typed IR of the specialization, and the edges for what the tool
  read in the current world to derive it. `ir.valid_worlds` is the range in which those
  lookups hold.
- a `CodeInfo` body, after publishing a `CodeInstance` itself. The generator checks only the
  body (step 5 of [The generator](#the-generator)).

ToyAD's method for `rrule!!(f, x::Float64...)`, shortened:

```julia
function Compiler.generate_transformed_body(ad::ADInterp, world::UInt, method::Method, genargs::Tuple)
    self, F, X = genargs                    # the types of (rrule!!, f, x...)
    sig = Tuple{F,X...}                     # rrule!!(f, x...) is derived from f(x...)
    match, valid_worlds = findsup(sig, method_table(ad))
    mi = specialize_method(match)
    dep = typeinf_ext(ad, mi, SOURCE_MODE_NOT_REQUIRED)   # the code of the primal
    primal = typeinf_ircode(ad, mi, nothing)[1]           # and its optimized IR
    ir = forward_pass(primal, sig, world, Any[self, F, Tuple{X...}])
    valid_worlds = intersect(valid_worlds, WorldRange(dep.min_world, dep.max_world))
    return IRCode(ir, valid_worlds), Core.svec(dep)
end
```

For `(ir, edges)`, `publish_transformed_ir!` does the rest:

1. **Checks.** `check_declared_edges` (commit 17) rejects a list that is not in the format of
   `CodeInstance.edges`. The IR must take the method's arguments and be valid in `world`.
2. **Typing and optimization.** `ir_abstract_constant_propagation` types the statements flagged
   `IR_FLAG_REFINED` and records the edges of the calls it resolves, including calls of other
   generated methods of `interp`. Then inlining, SROA, ADCE and `verify_ir` run.
3. **Publication.** The return type comes from the IR, and `ipo_dataflow_analysis!` refines
   `consistent`, `effect_free`, `nothrow`, `noub` and `nortcall` from statement flags. The
   exception type is `Union{}` if the code is `nothrow`, else `Any`. `publish_codeinst!`, the
   tail of `finish!`, publishes the `CodeInstance` on `mi` with the tool's edges and the ones
   recorded in step 2: capped at the world counter read before anything was derived,
   backedges stored, then promoted. It is added to `codegen_cache(interp)` and the JIT.

The tool constructs no `CodeInstance` and computes no return type or effects. It does write
the edges for its own lookups and the world range in which they hold. Nothing checks that the
list is complete, and a missing edge leaves the code valid in every later world: with
`Core.svec()` in place of `Core.svec(dep)` above, ToyAD raises no error and 6 of its 40 checks
return gradients of the old definitions.

The method above gets `dep` (`typeinf_ext`) and its `IRCode` (`typeinf_ircode`) from two
separate inferences, as the removed `derive_transformed_ir` did.

What a tool puts in `edges`, by lookup outcome (Lecture 12, §10):

| Lookup | Edges |
| :--- | :--- |
| One covering match in the native table | `dep`. For an abstract signature `sig, dep` is exact and a bare `dep` only rederives more often |
| No match | `sig, Core.methodtable, 0, sig` |
| Through an overlay table, fell through to a native method | `dep, sig, Core.methodtable` |
| A `const` or import that was resolved | its `Core.Binding` |
| The value of a non-const global | nothing covers it |

### Removed: `transform` and `Compiler.transform_ir`

Commit 13 added a second form of the generator, `GeneratedFunctionTransform(transform, gen)`.
`transform` named the signature the code is derived from. The compiler made the lookup,
inferred it, and wrote the edge and the world range (`derive_transformed_ir`), then passed the
optimized IR to `Compiler.transform_ir(interp, mi, source)`, which returned the IR of `mi`.

It did nothing a tool method cannot do. It took the lookup and the edge list out of the tool's
hands, for code derived from at most one signature in the current world. It was removed on
2026-11-30 (commit 19, `aa2cb52ad5`) so that the first PR adds one function, and is meant to
return in a later PR, for which commit 13 is the starting point. Its text is kept in the
artifact
[RFC draft with transform_ir](https://ampcode.com/artifacts/archive/rfc-draft-with-transform-ir-02483477-077e-4aea-a9f7-39a3a5311dba).
To settle when it returns:

- Where the IR mapping lives: a new `Compiler` function, an existing overload such as
  `Compiler.optimize`, or a callable stored on the generator.
- Whether one looked-up signature is enough.
- The name. In the original proposal `transform` maps the generated method's signature to the
  signature to compile and invoke, which is something else.

## Keeping foreign code apart, and what callers see

Since JuliaLang/julia#64950, `invoke(f, ci, args...)` with a constant `CodeInstance` inlines to
an `:invoke` of exactly that `CodeInstance`. The branch closes the other places where a
`CodeInstance` of a `MethodInstance` was taken to be interchangeable with the native one:

- **Inference.** `abstract_invoke` adds `ErrorException` to the exception type and sets
  `:consistent` to `ALWAYS_FALSE` for a foreign `CodeInstance`: whether it can run depends on
  its owner having given it code, and folding would evaluate the call through native dispatch.
- **JIT, AOT, `--trim`.** `add_codeinsts_to_jit!` and `compile!` emit a foreign `CodeInstance`
  from its own source if it has one, never re-infer its `MethodInstance` natively, and never
  insert it into the native cache. Trim verification does not let a `:trim` instance stand in
  for a foreign edge.
- **Codegen and runtime.** `tojlinvoke` trampolines, the `needsparams` path, `jl_f_invoke` and
  `jl_invoke_target` go through `jl_invoke_codeinst`, which compiles and calls `ci` itself and
  errors for a foreign owner where it used to fall back to `jl_invoke(mi)`. The self-recursion
  shortcut in `emit_invoke` applies to a foreign `CodeInstance` only if it is the one being
  emitted.

**Open hole: semi-concrete evaluation.** `concrete_eval_invoke`
(`Compiler/src/ssair/irinterp.jl`) evaluates an `:invoke` with constant arguments and
foldable effects as `Core._call_in_world_total(world, f, args...)`, a generic call that
ignores which `CodeInstance` the statement names. Clearing `:consistent` keeps ordinary
callers from getting there. A caller that asserts the effect does get there:

```julia
Base.@assume_effects :foldable wrap(x::Int, y::Int) = invoke(target, ci, x) + y
caller(y::Int) = wrap(2, y)
wrap(2, 0)   # 10, the foreign code
caller(0)    # 30, folded through native dispatch to `add_int(30, y)`
```

The same happens with `:consistent` alone, with `:total`, and through a
`GeneratedFunctionTransform` method. If the native method throws, the caller is inferred
`Union{}`. This is the foreign-owner variant of JuliaLang/julia#65302, which shows the bug
with a plain `invoke(f, types, args...)` on every supported release. PR 2 must either add the
guard or stop claiming it.

**What callers see.** `ci.rettype`, `Union{ci.exctype, ErrorException}`, and `ci`'s effects
without `nothrow` and `:consistent`. They do not see `Const` or `PartialStruct`:
`abstract_invoke` ignores `rettype_const`. The foreign body is not inlined into the caller;
the call is a direct `:invoke` of `ci` with its specialized calling convention. For derived
IR, `:terminates`, `:notaskstate` and `:inaccessiblememonly` stay unknown, because inference
accumulates them only while it infers source.

**Package images** carry `ci` when it has code (`inferred !== nothing`) or the constant-return
ABI. A probe shows this for IR returned by a tool method, which the suite does not cover (its
package-image tests use the default method and a tool method that publishes its own
`CodeInstance`): the code is derived once while precompiling, a caller
compiled into the image and a caller defined after load both use it without another
derivation, and redefining a dependency after load derives it again.

## Eager generation, and a lazy path

Generation is eager: when the compiler types a derived body and meets a call of a generated
method, it generates that callee's body before it finishes the caller. Calls between derived
functions are then typed and direct, and one `precompile` of a top-level rule pulls its whole
call graph into a package image.

Costs:

- **Native-stack nesting.** Each callee is generated inside the typing of its caller, through
  `jl_code_for_staged`, outside the stackless design inference has had since
  JuliaLang/julia#55575. On ToyAD with an 8 MB stack, chains of distinct non-inlined functions
  derive correctly up to 450 levels. From 500 levels the stack overflows inside the compiler,
  and the overflow is **not** reliably recovered. Of 7 runs at 500 to 800 levels, 2 returned
  the right gradient after six "detected a stack overflow" warnings and about 25 s, 4
  segfaulted, and 1 hung. The earlier draft said the overflow is caught like any generator
  failure and the result is still correct; that holds only sometimes.
- **Cold paths.** Callees on paths that may never run are derived too. A callee whose
  derivation fails does not fail its caller; the call is left unresolved at compile time.

A lazy path uses the mechanism that breaks cycles: a call whose body is not generated during
inference is still resolved to its `MethodInstance`, with its dispatch edge, and compiled as
an `:invoke` of that specialization; the body is generated on first execution. A tool can opt
in by having its `Compiler.abstract_call_method` return an unknown result for its own
generated method while typing derived IR. The earlier work reports this tested to chains
3000 deep with invalidation intact, and about 7 ns per lazy call for the call through the
specialization and the boxed result. Neither number was rerun for this note.

Trade-offs of laziness: the tool must supply the return type if it can predict it (a
`typeassert`, or a type parameter of a lazy rule object as Mooncake.jl does); the first call
is slower; and a package image holds only the specializations that were run or precompiled.

The intended fix, not on the branch, is a compiler-enforced bound on generation nesting that
falls back to lazy calls, as for cycles, so that no tool can overflow the stack.

## Failure modes and cycles

- **Throwing generator.** During inference `get_staged` treats a throwing generator as having
  no body: the call is inferred `Any` and left as a call of the specialization. The failure is
  not cached, and at run time the call throws the error.
- **Cache reuse.** See [The generator](#the-generator).
- **Cycles.** While a body is generated the thread holds `(mi, GeneratingBody(owner))`, and
  `typeinf_ext` does not recur on a `MethodInstance` the thread has reserved
  (`engine_hasreserved`). A request for the same body on the same thread throws; another
  thread waits for the body, unless the two wait for each other, in which case the engine lets
  one proceed and both may generate it. The call that would close a cycle is compiled as an
  `:invoke` of its specialization with its result inferred as `Any`.
- **Reservations belong to threads, not tasks.** If `gen` or an interpreter method switches
  tasks while the reservation is held, another task on that thread that needs the same body
  gets the cycle error. A tool must not let two of its tasks transform on one thread at once.
  The suite tests a task switch inside `gen`, which runs before the `GeneratingBody`
  reservation is taken and is harmless. The docstring names `gen` among the functions that
  must not switch tasks; a switch inside an interpreter method, which the reservation does
  cover, has not been run.

## What a tool must uphold

Nothing checks these:

1. **The result depends only on `cache_owner(interp)`, the specialization, `world` and what
   its edges cover.** Any lookup, global or table a tool method reads in the current world
   without listing an edge for it is not tracked. A lookup in a fixed past world needs no
   edge, which is what ToyAD's reverse pass relies on.
2. **Compiler code is not tracked.** `gen`, a `generate_transformed_body` method and the
   interpreter's methods are part of the compiler. Redefining them does not invalidate bodies
   generated before; redefining the generated method does.
3. **IR types and flags are trusted.** As for `Core.OpaqueClosure(ir)`, the type and flags of
   a statement that is not flagged `IR_FLAG_REFINED` are taken as given, and a wrong one is
   memory-unsafe. Leave a type as `Any` and set the flag to have it computed.
4. **Specializations that must agree carry it in types.** Each generated specialization is
   regenerated on its own, in the world of its next request. A forward pass and the reverse
   pass that consumes its pullback must encode what they agree on in the types passed between
   them, so that an old value never reaches code derived from a later world.

## Limitations

- Argument types must be concrete, as for every generator. A caller that does not know them
  infers `Any` and dispatches at run time.
- Methods with keyword arguments are refused.
- Callers get the widened return type only, and the call is never `nothrow` or `:consistent`.
- **Overlay tables.** At run time the default method records the lookup (commit 16), so an
  overlay method added later regenerates the body. The suite tests this. A tool method must
  list its own overlay lookups (the table above). Two gaps remain. A body carried by a package
  image is stale if the overlay method is defined before the image loads, because loading does
  not check method-table edges (JuliaLang/julia#63959, draft JuliaLang/julia#64727). And a
  lookup that found an overlay method can keep returning it after a more specific overlay
  method is added, until JuliaLang/julia#64723 lands, so a correct regeneration can derive the
  same old code.
- A call that closes a cycle of generated methods is typed `Any`.
- Eager generation can crash at about 500 nested levels (above).
- A tool method's edge list is checked for format, not for completeness.
- A world number in a type parameter, which `toyad.jl` uses to keep a `Pullback` matched to
  its forward pass, means nothing in another session, so it does not survive a package image.

## Relation to the original proposal

Compared with [Jameson Nash's proposal](https://hackmd.io/@vtjnash/generatedowner):

| | Proposal | Branch |
| :--- | :--- | :--- |
| `transform` | Maps the generated method's signature to the signature to look up. That method's code is invoked with the arguments unchanged | None. The default method takes the callee as the first argument; any other mapping is a `generate_transformed_body` method. The branch had a `transform` with another meaning (what the code is derived *from*), removed on 2026-11-30, which leaves the name free for the proposal's meaning |
| Home of the code | The looked-up method's `MethodInstance` | Default method: the same. Tool method: the generated method's own, since the looked-up method's signature and return type cannot represent an AD rule |
| Owner | `g.gen`, so that `jl_type_infer` can call `owner(world)` to rebuild the interpreter and regenerate an equivalent `CodeInstance` (its §7 and "Future work") | `cache_owner(interp)`, the owner the interpreter's own inference already caches under (`code_cache`). The runtime cannot rebuild the interpreter from it, which is why a foreign `CodeInstance` without code errors and why an image must carry its source |
| Generator world | Open TODO | The requested `world`, not a pure callback |
| Lookup | `get_methods`, exactly one match, else return `nothing` | `findsup` (`invoke` semantics); failure throws |
| Recursion | Bypass `get_staged` inside inference; later let the outer `typeinf_edge` drive the inner interpreter | An engine reservation; the cycle-closing call is inferred `Any` |
| Generator supertype | None | `Core.CachedGenerator` (JuliaLang/julia#54916) |
| `method_for_inference_heuristics` | Excludes this generator kind (its §4) | Not excluded |

Notes on the last two rows:

- `CachedGenerator` is the type JuliaLang/julia#54977 (open) proposes to revert, for a store
  into a GC-managed slot that has no write barrier. Commit 2 removes that store from the only
  caller that passed a heap slot. Whether that answers the objection is for its author to say.
- By reading, `edge_matches_sv` calls `method_for_inference_heuristics` when a frame of the
  same generated method is on the stack, which is the case when the derived code of one
  `rrule!!` specialization calls another. The callee's generator then first runs inside the
  recursion heuristic. As a `CachedGenerator` its body is generated once either way. Not run.

## Designs tried before this one

| Design | Interface | Why it was left |
| :--- | :--- | :--- |
| A | Hooks `transformed_codeinstance(interp, sig)` and `cache_ir!` | The tool's code had to hang on a marker method whose body never ran: 3 `CodeInstance`s on 2 `MethodInstance`s per specialization |
| B | The generator returns typed IR, installed as the method's native code | The IR is lost after an image load, the generator reruns on every call under `--compile=min`, `code_lowered` returns typed IR, and the code becomes `owner = nothing`, the objection raised on JuliaLang/julia#56650 |
| Middle ground | The interpreter API, installed through B's native path | Combines the review surface of A and B |
| C | One hook `transformed_ir(interp, mi)`, published with `cache_ir!` on the method's own `MethodInstance` | Replaced by the tool method ("no new name is added", commit 11) |
| `transform` + `transform_ir` (commit 13) | The generator names the signature the code is derived from; the compiler makes the lookup and writes the edges; the tool maps IR to IR | Removed on 2026-11-30 so that the first PR adds one function. It adds safety and no capability, and is meant for a later PR |

Why `cache_ir!` gave way to the tool method is recorded only in commit messages:
hand-publishing "repeats the tail of inference outside the compiler". Commit 13 then added
`transform` because a tool-written edge list can be silently incomplete.

## PR plan

1. **Standalone generated-function fixes.** Commits 1 (`fd107b5874`, backedge decoder,
   JuliaLang/julia#65305), 2 (`549ce4b464`, GC slot), 9 (`bedf3b8d5a`, provisional staged
   results, JuliaLang/julia#65315) and 10 (`23c17f9bca`, uninferred `finish!`,
   JuliaLang/julia#65316). Commit 9's test in `Compiler/test/AbstractInterpreter.jl` uses
   `GeneratedFunctionTransform` and belongs to PR 3.
2. **Foreign `CodeInstance` isolation.** Commits 3 (`1f96bdf034`), 4 (`6a81ce20e1`), 6
   (`eafe1c553f`, JuliaLang/julia#65313, related JuliaLang/julia#62964) and 7 (`85b9b2b079`).
   The `concrete_eval_invoke` guard is missing (JuliaLang/julia#65302).
3. **The default method.** Commit 8 (`64e79e7f5e`), the default method's half of commit 16
   (`28b3e13f47`), and commit 5 (`fd1d44c12f`, engine guard). Commit 5 fixes
   JuliaLang/julia#65312 and needs no `GeneratedFunctionTransform`, so it could move to PR 1.
4. **Derived IR.** Commits 11 and 12 (`a14de825d5`, `6e289fdc51`), commit 17 (`9dcd5f76f3`),
   and a depth bound for nested generation.

Dropped at the split: commit 13 (`2356f0e97b`, `transform` and `transform_ir`) together with
commit 19 (`aa2cb52ad5`), which removes it, and the half of commit 16 that edits
`derive_transformed_ir`. It is not a clean drop: replaying commits 14 to 17 onto commit 12,
commits 16 and 17 conflict in `Compiler/src/generated_function_transform.jl`. Keep a branch at
the tip from before the split, so that commit 13 stays reachable for the later PR.

Not for upstream: commits 14 (`dc79430b60`) and 18 (`46c692703e`), which add and port
`gft-examples/`, and commit 15 (`fc761f0178`) and the commit after 19, which add and rewrite
this file.

The issue numbers above are a mapping by issue title. Only commits 9 and 10 carry a `Fixes`
line, and those still point at the fork's `sunxd3/julia#12` and `#13`.

## Open questions

Decided on 2026-11-30: which IR extension point ships. It is `generate_transformed_body`
alone; see [Status](#status).

Blocking the docs and the RFC:

1. **Guard `concrete_eval_invoke` in PR 2, or drop the claim?**

For PR 4:

2. **Is the generated method's own `MethodInstance` the right home?** It keeps the invariant
   that all code for `(mi, owner)` is one function. `jl_is_ci_equiv` and
   `jl_get_ci_equiv_range` still treat two foreign `CodeInstance`s with the same
   `(def, owner, rettype)` as substitutable; should that be restricted to native owners, as in
   `emit_invoke`?
3. **How is nested generation bounded, and is laziness opt-in?**

Deferred:

4. A layer in which the compiler makes the lookup and writes the edges for the tool; see
   [Removed: `transform` and `Compiler.transform_ir`](#removed-transform-and-compilertransform_ir).
5. Keeping a `Pullback` matched to its forward pass across package images, without world
   numbers.
6. Resolving a cycle of generated methods together, so that the closing call is typed.
7. Computing `:terminates`, `:notaskstate` and `:inaccessiblememonly` from derived IR.

## What was checked

On a build of the tree of commit 19 (`aa2cb52ad5`), made before it was committed (`make -j16`,
Linux x86-64), 2026-11-30:

| Check | Result |
| :--- | :--- |
| `./julia test/runtests.jl Compiler/AbstractInterpreter Compiler/invalidation staged precompile` | 1458 pass, 6 broken, 0 failed, the same as before the removal |
| `./julia gft-examples/toyad.jl`, ported to a `generate_transformed_body` method | 40 pass |
| ToyAD with the edge for the primal's code left out | No error; 6 of 40 checks fail with gradients of the old definitions |
| `concrete_eval_invoke` with a foreign `CodeInstance` | Wrong result under `@assume_effects`, as above |
| One tool-owned `CodeInstance` per specialization (ToyAD, outer and nested rule) | Holds |
| `(ir, edges)` from a tool method through a package image | 16 pass |
| The RFC's example with a tool method | `(8.0, 8.0)`, then `(8.0, 9.0)`; the method ran once before the redefinition and once after |
| A 450-level chain with eager generation (ToyAD) | Right gradient |
| The docstring's `overdub(sin, 1.0)` example | `42.0` |
| `eval` inside `gen` | Succeeds and defines a global. An ordinary generator gets "eval cannot be used in a generated function" |

Measured on the earlier build of `9dcd5f76f3`, with ToyAD written against `transform_ir`, and
not rerun: the crashes at 500 to 800 levels.

The probe scripts are kept with the thread that made this pass, not in the tree.

Read in the code, not run: the checks of the generator, both flows, the isolation list,
the engine reservation, the guards against `include`, method definition and new globals, and
the heuristics note.

Not rechecked: the lazy path (3000 levels, 7 ns), that a self-recursive closing call becomes
a direct self-call, the per-task error under a task switch inside an interpreter method, and
a tool method with an overlay table.
