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

This style of object path is used everywhere in `dynamodb-toolkit`: in its utilities and [Adapter](./Adapter) to specify a subset of fields and patches, and in some other situations.