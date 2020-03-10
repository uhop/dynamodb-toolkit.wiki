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

## Arguments

All arguments are optional:

* `from` &mdash; the minimal delay in milliseconds to generate. The default: 50.
* `to` &mdash; the maximum delay in milliseconds to generate. The default: 60000.
* `finite` &mdash; a boolean flag to stop generating values after we reached the largest delay. If it is truthy the generation stops. Otherwise, the generator will produce delay values based on the biggest number indefinitely. The default: `false`.

## Behavior

Using the exponential algorithm the function generates a series of values starting with `from`. Each next value is twice bigger than the previous one until `to` is reached. Every generated value is passed through a jitter function based on [random()](./Utility:-random()) then returned to a caller.

The function can be used to organize possible loops when an underlying AWS DynamoDB operation cannot be performed right away. It is used in [getBatch()](./Utility:-getBatch()) (based on [batchGet()](./Utility:-batchGet())) and [applyBatch()](./Utility:-applyBatch()) (based on [batchWrite()](./Utility:-batchWrite())).

# `randomRange(from, to)`

## Arguments

## Behavior
