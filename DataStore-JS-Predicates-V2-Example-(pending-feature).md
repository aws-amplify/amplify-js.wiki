# DataStore JS Predicates V2 Example (pending feature)

## Example

Suppose we’re running a DataStore query to fetch a list of `Post` where the `blog.name` of the comment contains “Bob” and `post.title` is either `contains` “post 2” or `contains` “post 3”.

```js
DataStore.query(Post,
    p => p.and(post => [
        post.blog.name.contains('Bob'),
        post.or(post => [
            post.title.contains('post 2'),
            post.title.contains('post 3'),
        ])
    ])
);
```

### The Predicate Tree

Conceptually, the model model looks like this:

![Predicate Tree](https://planttext.com/api/plantuml/img/bLFB3i8W4BptApOzwQ6DgtSFVe5_qD27fWcoJSl_HsijPUag5IuiCyCoGm2OHgNw6guqM50354LFP9CF16xn9kNAr2D9fdmJbPhkiweuE70i8SlEuNwWDkhHBEhNlBMDhZafpIioLhLcs5setAUCJnrhkPpXDPTe7FQx9i55vpgQ1FNkPhWzFzjQlKI0qGYwyIcFNWeesCDr2YADmq8AVzWFZU0M8oTc10KZk3OYq3ZyquWlz6GnUbXFNyaTy0G0)

([Edit](https://planttext.com/?text=bLFB3i8W4BptApOzwQ6DgtSFVe5_qD27fWcoJSl_HsijPUag5IuiCyCoGm2OHgNw6guqM50354LFP9CF16xn9kNAr2D9fdmJbPhkiweuE70i8SlEuNwWDkhHBEhNlBMDhZafpIioLhLcs5setAUCJnrhkPpXDPTe7FQx9i55vpgQ1FNkPhWzFzjQlKI0qGYwyIcFNWeesCDr2YADmq8AVzWFZU0M8oTc10KZk3OYq3ZyquWlz6GnUbXFNyaTy0G0))

### The Condition Tree  or “*Executive* Predicate”

This `ModelPredicate` returned by this call tree produces the a `GroupCondition` (in the `__query` property). Each new subtree creates a new containing `and` condition.

![Conditions tree](https://planttext.com/api/plantuml/img/pPGnRy8m48LtViM9dGZJkGnKQjVk5KB6Dc39kOjiCo7-Umroqf04YU0YEOCjlVFmlhjx0RXy1oqL26s5KHFuKqhb3oHTb8JXpi5U07Sm_R9qh3u8fVQQS0gd-0YW9AaClCCtET-8EwsC3E8HfTffLBAfKAKizsH3aMD7Hkc2_5CKnJeMpl6UDCT8yvjv3lP34sUpvTLE0aakBC57JPF8yp3Hoj2-HxHjYy_3tE0a0qMapul7GQJQFV9I3RaNX9vhT4C8AzeE0dGGQeWdALX-QyPIfi9U61ooerQDjP3ILetbz3-ujhXDzWzi3mV9Qsz69waABO757PGUJ6gWSWfLVrQfuMe2zifPlTsR5Ul0REQ_)
([Edit](https://planttext.com/?text=pPGnRy8m48LtViM9dGZJkGnKQjVk5KB6Dc39kOjiCo7-Umroqf04YU0YEOCjlVFmlhjx0RXy1oqL26s5KHFuKqhb3oHTb8JXpi5U07Sm_R9qh3u8fVQQS0gd-0YW9AaClCCtET-8EwsC3E8HfTffLBAfKAKizsH3aMD7Hkc2_5CKnJeMpl6UDCT8yvjv3lP34sUpvTLE0aakBC57JPF8yp3Hoj2-HxHjYy_3tE0a0qMapul7GQJQFV9I3RaNX9vhT4C8AzeE0dGGQeWdALX-QyPIfi9U61ooerQDjP3ILetbz3-ujhXDzWzi3mV9Qsz69waABO757PGUJ6gWSWfLVrQfuMe2zifPlTsR5Ul0REQ_))

### Executing the Tree

When the root condition is `fetch`’d against a given `storage` adapter, a depth-first traversal is performed to build up candidate results, which are then combined using the appropriate set operation (intersect for `and` or union for `or`). `not` operations behave like `and`, except they can only have a single child/operand, and the negation is pushed down the chain following [De Morgan’s Law](https://en.wikipedia.org/wiki/De_Morgan%27s_laws), to allow precise predication at the `FieldCondition` level. (As opposed to selecting ALL and removing results.)

Each `GroupCondition` (`and`/`or`/`not`) performs the same high level steps.

1. If `operands` is a list of `FieldCondition`
    1. Aggregates the collection `FieldCondition` instances into a single v1 predicate.
    2. Fetches candidate results from `storage.query()` using the v1 predicate.
2. Else
    1. For each child group operand
        1. Calls `fetch()` on the group
        2. If the group’s field is empty
            1. Stores the candidates set in `groupResults` as a distinct set
        3. Else
            1. Maps candidates to a list of `FieldCondition`
            2. Aggregates `FieldCondition` instances into a single v1 predicate.
            3. Fetches candidate results from `storage.query()` using the v1 predicate.
            4. Stores candidates set in the `groupResults` as a distinct set
3. Aggregates `groupResults` sets using the appropriate logical set operation
    1. and → intersect
    2. or → distinct union

## Appendix

Diagrams made with https://planttext.com/ and [nested predicate plantuml generator](https://gist.github.com/svidgen/fe52fb3064f44e98fc4d039a41170310).
