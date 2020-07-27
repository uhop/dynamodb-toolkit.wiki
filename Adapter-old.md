This is the main file of the toolkit. It returns a constructor that creates an adapter for a DynamoDB client.

The API cheatsheet:

* [Constructor](#constructor)
* [Methods](#methods):
  * [Item level methods](#item-level-methods):
    * [async get(item, fields, params)](#async-getitem-fields-params)
      * [async getByKey(key, fields, params)](#async-getbykeykey-fields-params)
    * [async post(item)](#async-postitem)
    * [async put(item, force, params)](#async-putitem-force-params)
    * [async patch(item, deep, params)](#async-patchitem-deep-params)
      * [async patchByKey(key, item, deep, params)](#async-patchbykeykey-item-deep-params)
    * [async delete(item, params)](#async-deleteitem-params)
      * [async deleteByKey(key, params)](#async-deletebykeykey-params)
    * [async clone(item, mapFn, force, params)](#async-cloneitem-mapfn-force-params)
      * [async cloneByKey(key, mapFn, force, params)](#async-clonebykeykey-mapfn-force-params)
  * [Mass level methods](#mass-level-methods):
    * [makeParams(options, project, params)](#makeparamsoptions-project-params)
    * [async getAllByParams(params, options, fields)](#async-getallbyparamsparams-options-fields)
    * [async deleteAllByParams(params)](#async-deleteallbyparamsparams)
    * [async cloneAllByParams(params, mapFn)](#async-cloneallbyparamsparams-mapfn)
    * [async getAllByKeys(keys, fields, params)](#async-getallbykeyskeys-fields-params)
    * [async putAll(items)](#async-putallitems)
* [Static methods](#static-methods):
  * [make(options)](#makeoptions)
  * [adapt(options)](#adaptoptions)

How to use (example):

```js
const AWS = require('aws-sdk');
const Adapter = require('dynamodb-toolkit');

AWS.config.update({region: 'us-east-1'});
const client = new AWS.DynamoDB();

const adapter = new Adapter({
  client,
  table: 'test',
  keyFields: ['name']
});

// ...

const planet = await adapter.get({name: 'Alderaan'});
await adapter.patch({name: planet.name, diameter: planet.diameter * 2});
// ...
await adapter.clone({name: planet.name}, planet => {
  const newPlanet = Object.assign({}, planet);
  planet.name = planet.name + ' Two';
  return newPlanet;
});
await adapter.delete({name: planet.name});
```

# Constructor

The constructor takes one mandatory argument: `options`. It is a plain object which can include the following properties:

* Main properties used to define a database:
  * `keyFields` &mdash; a required array of strings that lists [keys of DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html#HowItWorks.CoreComponents.PrimaryKey). Its length can be 1 or 2. The first item corresponds to a mandatory *partition key* and the second one can be an optional *sort key*.
  * `specialTypes` &mdash; an optional simple object (hash). Its keys correspond to top-level property names and values override types used to represent a value. Only two overrides are supported right now. Both are for arrays of unique elements to be represented as sets. See [DynamoDB types](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBMapper.DataTypes.html) for more details. Supported overrides:
    * `SS` &mdash; for an array of unique strings.
    * `NS` &mdash; for an array of unique numbers.

    Both options provide for more efficiency, open a possibility of advanced operations,
    and transparently decoded back to an (unsorted) array of unique values. The default: `{}`.
  * `projectionFieldMap` &mdash; an optional simple object (hash). Its keys correspond to top-level property names in objects we want to store and values represent property names they map to when stored. See the example above. The default: `{}`.
  * `topLevelFieldMap` &mdash; a boolean value. If it is truthy (the default) a field map uses only top-level properties. Otherwise deep properties can be used as names separated by a dot.
* Methods used to prepare objects to be serialized and deserialized:
  * `prepare(item, isPatch, deep)` &mdash; a function called in a context of `Adapter`. It should return an object suitable to be stored to a database. It should have all proper keys are defined, technical fields are created if any, and compound properties are assembled if any. The following arguments are provided:
    * `item` &mdash; an object to store.
    * `isPatch` &mdash; a boolean value. If truthy we want to process an incomplete patch object. See `patch()` below.
    * `deep` &mdash; a boolean value. If truthy we process a deep patch. See `patch()` below for more details. This argument makes sense only when `isPatch` is truthy.

    The default: an identity function which returns `item` back without any transformations.
  * `prepareKey(item, index)` &mdash; a function called in a context of `Adapter`. It should return an object suitable to define a key for a database using an optional index. The following arguments are provided:
    * `item` &mdash; an object to derive keys from.
    * `index` &mdash; a string value, which defines an index we will use this key with, or a falsy value for a database.

    The default: a function that calls `prepare()` on `item` and returns an object with only `keyFields` present in it.
  * `prepareListParams(item, index)` &mdash; a function called in a context of `Adapter` it should return a parameter object used by the DynamoDB API. The following arguments are provided:
    * `item` &mdash; an object to derive list criteria from, e.g., a parent object.
    * `index` &mdash; an optional index for listing.

    The default implementation ignores arguments and always returns an empty object.
  * `revive(item, fieldMap)` &mdash; a function called in a context of `Adapter`. It receives an object from a database and returns a reconstructed object. It is the opposite of `prepare()`. Usually when `item` is sent to `prepare()` which result is sent to `revive()` &mdash; it should return the same object as the original `item`. The following arguments are provided:
    * `item` &mdash; an object retrieved from a database.
    * `fieldMap` &mdash; an object that defines what fields we want to see in the object or a falsy value if we want to see all fields. When specified its keys correspond to properties we want to see and values should be set to `1` (one).

    The default: an identity function which returns `item` back without any transformations.
  * `async validateItem(item, isPatch, deep)` &mdash; an asynchronous function called in a context of `Adapter` to validate an item before writing it to a database. If it throws an exception (returns a failed promise) it means that an object is unsuitable for a database, e.g., has no mandatory fields or malformed. The following arguments are provided:
    * `item` &mdash; an object to store.
    * `isPatch` &mdash; a boolean value. If truthy we want to process an incomplete patch object. See `patch()` below.
    * `deep` &mdash; a boolean value. If truthy we process a deep patch. See `patch()` below for more details. This argument makes sense only when `isPatch` is truthy.

    The default: an empty function that does nothing.
  * `async checkConsistency(batch)` &mdash; an asynchronous function called in a context of `Adapter` to generate possible consistency checks for a batch object, e.g., a parent object is present. The following arguments are provided:
    * `batch` &mdash; a batch object to check.

    The return value can be `null` (no checks), a single batch object, or an array of batch objects. Usually the return value is a "check" action. The default: a function that returns `null` unconditionally.
* Additional properties which are not used by `Adapter` but could be used by other facilities like [KoaAdapter](./KoaAdapter):
  * `searchable` &mdash; an optional simple object (hash) that defines what fields will be searchable by the user. Its keys correspond to top-level searchable properties while its values should be set to `1` (one). The default: none.
  * `searchablePrefix` &mdash; an optional string that defines a prefix for searchable fields. See [filtering](./filtering) for more details. The default: none.

When the constructor creates an object it copies top-level properties of `options` as an overlay. That way a programmer can override existing properties and methods or define new ones.

# Methods

## Item level methods

These methods work with individual items.

### `async getByKey(key, fields, params)`

An asynchronous method that retrieves an object by its key.

The following arguments are expected:

* `key` &mdash; an object that is used to create a key with `prepareKey()`.
* `fields` &mdash; an optional argument that can be one of:
  * a comma-separated string of field names we want to retrieve.
  * a simple object (hash). Its keys correspond to field names we want to retrieve while its values set to `1` (one).
  * a falsy value if we want to retrieve all fields.
* `params` &mdash; an optional parameters for [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property). Usually it is used to specify some specific properties not directly related to the operation, e.g., `ConsistentRead`.

It returns a retrieved object or `undefined`.

### `async get(item, fields, params)`

An alias for `getByKey()`:

```js
async get(item, fields, params) {
  return this.getByKey(item, fields, params);
}
```

### `async post(item)`

An asynchronous method that saves a fully defined object. It throws an exception if an object with this key already exists at a database level using an efficient mechanism of conditional writing.

The following arguments are expected:

* `item` &mdash; an object to store.

Nothing is returned.

### `async put(item, force, params)`

An asynchronous method that saves a fully defined object. It can throw an exception if an object with this key does not exist at a database level using an efficient mechanism of conditional writing.

The following arguments are expected:

* `item` &mdash; an object to store.
* `force` &mdash; a boolean value that defines if we need to check the existence of an object before attempting to write it. If we want to write an object unconditionally we set this argument to a truthy value. The default: falsy.
* `params` &mdash; an optional parameter for [putItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#putItem-property). Usually it is used to specify some specific properties not directly related to the operation, e.g., a conditional expression.

Nothing is returned.

### `async patchByKey(key, item, deep, params)`

An asynchronous method that updates an existing object in a database using a partial object. It throws an exception if an object with this key does not exist at a database level using an efficient mechanism of conditional writing. Only supplied fields are transmitted to a database.

The following arguments are expected:

* `key` &mdash; an object that is used to construct a database key. It identifies a database record to be updated.
* `item` &mdash; a partial object. See below for more details.
* `deep` &mdash; a boolean value that defines a format of a patch.
  * If it is truthy, it means that it is a partial object and only present values should be updated.
  * Otherwise, it is a shallow patch, which means that non-key properties are dot-separated field names or numeric index values for arrays to indicate embedded objects.
    * Additionally, a special property `__delete` can define an array of fields using the same dot-separated notation to delete properties.
* `params` &mdash; an optional parameter for [updateItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#updateItem-property). Usually it is used to specify some specific properties not directly related to the operation, e.g., a conditional expression.

Nothing is returned.

### `async patch(item, deep, params)`

An alias for `patchByKey()`:

```js
async patch(item, deep, params) {
  return this.patchByKey(item, item, deep, params);
}
```

### `async deleteByKey(key, params)`

An asynchronous method that deletes an object from a database.

The following arguments are expected:

* `key` &mdash; an object that is used to construct a database key. It identifies a database record to be deleted.
* `params` &mdash; an optional parameter for [updateItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#updateItem-property). Usually it is used to specify some specific properties not directly related to the operation, e.g., a conditional expression.

Nothing is returned.

### `async delete(item, params)`

An alias for `deleteByKey()`:

```js
async delete(item, params) {
  return this.deleteByKey(item, params);
}
```

### `async cloneByKey(key, mapFn, force, params)`

An asynchronous method that clones (copies) an object from a database applying a custom transformation to it. It can throw an exception if an object with such key exists in a database.

The following arguments are expected:

* `key` &mdash; an object that is used to construct a database key. It identifies a database record to be cloned.
* `mapFn` &mdash; a function that takes an object read from a database, transforms it, then saves it back as a new object.
* `force` &mdash; a boolean value that defines if we need to check the existence of an object before attempting to write it. If we want to write an object unconditionally we set this argument to a truthy value. The default: falsy.
* `params` &mdash; an optional parameter for [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property) and [putItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#putItem-property). Usually it is used to specify some specific properties not directly related to the operation, e.g., a conditional expression.

It returns a truthy value when an object was copied and a falsy value if it was not found.

### `async clone(item, mapFn, force, params)`

An alias for `cloneByKey()`:

```js
async clone(item, mapFn, force, params) {
  return this.cloneByKey(item, mapFn, force, params);
}
```

## Mass level methods

These methods work with a group of objects. Usually, they are used as building blocks for high-level functionality.

### `makeParams(options, project, params)`

A helper to simplify creating a parameter object for mass operations. It can be used together with `getAllByParams()`, `deleteAllByParams()`, and `cloneAllByParams()` described below.

The following arguments are expected:

* `options` &mdash; a required simple object (hash) with the following optional properties:
  * `consistent` &mdash; an optional boolean property. When truthy a [consistent read](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) is required. The default: falsy.
  * `filter` &mdash; an optional string property. It will be ignored if `project` is falsy ()see below). When specified it filters database objects using a substring search of `searchable` fields using `searchablePrefix` (see above the constructor options). The default: `''` (the empty string &mdash; no filtering).
  * `fields` &mdash; an optional string property. When specified it is assumed to be a comma-separated list of fields which should be included in a read operation. The default: `''` (the empty string &mdash; all fields are included).
* `project` &mdash; an optional boolean value. If truthy `options.filter` (if present) will be encoded into the returned value. Otherwise it will be ignored.
* `params` &mdash; an optional parameter object suitable for [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property).

It returns a parameter object suitable for [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property) with proper fields specified.

### `async getAllByParams(params, options, fields)`

An asynchronous method that lists objects using a parameter object, which should be constructed either to list all objects in a database or applying some criteria. The result is paged and optionally we can restrict a set of fields we want to retrieve.

The following arguments are expected:

* `params` &mdash; a required parameter for [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). Usually, it is used to select database objects using some criteria.
* `options` &mdash; an optional object which should define the following properties:
  * `offset` &mdash; an optional start of a page as a number. Effectively it tells how many items to skip from the beginning. The default: `0` (zero).
  * `limit` &mdash; an optional page size as a number. The default: `10`.
    * For security reasons, there is an upper limit on a page size, which is `100` right now.
* `fields` &mdash; an optional argument that can be one of:
  * a comma-separated string of field names we want to retrieve.
  * a simple object (hash). Its keys correspond to field names we want to retrieve while its values set to `1` (one).
  * a falsy value if we want to retrieve all fields.

The returned value is an object with the following properties:

* `offset` &mdash; the same as `offset` argument.
* `limit` &mdash; the same as `limit` argument.
* `total` &mdash; the total number of selected elements.
* `data` &mdash; an array of items on the page.

If no items were found or an offset exceeds a total, the method does not throw an exception but returns a result with an empty array.

### `async getAllByKeys(keys, fields, params)`

An asynchronous method that lists objects by explicit keys. We can restrict a set of fields we want to retrieve.

The following arguments are expected:

* `keys` &mdash; a required array of key objects to be retrieved.
* `fields` &mdash; an optional argument that can be one of:
  * a comma-separated string of field names we want to retrieve.
  * a simple object (hash). Its keys correspond to field names we want to retrieve while its values set to `1` (one).
  * a falsy value if we want to retrieve all fields.
* `params` &mdash; an optional parameters for [batchGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchGetItem-property). Usually it is used to specify some specific properties not directly related to the operation, e.g., `ConsistentRead`.

The returned value is an array of retrieved objects. **Warning:** objects can be returned in a different order and generally they do not correspond the `keys` order.

### `async putAll(items)`

An asynchronous method that saves an array of fully defined objects. This operation can create new objects and overwrite silently existing ones.

The following arguments are expected:

* `items` &mdash; an array of objects to store.

Nothing is returned.

### `async deleteAllByParams(params)`

An asynchronous method that deletes database objects using some criteria.

The following arguments are expected:

* `params` &mdash; a required parameter for [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). Usually, it is used to select database objects using some criteria.

It returns a number of processed items.

### `async cloneAllByParams(params, mapFn)`

An asynchronous method that clones/copies existing database objects using some criteria by applying a transformation function.

The following arguments are expected:

* `params` &mdash; a required parameter for [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). Usually, it is used to select database objects using some criteria.
* `mapFn` &mdash; a function that takes an object read from a database, transforms it, then saves it back as a new object.

It returns a number of processed items.

# Static methods

## `make(options)`

A factory function which creates an `Adapter` instance:

```js
static make(options) {
  return new Adapter(options);
}
```

## `adapt(options)`

An alias to `make(options)`.
