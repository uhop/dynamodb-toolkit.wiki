This utility is used to clean a `params` object in place from unused names and values in `ExpressionAttributeNames` and `ExpressionAttributeValues`.

# How to use

The utility takes the following properties:

```js
// signature
const cleanParams = params => { /*...*/ };
```

It can be included like that:

```js
const cleanParams = require('dynamodb-toolkit/utils/cleanParams');
```

Example:

```js
const cleanParams = require('dynamodb-toolkit/utils/cleanParams');

// ...

const newParams = cleanParams(oldParams);
```

# Arguments

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be copied.

# Behavior and the returned value

The function returns its only argument.

This function exists because DynamoDB throws errors, when `params` contains unused names or values. Unfortunately, it is a common occurrence, when generating `params` programmatically, or reusing existing `params` objects.
