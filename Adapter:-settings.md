This document describes what user settings can be supplied to customize an adapter instance.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* Important properties you are likely to define:
  * [`keyFields`](#)
  * [`specialTypes`](#)
  * [`projectionFieldMap`](#)
  * [`searchable`](#)
* Important methods you are likely to define:
  * [`prepare(item [, isPatch])`](#)
  * [`prepareKey(key [, index])`](#)
  * [`revive(rawItem [, fields])`](#)
  * [`prepareListParams(item [, index])`](#)
* Other properties:
  * [`converter`](#)
  * [`converterOptions`](#)
  * [`searchablePrefix`](#)
* Other methods:
  * [`restrictKey(rawKey [, index])`](#)
  * [`updateParams(params [, options])`](#)
  * [`async validateItem(item [, isPatch])`](#)
  * [`async checkConsistency(batch)`](#)

### `keyFields`

This is a **required** array of strings. It should include one or two names. The first one is the name of a partition key. The optional second one is the name of a sort key if it is defined.

### `specialTypes`

This is a dictionary object. Its keys define paths to arrays, which should be converted to/from a set. The corresponding values should be `'SS'` for a string set, `'NS'` for a number set, or `'BS'` for a set of buffers. When this property is set, all registered values are automatically converted when writing to a database and reading from a database.

This transformation is applied when an object in `raw` format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.

Default: `{}` &mdash; no special types.

### `projectionFieldMap`

This is a dictionary object. Its keys define top-level user-land fields, which will be merged into other properties when saved to a database.  The corresponding values are field names in `db-raw` format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.

This property allows to accurately retrieve from a database only required fields.

Default: `{}` &mdash; no special mapping.

Example (based on the [Fictional planets](./Adapter:-general-ideas#example-fictional-planets)):

```js
const adapter = Adapter({
  client,
  table: 'planets',
  keyFields: ['planet', 'key'],
  projectionFieldMap: {county: 'key', city: 'key'},

  prepare(item, isPath) {
    const rawItem = {...item};
    // drop fields that will be folded in the compound key
    delete rawItem.country;
    delete rawItem.city;
    if (isPatch) {
      // drop all keys from a patch
      delete rawItem.planet;
    } else {
      // add missing compound key
      if (!item.country) {
        // no country => a planet item
        rawItem.key = 'P';
      } else if (!item.city) {
        // no city => a country item
        rawItem.key = 'C ' + item.country;
      } else {
        // a city item
        rawItem.key = 'S ' + item.country + '#' + item.city;
      }
    }
    return rawItem;
  },

  revive(rawItem, fields) {
    const item = {...rawItem};
    delete item.key; // this is our compound key
    if (rawItem.key[0] === 'C') {
      // a country item
      item.country = rawItem.key.substr(2);
    } else if (rawItem.key[0] === 'S') {
      // a city item
      const parts = rawItem.key.split('#');
      item.country = parts[0].substr(2);
      item.city = parts[1];
    }
    return fields ? subsetObject(item, fields) : item;
  }
});

// ...

const item = await adapter.get({planet: 'Earth', country: 'Italy', city: 'Rome'}, 'city, population');
console.log(item); // {city: 'Rome', population: 2860009}
```

In the example above the adapter retrieves only `key` and `population` fields and returns the requested `city` and `population`.

### `searchable`

This is a dictionary object. Its keys define top-level user-land fields, which will be used for filtering. The corresponding values should be set to 1.

Default: `{}` &mdash; no searchable fields.

### `prepare(item [, isPatch])`
### `prepareKey(key [, index])`
### `revive(rawItem [, fields])`
### `prepareListParams(item [, index])`
### `converter`
### `converterOptions`
### `searchablePrefix`
### `restrictKey(rawKey [, index])`
### `updateParams(params [, options])`
### `async validateItem(item [, isPatch])`
### `async checkConsistency(batch)`
