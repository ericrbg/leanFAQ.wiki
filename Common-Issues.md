## How can I make sets in Lean?

You should use a type. In Lean, we work under a type theory, as opposed to the common set theory used all over mathematics. In a type theory, instead of sets and membership being the primitive objects, we instead have types and typing judgements. For example, `x ∈ ℕ` would be written in Lean as `x : ℕ` (with ℕ not being the _set_ of natural numbers, but the _type_ of natural numbers). In general, if you would write down in informal mathematics "let S be an arbitrary set", in Lean you would write `S : Type*`†. There is also the notion of a subtype like a sub-set, but in Lean it is usually much more convenient to work with `set S`, which is the _type_ of all subsets of `S` (that is, `P(S)`).

tl;dr "let X be a set" ↔ `X : Type*`, "let S ⊆ X" ↔ `S : set X`.

### Why shouldn't I be using `set_theory.zfc` for sets?

This is a formalization of ZFC set theory within Lean, which is used only to prove technical set-theoretical statements. In theory, it is possible to work mathematically with this, but you will cause yourself lots of headaches, and we have developed no API in this direction.

### †: Why the `*` in `Type`?
In Lean, we have an endless hierarchy of types, `Prop / Sort 0 : Type / Sort 1 : Type 1 : ...`. Apart from Prop, these all behave identically, but due to Russell-like paradoxes, we cannot have `Type : Type` like in Python. (google Girard's paradox for the exact details, or see [this](https://github.com/leanprover-community/mathlib/blob/master/counterexamples/girard.lean) formalization in `mathlib`). Therefore, we have the syntax `Type*` to mean any of these `Type`s (or similarly `Sort*` for any `Sort`).

## Why do I often need to chain many tactics to prove something "obvious"?

For many reasons, including maintainability, it's much better for Lean to have separate tactics that do specific things as opposed to an `it_is_obvious` tactic.

## How can I make my proofs faster?

There isn't really a simple answer to this, but here is a bag of useful tricks of any level:

* `squeeze_(d)simp(a)`/`simp?` makes your `simp`s faster.
* use the profiler, with `set_option pp.profiler true`. This can give you an idea of what tactics are taking a while.
* if you have some section of a proof in `{}`s, you can prepend it with `sorry ; {...}` so it won't execute. This doesn't speed up the final proof, but allows you to work on it much more efficiently + can help you isolate where the problem is.
* sadly, `ac_refl` is quite slow. If you can, try do the associativity/commutativity yourself :/ (this one is a massive pain)
* (feel free to add any tips you know!)

## How to search for theorems?

Sometimes, the first approach is trying to write what name you'd expect the lemma to have and seeing how it goes. This works a surprising amount of the time, but can sometimes require you to use the VSCode global search in the `mathlib` source, as the Intellisense suggestions can sometimes not be perfect. There's also useful tactics such as `suggest` or `library_search`; `suggest` tends to work inline and can give you partial solutions, but `library_search` requires the exact statement, e.g. if you wanted to know that `a + b = b + a` for `a b : ℕ`, you could try this within your proof:

```lean
begin
    ...
    have : a + b = b + a := by library_search, -- Try this: add_comm
    ...
end
```

## You can divide by zero?! Are you guys nuts?! Inconsistency?

No; we just allow it for convenience. It's really annoying to define a partially defined function, so what we usually do in Lean is instead create a function over the _whole_ type, and return nonsense when it makes no sense. For example, for `a b : ℝ`, `a / b` in Lean equals your normal `a / b` if `b ≠ 0`, and otherwise it equals `0`. We usually defer the obligation of proving that `b ≠ 0` to theorems, instead, which is a lot easier to work with.

Further discussion can be found in [this post](https://xenaproject.wordpress.com/2020/07/05/division-by-zero-in-type-theory-a-faq/).

## What is the interpretation of `p : P` if `P : Prop`? Can I have two different terms of type `P`?

A term of type `P` for `P` a proposition is a proof of said proposition. For example, `rfl : nat.zero = nat.zero`, and note that `nat.zero = nat.zero : Prop`. There can be different proofs for a proposition, as in common mathematics, but one of the rules of Lean is that these are all _definitionally equal_: for a contrived example, `(rfl : nat.zero = nat.zero) = rfl.trans rfl`.