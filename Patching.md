A patch is specified as a special JSON-like data format. It uses [paths](./Path) to specify updated fields.

Patching is supported by DynamoDB natively and it is very efficient: only changed fields are transmitted to the database significantly reducing the bandwidth.

# Patch format

It is a simple object, where keys specify required paths and values are used to add/replace a property.

For example, we want to update this database record:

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


Example of a patch object, which can be applied to the previously described database record:

```js
{
  a: 'one',
  'b.0': 1,
  'b.1': 2,
  'c.d': 'two'
  d: 'new value'
}
```

Values can be any valid values including arrays and objects &mdash; they just assigned to a property.

## Special keys

### `__delete`

`__delete` indicates an array of paths to be removed from a database record. If specified, it always should be an array of strings. Example:

```js
{
  a: 'uno',
  e: 'another new value',
  f: [1, 2, 3],
  g: {a: 1},
  __delete: ['b', 'c.d', 'd']
}
```

It is possible to specify `__delete` without adding/replacing any fields.

### `__separator`

*Added in 2.3.0*: `__separator` indicates a string used as a separator of path components. If specified, it should be a non-empty string. Example:

```js
{
  'a/2': 'dos',
  __delete: ['a/1'],
  __separator: '/'
}
```

The default value is `'.'`.

# Utilities

If the user wants to patch objects in memory, [applyPatch()](./Utility:-applyPatch()) implements it.
