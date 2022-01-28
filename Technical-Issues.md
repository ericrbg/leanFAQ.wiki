## Why does my `def`/`example` time out when the proof is just `sorry`?

Until you get a full proof, change it to a `lemma`. This is a side-effect of Lean's elaborator trying too hard; in a `lemma`, the type is static, but `def`/`example` are both allowed to change it depending on the theorem contents; that is, `lemma x : 1 = 1 := @rfl ℚ 1` will not work, but `example : 1 = 1 : @rfl ℚ 1` will.

## I am trying to use `my_lemma`, but there is also `abc.my_lemma` and `abc` is open. How can I access the non-namespaced `my_lemma`?

Use `_root_.mylemma`.

## What is `prelude`? Should I use it?

No. `prelude` is used by Lean internally to setup the framework of the theorem prover itself, you should not be using it in your own code.

## Why does Lean complain about a missing instance when it's right there?

Lean 3 has something called an instance cache, which speeds up instance search. However, this is not updated whenever you add a new instance to the state; you need to manually reset this yourself. There is tactics for this, such as `resetI`, but there's also tactics that allow you to do it whilst introducing the instances yourself, such as `haveI`, `introsI`, `casesI`. Lean 4 is (thankfully) removing the instance cache, so this will not affect us in the future.

### Does this also happen in term mode?

Yes; if you have a term of the form `∀ [my_instance K], foo` then you will need to instead write `∀ [my_instance K], by exactI foo`.

### Why should I NEVER use `tactic.unfreeze_local_instances`?

It is really, really bad for performance to not re-freeze local instances, and this can often be forgotten when using this tactic. Just use `resetI` instead.

## Unknown identifier? It should be there!

Make sure that the file the definition lies in is imported; Lean doesn't care if you re-import a file, so if you're trying to debug this just add the exact file name that provides the definition explicitly. Also, make sure to check namespacing; functions that in normal mathematical use don't have namespaces can sometimes have them in Lean (e.g. `real.sqrt`).

## Why can't I take powers of two real numbers?

The instance of `has_pow ℝ ℝ` is in `analysis.special_functions.pow`. Please import this file, and note that theorems specifically about this power usually mention `rpow` as opposed to `pow`.

## What is `bit0`/`bit1`?

`bit0` is the function x ↦ 2x, and `bit1` is the function x ↦ 2x + 1. These are useful to represent numerals as "binary", in some way, as if `x₁x₂...xₙ` is a binary string, then `bit{k} x₁x₂...xₙ` has the binary representation `x₁...xₙk`. Therefore, this is used internally by Lean to represent numerals of any type.

## Why does `ℕ` have two (defeq) `0`s?

Firstly, there's the `nat.zero` which is part of the inductive construction of `ℕ`; however, for `ℕ` to be a semiring, it also gets given a `has_zero` instance. Unfortunately, Lean internally pretty-prints `nat.zero` as 0, so this can lead to confusing error messages (for example, when you `apply nat.rec_on` and try to `rw` in the zero case). A useful lemma for this is `nat.nat_zero_eq_zero`.

## What is "unknown declaration `_private. ...`"?

Short answer: we don't really know, but usually making some sort of change anywhere and them re-sending to CI fixes it. For `mathlib` PRs, the usual recommended fix is to merge master.
