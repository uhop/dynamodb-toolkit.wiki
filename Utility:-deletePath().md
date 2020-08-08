This utility deletes properties from an object using a [path](./Path). If some intermediate object is missing, instead of throwing an exception it returns `false`.

Companion utilities: [getPath()](./Utility:-getPath()) and [setPath()](./Utility:-setPath()).

# How to use

The utility takes the following properties:

```js
// signature
const deletePath = (o, path, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const deletePath = require('dynamodb-toolkit/utils/deletePath');
```

Example:

```js
const deletePath = require('dynamodb-toolkit/utils/deletePath');

// ...

const record = {a: 1, b: [2, 3, {c: 4}]};

deletePath(record, 'a');     // {b: [2, 3, {c: 4}]}
deletePath(record, 'b.2.c'); // {b: [2, 3, {}]}
deletePath(record, 'b');     // {}
deletePath(record, 'c');     // {}
```

# Arguments

The following parameters are supported:

* `o` &mdash; a **required** object.
* `path` &mdash; a **required** string or an array of strings. If it is a string, it will be split by `separator`. See [path](./Path) for more details.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The utility returns `true` if a property was successfully deleted or `false` otherwise, which means that it was not found, or not deletable.
