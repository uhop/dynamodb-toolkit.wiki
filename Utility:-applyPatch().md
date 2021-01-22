This utility applies a patch to an in-memory object. See [Patching](./Patching). It is based on [path](./Path) utilities: [setPath()](./Utility:-setPath()) and [deletePath()](./Utility:-deletePath()).

# How to use

The utility takes the following properties:

```js
// signature
const applyPatch = (o, patch, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const applyPatch = require('dynamodb-toolkit/utils/applyPatch');
```

Example:

```js
const applyPatch = require('dynamodb-toolkit/utils/applyPatch');

// ...

const record = {a: 1, b: ['a', 'b'], c: {d: 2, e: 3}};

applyPatch(record, {
  a: 'one',
  'b.0': 1,
  'b.1': 2,
  'c.d': 'two'
  d: 'new value'
});
```

# Arguments

The following parameters are supported:

* `o` &mdash; a **required** object.
* `patch` &mdash; a **required** patch object. See [Patch format](./Patching#patch-format) for more details.
  * Special patch properties are recognized:
    * `__delete` will delete a list of paths.
    * `__separator` will override `separator` parameter.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.
  * Can be overridden by `__separator` property of `patch` parameter (see above).

# Behavior and the returned value

The utility returns `o`.

The main difference between [DynamoDB's updateItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#updateItem-property) and this utility that it is can create intermediate objects and skips deleting properties if their parents are missing. `updateItem()` will throw an error in those cases.

This function is generic meaning that it is formulated in terms of other utilities. The implementation:

```js
const applyPatch = (o, patch, separator = '.') => {
  if (patch.__separator && typeof patch.__separator == 'string') {
    separator = patch.__separator;
  }
  Object.keys(patch).forEach(path => {
    switch (path) {
      case '__separator':
        break;
      case '__delete':
        patch.__delete.forEach(path => deletePath(o, path, separator));
        break;
      default:
        setPath(o, path, patch[path], separator);
        break;
    }
  });
  return o;
};
```