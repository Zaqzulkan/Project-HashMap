# Hash Map

I wanted to know what happens inside a JavaScript `Map`, so I tried to build one. Now I respect `Map` a lot more.

Keys are hashed, sorted into buckets, and collisions are solved with chaining.

```bash
node main.js
```

`set`, `get` and `remove` work for the example in `main.js`.

## Known issues

- The hash uses `% buckets.key` where it should say `% buckets.length`. That gives `NaN`, so every key lands in the same bucket. It works, but it is a list in a trench coat.
- `has()` compares a bucket with a key and always says no.
- `length`, `keys`, `values` and `entries` look at one bucket, not at the whole map.
- The buckets never grow.

## What I practiced

- Turning a string into a number with a hash function
- Buckets, collisions and chaining

Part of [The Odin Project](https://www.theodinproject.com/).
