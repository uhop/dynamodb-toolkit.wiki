This utility runs an asynchronous function for every item in a (possibly asynchronous) sequence with optional delays between runs. It is useful to serialize asynchronous operations and to avoid throttling AWS services (including DynamoDB).

# How to use

The following interface is provided:

```js
// signatures
const seq = async (items, fn, ms, skipFirstDelay) => { /*...*/ };
```

It can be included like that:

```js
const seq = require('dynamodb-toolkit/utils/seq');
```

Example:

```js
const seq = require('dynamodb-toolkit/utils/seq');

// ...

const fn = async item => adapter.put(item, true);

await seq(array, fn, 300);
```

# Arguments

The following parameters are supported:

* `items` &mdash; a **required** object that serves a source of items. It can be any iterable, like an array, or a (possibly asynchronous) generator.
* `fn` &mdash; a **required** function, which takes an item from `items` as an argument. It is called as an asynchronous function. Its return is ignored.
* `ms` &mdash; an optional positive integer, which indicates how many milliseconds to wait between invocations of `fn`. The default: `0`.
* `skipFirstDelay` &mdash; an optional boolean flag. If it is truthy, it will be a delay of `ms` before the first invocation. Otherwise, the first invocation of `fn` will be without a delay. The default: `false`.

# Behavior and the returned value

The function returns no value.