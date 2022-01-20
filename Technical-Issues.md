## Why does my `def`/`example` time out when the proof is just `sorry`?

Until you get a full proof, change it to a `lemma`. This is a side-effect of Lean's elaborator trying too hard; in a `lemma`, the type is static, but `def`/`example` are both allowed to change it depending on the theorem contents; that is, `lemma x : 1 = 1 := @rfl ℚ 1` will not work, but `example : 1 = 1 : @rfl ℚ 1` will.

## I am trying to use `my_lemma`, but there is also `abc.my_lemma` and `abc` is open. How can I access the non-namespaced `my_lemma`?

Use `_root_.mylemma`.

## What is `prelude`? Should I use it?

No. `prelude` is used by Lean internally to setup the framework of the theorem prover itself, you should not be using it in your own code.

## Why does Lean complain about a missing instance when it's in my goal state?

Lean 3 has something called an instance cache, which speeds up instance search. However, this is not updated whenever you add a new instance to the state; you need to manually reset this yourself. There is tactics for this, such as `resetI`, but there's also tactics that allow you to do it whilst introducing the instances yourself, such as `haveI`, `introsI`, `casesI`. Lean 4 is (thankfully) removing the instance cache, so this will not affect us in the future.

### Why should I NEVER use `tactic.unfreeze_local_instances`?

It is really, really bad for performance to not re-freeze local instances, and this can often be forgotten when using this tactic. Just use `resetI` instead.
