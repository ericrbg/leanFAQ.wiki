## What does `variable`(`s`) do?

This tells Lean that, for the next section, you want to use the variables listed after the command in the next bit of code that you're writing, and to keep them available.

**TODO:** list pitfalls of this (named instance variables, `include`, `omit`)

### What is the difference between `variable` and `parameter`?

`parameter` fixes a specific variable throughout the section, whilst `variable` doesn't. The upshot is this: if you have `my_lemma` with parameter `X` and variable `Y`, then within the section you define it, you can refer to `my_lemma another_Y`, but you _cannot_ change the `X` value. Therefore, for flexibility, it is generally preferred to use `variables`.

## What does `open` do?

`open xyz` renames all declarations `xyz.foo` to `foo` for your local session. For example, if you are working with `polynomial`s, it is often helpful to `open polynomial` so you don't have to keep typing `polynomial.map` but can instead just type `map` [although in this case, we can use [dot notation](https://google.com/?q=dead link for now!)].

## What is the difference between `namespace`, `section`?

They are both ways of separating code; however, they slightly differ in what they do. `section` is just for the programmer's benefit; any `variables`/`parameters` declared in them, and any `open`s ()[TODO: hyperlink this to above], are scoped to that section, but otherwise nothing else changes. `namespace` also prepends the name of said namespace to any declarations made within there, and `open`s the namespace, for example:

```lean
namespace abc

def myfoo := 2 : ℕ

end abc

section xyz

def foo := abc.myfoo

end xyz

namespace abc

example : myfoo = 2 := rfl -- note that I don't need to type `abc.myfoo`!

end abc
```

### Is there any difference between names created by `namespace abc` and just prepending the lemma name with `abc.`?

No.

## What do `noncomputable` and `noncomputable theory` do?

Lean is not only a theorem prover, but also a programming language. Therefore, it allows computing of things (and even using them for proofs! look up `dec_trivial` for further information). However, as mathematicians, we sometimes want to take data out of an existential, which cannot be computable. Therefore, to tell Lean about this, we need to warn it by putting `noncomputable` before the declaration. `noncomputable theory` marks all declarations in the current file `noncomputable`.

# What are the `⦃⦄` binders?

These are called "strict implicit" binders, and essentially are a slight variation on `{}`. The main issue with `{}` binders is that they can be too greedy in grabbing information sometimes, and expand too eagerly; these only grab information when needed. I think the example speaks a thousand words:

```lean
lemma foo (n : ℕ) (hn : 37 ≤ n) : n - 37 + 37 = n := sorry
lemma foo₁ {n : ℕ} (hn : 37 ≤ n) : n - 37 + 37 = n := foo n hn
lemma foo₂ ⦃n : ℕ⦄ (hn : 37 ≤ n) : n - 37 + 37 = n := foo n hn

lemma bar : 37 ≤ 42 := sorry

#check foo₁ bar -- same as `foo _ bar`
#check foo₂ bar -- same as `foo _ bar`
#check foo₁     -- same as `foo _`
#check foo₂     -- same as `foo`
```
