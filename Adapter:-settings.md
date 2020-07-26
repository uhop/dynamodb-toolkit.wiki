This document describes what user settings can be supplied to customize an adapter instance.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* You have to define these:
  * [`keyFields`](#)
  * [`prepare(item [, isPatch])`](#)
  * [`revive(rawItem [, fields])`](#)
* Important properties you are likely to define:
  * [`specialTypes`](#)
  * [`projectionFieldMap`](#)
  * [`searchable`](#)
* Important methods you are likely to define:
  * [`prepareKey(key [, index])`](#)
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

By default, `Adapter` uses a case-insensitive substring search forming `FilterExpression` with `contains()`. For that, it expects to have a field duplicated with a prefix specified by `searchablePrefix` (described below, the default is `'-search-'`). The value of a search field should be a lower-cased value of the original field. A filter (or search) value will be lower-cased as well.

A substring search is performed on all searchable fields of an item. If any of them contains a substring, it will be selected.

Aa an example let's update `prepare()` from our previous example:

```js
const adapter = Adapter({
  client,
  table: 'planets',
  keyFields: ['planet', 'key'],
  projectionFieldMap: {county: 'key', city: 'key'},
  searchable: {planet: 1, country: 1, city: 1},

  prepare(item, isPath) {
    // let's skip all the previous code for brevity
    // it can be copied from the previous example

    // now let's set up technical fields for search/filtering
    Object.keys(this.searchable).forEach(key => {
      if (!rawItem.hasOwnProperty(key)) return; // the field is missing
      rawItem[this.searchablePrefix + key] = ('' + rawItem[key).toLowerCase();
    });

    return rawItem;
  }
});

// ...

const item = await adapter.getAll({filter: 'italy', fields: 'planet, country, city'});
console.log(item.data); // [{planet: 'Earth', county: 'Italy', city: 'Rome'}]
```

### `prepare(item [, isPatch])`

This method takes a user-land object and converts it to `raw` preparing to be stored in a database. While doing so, it can rearrange it, aggregate fields, add or remove fields. It works together with `revive()` (see below) to round-trip objects to and from a database.

The following parameters are supported:

* `item` &mdash; a **required** user-land object.
* `isPatch` &mdash; an optional boolean. When truthy, `item` is in the [patch format](./Patching#patch-format).

It returns a prepared object in the `raw` format.

The default implementation does nothing returning `item` as is, which is handy if you don't need to transform objects before storing them to a database.

As an example let's write the proper `prepare()` for the [Fictional planets](./Adapter:-general-ideas#example-fictional-planets):

```js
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
      rawItem['-t'] = 1; // we will use it to index planets
    } else if (!item.city) {
      // no city => a country item
      rawItem.key = 'C ' + item.country;
    } else {
      // a city item
      rawItem.key = 'S ' + item.country + '#' + item.city;
    }
  }
  // now let's set up technical fields for search/filtering
  Object.keys(this.searchable).forEach(key => {
    if (!rawItem.hasOwnProperty(key)) return; // the field is missing
    rawItem[this.searchablePrefix + key] = ('' + rawItem[key).toLowerCase();
  });
  return rawItem;
}
```

### `prepareKey(key [, index])`

This method is similar to `prepare()` above but works with key objects. The following parameters are supported:

* `key` &mdash; a **required** user-land object.
* `index` &mdash; an optional string. When specified, it should be the name of an index for the key.

It returns a prepared key object in the `raw` format.

The default implementation runs `prepare()` on `key` then restricts its properties to `keyFields`:

```js
prepareKey(key, index) {
  const rawKey = this.prepare(key);
  return this.restrictKey(rawKey, index);
}
```

The default implementation ignores `index`, so it will be handy only for simple tables.

As an example let's write a companion for our `prepare()` above:

```js
prepareKey(key, index) {
  if (index === '-t-planet-index') {
    // the planet index
    return {'-t': 1, planet: key.planet};
  }
  // the main index
  if (!item.country) {
    // no country => a planet item
    return {planet: item.planet, key: 'P'};
  }
  if (!item.city) {
    // no city => a country item
    return {planet: item.planet, key: 'C ' + item.country};
  }
  // a city item
  rawItem.key = 'S ' + item.country + '#' + item.city;
  return {planet: item.planet, key: 'S ' + item.country + '#' + item.city};
}
```

### `revive(rawItem [, fields])`

This method takes a `raw` object and converts it to the user-land reviving it after being stored in a database. While doing so, it can rearrange it, aggregate fields, add or remove fields. It works together with `prepare()` (see above) to round-trip objects to and from a database.

The following parameters are supported:

* `rawItem` &mdash; a **required** `raw` object.
* `fields` &mdash; an optional comma-separated string of field names or an array of such names. If specified, it could restrict the resulting object to such fields. Otherwise, it is up to `revive()` to decide how to present data.

It returns a prepared object in the user-land format.

The default implementation just restricts `rawItem` to `fields` if it is specified, or returns `rawItem` unchanged, which is handy if you don't need to transform objects after retrieving them from a database.

As an example let's write the counterpart for `prepare()` above:

```js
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
  if (fields) return subsetObject(item, fields);
  // let's remove all technical fields that start with a dash
  // that will include '-t' and all '-search-*' fields
  Object.keys(item).forEach(key => {
    if (key[0] === '/') {
      delete item[key];
    }
  });
  return item;
}
```

### `prepareListParams(item [, index])`

This method prepares a `params` object suitable to list multiple items according to some criteria defined by `item` and `index`.

The following parameters are supported:

* `item` &mdash; a **required** object. Generally, its format is not defined, and it is up to `prepareListParams()` to interpret it.
* `index` &mdash; an optional string. When specified, it should be the name of an index.

It returns a prepared `params` object.

The default implementation returns an empty `params`: `{}`.

As an example let's write a code to list our planetary data:

```js
prepareListParams(item, index) {
  if (index === '-t-planet-index') {
    // list planets
    return {
      IndexName: index,
      KeyConditionExpression: '#t = :t',
      ExpressionAttributeNames: {'#t': '-t'},
      ExpressionAttributeValues: this.toDynamoRaw({':t': 1})
    };
  }
  let keyPrefix;
  if (item.country) {
    // list cities
    keyPrefix = 'S ' + item.country + '#';
  } else {
    // list countries
    keyPrefix = 'C ';
  }
  return {
    KeyConditionExpression: '#p = :p AND begins_with(#k, :k)',
    ExpressionAttributeNames: {'#p': 'planet', '#k': 'key'},
    ExpressionAttributeValues: this.toDynamoRaw({':p': item.planet, ':k': keyPrefix})
  };
}
```

### `converter`
### `converterOptions`
### `searchablePrefix`
### `restrictKey(rawKey [, index])`
### `updateParams(params [, options])`
### `async validateItem(item [, isPatch])`
### `async checkConsistency(batch)`
