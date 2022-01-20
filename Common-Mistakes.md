## How can I make sets in Lean?

You should use a type. In Lean, we work under a type theory, as opposed to the common set theory used all over mathematics. In a type theory, instead of sets and membership being the primitive objects, we instead have types and typing judgements. For example, `x ∈ ℕ` would be written in Lean as `x : ℕ` (with ℕ not being the _set_ of natural numbers, but the _type_ of natural numbers). In general, if you would write down in informal mathematics "let S be an arbitrary set", in Lean you would write `S : Type*`†. There is also the notion of a subtype like a sub-set, but in Lean it is usually much more convenient to work with `set S`, which is the _type_ of all subsets of `S` (that is, `P(S)`).

tl;dr "let X be a set" ↔ `X : Type*`, "let S ⊆ X" ↔ `S : set X`.

### Why shouldn't I be using `set_theory.zfc` for sets?

This is a formalization of ZFC set theory within Lean, which is used only to prove technical set-theoretical statements. In theory, it is possible to work mathematically with this, but you will cause yourself lots of headaches, and we have developed no API in this direction.

### †: Why the `*` in `Type`?
In Lean, we have an endless hierarchy of types, `Prop / Sort 0 : Type / Sort 1 : Type 1 : ...`. Apart from Prop, these all behave identically, but due to Russell-like paradoxes, we cannot have `Type : Type` like in Python. (google Girard's paradox for the exact details, or see [this](https://github.com/leanprover-community/mathlib/blob/master/counterexamples/girard.lean) formalization in `mathlib`). Therefore, we have the syntax `Type*` to mean any of these `Type`s (or similarly `Sort*` for any `Sort`).