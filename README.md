# Hash Map

My attempt at making a hash map in JavaScript, from [The Odin Project](https://www.theodinproject.com/). Collisions are handled with chaining.

Run it with `node main.js`. `set`, `get` and `remove` work, but there are still some mistakes in it:

- I wrote `% buckets.key` instead of `% buckets.length`, so everything ends up in the same bucket
- `has()` always returns false
- `length`, `keys`, `values` and `entries` only look at one bucket
- It doesn't grow when it gets full
