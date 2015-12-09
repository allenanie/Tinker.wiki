For an experimental Tinker package: Tinker-SX.

The Tinker core remains the same.

However, the style of processing is different.
Instead of adding classes to inheritance (thus leading to great confusion, and no method chaining)
we use a pipe notation:

```scala
Doc("../../.csv") ~> CSV ~> Tokenize("mTurkExpression" -> "tokenized_expression") ~> Sentiment("tokenized_expression")
```

However, in real-life, things are murkier than the above.
So this type of expressions are more common:

```scala
val doc = Doc("../../.csv") ~> CSV ~> Tokenize("mTurkExpression" -> "tokenized_expression") ~> Sentiment("tokenized_expression")
val doc2 = Doc("../../.tab") ~> Tab ~> Drop("gender") ~> Math("age") / 5 + 3 ~> Math("clock_in") + Math("clock_out")
doc ~> Merge(doc2)("name") ~> Save("../../.tab")
```

The "Math" part needs some rethinking, mostly because it's hard to implement, also because it's not intuitive.

Would method chaining create a crazy OOP-oriented hierarchical mess? Would it be hard to write 3rd-party extension?

Would it be hard to run in parallel? We shall see. This proposal remains pondering...