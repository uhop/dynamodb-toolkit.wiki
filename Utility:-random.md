Helper utilities to produce random integer values within a range.

# How to use

```js
// signatures
const random = (n, offset = 0) => { /*...*/ };
const randomRange = (from, to) => { /*...*/ };
```

It can be included like that:

```js
const {random, randomRange} = require('dynamodb-toolkit/utils/random');
```

Examples:

```js
// get a number from 0 to 5 (not inclusive):
const n1 = random(5);

// get a number from 100 to 105 (not inclusive)
const n2 = random(5, 100);

// get a number from 10 to 20 (not inclusive)
const n3 = randomRange(10, 20);
```

# `random(n, offset = 0)`

The function returns a random number from `0` to `n-1` with equal probability within this range. Optionally it can be shifted by an offset.

## Arguments

* `n` &mdash; a positive integer number, which defines the upper limit of a range. All generated numbers will be smaller than that.
* `offset` &mdash; an optional number that serves as bias. The result of a random generator will be shifted by that value. The default: 0.

# `randomRange(from, to)`

The function returns a random number from `from` to `to-1` with equal probability within this range.

## Arguments

* `from` &mdash; a non-negative integer number, which defines the lower limit of a range. All generated numbers will be greater or equal to that.
* `to` &mdash; a positive integer number, which defines the upper limit of a range. All generated numbers will be smaller than that.
