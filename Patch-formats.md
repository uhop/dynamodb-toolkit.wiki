A patch is specified as special JSON-like data format.

Each database record property is identified by its path, which is a way to walk to it. For example:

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

# "Flat" patch

It is a simple object, where keys specify required paths and values are used to add/replace a property. Example of a patch object, which can be applied to the previously described database record:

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

There is a special key: `_delete`, which indicates an array of paths to be removed from a database record. If specified, it always should be an array of strings. Example:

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

# "Deep" patch

It is a simplified version, which cannot remove properties and cannot operate on compound values like arrays and objects. It can add/update only primitive values. It looks like an incomplete object. Only existing properties are added/updated. Example, which replicates the first "flat" example above:

```js
{
  a: 'one',
  b: [1, 2],
  c: {d: 'two'}, // 'c.e' is unaffected
  d: 'new value'
}
```