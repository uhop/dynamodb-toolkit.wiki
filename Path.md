Each database record property is identified by its path, which is a way to walk to it. Usually, it is a list of all object keys separated by dots. For example:

```js
{
  a: 1,   // path: 'a'
  b: [    // path: 'b'
    'a',  // path: 'b.0'
    'b'   // path: 'b.1'
  ],
  c: {    // path: 'c'
    d: 2, // path: 'c.d'
    e: 3  // path: 'c.e'
  }
}
```

While the dot is the default separator of fields, it can be overridden on a per-utility basis.

This style of object path is used everywhere in `dynamodb-toolkit`: in its utilities and [Adapter](./Adapter) to specify a subset of fields, patches, and in some other situations.

# Utilities

Low-level utilities to manipulate objects using paths:

* [getPath()](./Utility:-getPath()) &mdash; reads from an object using a path. If some intermediate object is missing, instead of throwing an exception it returns a predefined default value.
* [setPath()](./Utility:-setPath()) &mdash; writes a value to an object using a path. If some intermediate object is missing, it will be created.
* [deletePath()](./Utility:-deletePath()) &mdash; deletes a property from an object using a path without throwing an exception.