## How do I find out what `simp`, `dsimp` and `tidy` did?

Write `squeeze_simp` instead of `simp`. Lean will give you all the lemmas it used. 
For `dsimp` you want `squeeze_dsimp`, similarly for `simpa`, and for `tidy` you want `tidy?`.
There is also `simp?`, but it can often be a bit more unreliable.

```lean
example {P Q R : Prop} : (P → Q → R) ↔ (P ∧ Q → R) :=
begin
  squeeze_simp, --Try this: simp only [and_imp]
end
```

You can also use `show_term { ... }` for any tactic(s), but this will produce term-mode output and be very verbose.

### Why does `squeeze_simp` output "Match failed"?

See `mathlib` [issue #11196](https://github.com/leanprover-community/mathlib/issues/11196).

# `rw`

## Why does `rw` rewrite many occurrences of the same term, but not of other terms?

## Why do I get "motive not type-correct"?

For this, it is important to understand how `rw` works. If you have some expression of type `p x`, then `eq.subst ‹x = y› p x` is a term of type `p y`. So what `rw` does under the covers is to turn your current goal into such a term, and then apply the correct `eq.subst`. It would be nice if it did this only once, but this cause issues with implicit arguments containing `x` and such like, so this cannot be done automatically - try the tactic `nth_rewrite`. Indeed, "motive not type correct" is essentially a symptom of missing some appearances (in this case, I'd recommend either trying `simp_rw` or asking Zulip). 