This utility is used to update a `params` object with `ProjectionExpression` built from parameters.

# How to use

The utility takes the following properties:

```js
// signature
const addProjection = (params, fields, projectionFieldMap, skipSelect, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const addProjection = require('dynamodb-toolkit/utils/addProjection');
```

Example:

```js
const addProjection = require('dynamodb-toolkit/utils/addProjection');

// ...

params = addProjection(params, '');

```

# Arguments

The only argument is a non-negative integer number of milliseconds to sleep.

# Behavior and the returned value

The asynchronous function returns a promise, which will be resolved in a given number of milliseconds. It is useful to introduce delays between requests or to organize a server throttling.