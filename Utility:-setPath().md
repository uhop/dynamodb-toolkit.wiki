This utility writes to an object using a [path](./Path). If some intermediate object is missing, instead of throwing an exception it will create it.

Companion utilities: [getPath()](./Utility:-getPath()) and [deletePath()](./Utility:-deletePath()).

# How to use

The utility takes the following properties:

```js
// signature
const setPath = (o, path, value, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const setPath = require('dynamodb-toolkit/utils/setPath');
```

Example:

```js
const setPath = require('dynamodb-toolkit/utils/setPath');

// ...

const record = {a: 1};

setPath(record, 'a', 2);     // {a: 2}
setPath(record, 'b', []);    // {a: 2, b: []}
setPath(record, 'b.0', 3);   // {a: 2, b: [3]}
setPath(record, 'b.1.c', 4); // {a: 2, b: [3, {c: 4}]}
```

# Arguments

The following parameters are supported:

* `o` &mdash; a **required** object.
* `path` &mdash; a **required** string or an array of strings. If it is a string, it will be split by `separator`. See [path](./Path) for more details.
* `value` &mdash; a **required** value. It will be assigned to the path.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The utility returns the assigned value.

If an intermediary object cannot have settable properties (e.g., `null`, or not an object and not a function) it will be replaced with an empty object.
