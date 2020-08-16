This utility copies its second argument over its first argument combining `ExpressionAttributeNames` and `ExpressionAttributeValues` without renaming.

# How to use

The utility takes the following properties:

```js
// signature
const combineParams = (a, b) => { /*...*/ };
```

It can be included like that:

```js
const combineParams = require('dynamodb-toolkit/utils/combineParams');
```

Example:

```js
const combineParams = require('dynamodb-toolkit/utils/combineParams');

// ...

const newParams = combineParams(params1, params2);
```

# Arguments

The following parameters are supported:

* `a` &mdash; a **required** `params` object, which will be copied.
* `b` &mdash; a **required** `params` object, which will be copied over `a`.

# Behavior and the returned value

The function returns a `params` object, which is a copy of `a` with `b` copied over it. `ExpressionAttributeNames` and `ExpressionAttributeValues` will be merged in the same fashion: `a` first, then `b` over it. No renaming is done: if there are properties with the same name, `b` will override `a`. Please note that database value properties (`Key`, `ExpressionAttributeValues`) are not duplicated while copying.