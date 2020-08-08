This utility reads from an object using a [path](./Path). If some intermediate object is missing, instead of throwing an exception it returns a predefined default value.

Companion utilities: [setPath()](./Utility:-setPath()) and [deletePath()](./Utility:-deletePath()).

# How to use

The utility takes the following properties:

```js
// signature
const getPath = (o, path, defaultValue, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const getPath = require('dynamodb-toolkit/utils/getPath');
```

Example:

```js
const getPath = require('dynamodb-toolkit/utils/getPath');

// ...

const record = {a: 1, b: [2, 3, {c: 4}]};

getPath(record, 'a');     // 1
getPath(record, 'b');     // [2, 3, {c: 4}]
getPath(record, 'c');     // undefined
getPath(record, 'b.0');   // 2
getPath(record, 'b.2.c'); // 4
```

# Arguments

The following parameters are supported:

* `o` &mdash; a **required** object.
* `path` &mdash; a **required** string or an array of strings. If it is a string, it will be split by `separator`. See [path](./Path) for more details.
* `defaultValue` &mdash; an optional default value. It will be returned if a value is not found, e.g., an intermediate object is missing. The default: `undefined`.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The utility returns a value, which corresponds to `path`, or `defaultValue` if the path could not be completed.

If an intermediary object cannot have settable properties (e.g., `null`, or not an object and not a function) `defaultValue` is returned.
