## How do I find out what `simp`, `dsimp` and `tidy` did?

Write `sqeeze_simp` instead of `simp`. Lean will give you all the lemmas it used. 
For `dsimp` you want `sqeeze_dsimp`, and for `tidy` you want `tidy?`.

```lean
example {P Q R : Prop} : (P → Q → R) ↔ (P ∧ Q → R) :=
begin
  squeeze_simp, --Try this: simp only [and_imp]
end
```