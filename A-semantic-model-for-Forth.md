This article aims to provide a precise semantic model for Forth programs, and demonstrate how this semantic model allows us to infer and check types in a uniform manner.

A stack can be viewed as a heterogeneous tuple with the unit element `()` representing the bottom of the stack. So a stack `1 True 3` has the semantic mapping to `(1, (True, (3, ())))`, with type `(Int, (Bool, (Int, ())))`. We will abbreviate `a:b:c:s` for `(a,(b,(c,s)))`. Lowercase letters will be used for type variables.

A Forth program fragment is a series of words `f g h ...`, with concatenation of fragments corresponding to flipped function composition `;`, which has type `(a -> b) -> (b -> c) -> (a -> c)`. These words `f`, `g`, `h` all a stack and return a stack. Consider the example

```
square = dup *
main = 10 square
```

The body of `square` corresponds to `dup;*`, where `dup` has type `a:s -> a:a:s`, `*` has type `Int:Int:s -> Int:s`. Using the semantic model, we arrive at the overall type of `square` as `Int:s -> Int:s`.

Note that it is Forth convention to remove the implicit rest-of-stack parameter `s`, so `dup` has type `a -> a a`, `square` has type `Int -> Int`, we omit this convention here for uniformity.

Additionally, we can infer the types for functions that take elements off the stack, consider

```
g = drop drop drop
```

Where `drop` has type `a:s -> s`, so composing in this way we have the type of `g` as `a:b:c:s -> s`.

To see two implementations of this in Haskell and Python, see the `forth.hs` and `forth.py` in the `haskell` branch.