This utility normalizes a list of projected fields. See [addProjection()](./Utility:-addProjection()) and [Adapter's fields](./Adapter:-general-ideas#fields).

# How to use

The following interface is provided:

```js
// signature
const normalizeFields = (fields, projectionFieldMap, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const normalizeFields = require('dynamodb-toolkit/utils/normalizeFields');
```

Example:

```js
const normalizeFields = require('dynamodb-toolkit/utils/normalizeFields');

// ...

const fields = normalizeFields('a, b.c, d.e');
```

# Arguments

The following parameters are supported:

* `fields` &mdash; a **required** parameter, which can be a string of comma-separated [paths](./Path), an array of such paths as strings, or an object, which keys are paths.
* `projectionFieldMap` &mdash; an optional object. See [Adapter's projectionFieldMap](./Adapter:-settings#projectionfieldmap) for more details. The default: `null`.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The function returns an array of paths possibly adjusted with `projectionFieldMap`.

It can be used as an optimization mechanism: the normalized value is the most optimal way to project fields. So if some projection should be reused, it makes sense to normalize it first and pass to subsequent calls.
