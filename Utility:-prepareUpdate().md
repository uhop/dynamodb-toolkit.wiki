This utility creates a `params` object set to patch database items. See [patching](./Patching) for more details.

# How to use

The utility takes the following properties:

```js
// signature
const prepareUpdate = (patch, deleteProps, params = {}, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const prepareUpdate = require('dynamodb-toolkit/utils/prepareUpdate');
```

Example:

```js
const prepareUpdate = require('dynamodb-toolkit/utils/prepareUpdate');

// ...

const patch = {
  a: 'uno',
  e: 'another new value',
  f: [1, 2, 3],
  g: {a: 1}
};

const deleteProps = ['b', 'c.d', 'd'];

const params = prepareUpdate(patch, deleteProps);
```

# Arguments

The following parameters are supported:

* `patch` &mdash; a **required** patch object. See [patching](./Patching).
* `deleteProps` &mdash; an optional array of paths (as strings) to be deleted. See [patching](./Patching) &mdash; it is a value of `__delete`. The default: `[]`.
* `params` &mdash; an optional `params` object, which is used as a foundation to create the return value. The default: `{}`.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The utility returns a `params` object with `UpdateExpression` set to update items according to the parameters. It will update `ExpressionAttributeNames` (using `upk` prefix) and `ExpressionAttributeValues` (using `upv` prefix) accordingly.
