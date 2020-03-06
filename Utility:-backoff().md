This utility is used to generate a sequence of numbers (time in milliseconds) that satisfies an [exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) algorithm.

# How to use

The utility is a generator function, which takes several parameters:

```js
// signature
const backoff = function*(from = 50, to = 60000, finite = false) { /*...*/ };
```

It can be included like that:

```js
const backoff = require('dynamodb-toolkit/utils/backoff');
```

# Arguments

All arguments are optional:

* `from` &mdash; the minimal delay in milliseconds to generate. The default: 50.
* `to` &mdash; the maximum delay in milliseconds to generate. The default: 60000.
* `finite` &mdash; a boolean flag to stop generating values after we reached the largest delay. If it is truthy the generation stops. Otherwise, the generator will produce delay values based on the biggest number indefinitely. The default: `false`.

# Behavior

Using the exponential algorithm the function generates a series of values starting with `from`. Each next value is twice bigger than the previous one until `to` is reached. Every generated value is passed through a jitter function based on [random()](./Utilities:-random()) then returned to a caller.

The function can be used to organize possible loops when an underlying AWS DynamoDB operation cannot be performed right away. It is used in [getBatch()](./Utility:-getBatch()) (based on [batchGet()](./Utility:-batchGet())) and [applyBatch()](./Utility:-applyBatch()) (based on [batchWrite()](./Utility:-batchWrite())).