This utility is used to create a writable copy of `params`.

# How to use

The utility takes the following properties:

```js
// signature
const cloneParams = params => { /*...*/ };
```

It can be included like that:

```js
const cloneParams = require('dynamodb-toolkit/utils/cloneParams');
```

Example:

```js
const cloneParams = require('dynamodb-toolkit/utils/cloneParams');

// ...

const newParams = cloneParams(oldParams);
newParams.ConsistentRead = true;
```

# Arguments

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be copied.

# Behavior and the returned value

The function returns a cloned `params` object. The source will be shallow-copied. Its compound properties `ExpressionAttributeNames` and `ExpressionAttributeValues` will be shallow-copied too. Please note that database values (`Key`, `ExpressionAttributeValues`) are not duplicated while copying.