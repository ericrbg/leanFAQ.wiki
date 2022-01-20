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