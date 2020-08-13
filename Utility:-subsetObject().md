This utility picks values from an object using fields preserving its shape.

# How to use

The utility takes the following properties:

```js
// signature
const subsetObject = (o, fields, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const subsetObject = require('dynamodb-toolkit/utils/subsetObject');
```

Example:

```js
const subsetObject = require('dynamodb-toolkit/utils/subsetObject');

// ...

const record = {a: 1, b: {c: 2, d: 3}, e: 4};

subsetObject(record, 'a, b');   // {a: 1, b: {c: 2, d: 3}}
subsetObject(record, 'a, b.d'); // {a: 1, b: {d: 3}}
subsetObject(record, 'e, b.c'); // {e: 4, b: {c: 2}}
```

# Arguments

The following parameters are supported:

* `o` &mdash; a **required** object.
* `fields` &mdash; a **required** string or an array of strings. If it is a string, it will be split by commas. See [fields](./Adapter:-general-ideas#fields) for more details.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The utility returns an object that contains requested fields from `o`.

It's used mostly for subsetting, e.g., to restrict an object to only key properties.