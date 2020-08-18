This is the main file of the toolkit. It returns a constructor that creates an adapter for a DynamoDB client.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

# Constructor

The constructor takes one **required** argument: `options`. It is a plain object which is overlayed on top of a created `Adapter` instance. It can include any properties. Usually, it defines the adapter's settings, override existing methods, and add new custom ones. It has to set the following properties:

* `client` &mdash; a **required** client object. Usually, it is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html).
  * [Utility: makeClient()](./Utility:-makeClient) can help with creating a client.
* `table` &mdash; a **required** table name as a string.
* `keyFields` &mdash; a **required** array of key fields starting with a partition key.

In most cases you want to define the following methods:

* [prepare()](./Adapter:-settings#prepareitem--ispatch) &mdash; prepares an object to be stored in a database.
* [revive()](./Adapter:-settings#reviverawitem--fields) &mdash; revives an object from a database. It is a counterpart for `prepare()`.

You can read more about those properties and many new ones in [Adapter: settings](./Adapter:-settings). All of them allow us to customize and fine-tune every aspect of `Adapter`.

# Methods

All these methods are provided for you. They are described in their respective sections but listed here for convenience:

* [Batch methods](./Adapter:-batch-methods):
  * [`async makeGet(key [, fields [, params]])`](./Adapter:-batch-methods#async-makegetkey--fields--params)
  * [`async makeCheck(key, params)`](./Adapter:-batch-methods#async-makecheckkey-params)
  * [`async makePost(item)`](./Adapter:-batch-methods#async-makepostitem)
  * [`async makePut(item [, force [, params]])`](./Adapter:-batch-methods#async-makeputitem--force--params)
  * [`async makePatch(key, item [, params])`](./Adapter:-batch-methods#async-makepatchkey-item--params)
  * [`async makeDelete(key [, params])`](./Adapter:-batch-methods#async-makedeletekey--params)
* [Individual (CRUD) methods](./Adapter:-CRUD-methods):
  * [`async getByKey(key [, fields [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-getbykeykey--fields--params--returnraw)
  * [`async get(key [, fields [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-getkey--fields--params--returnraw)
  * [`async post(item)`](./Adapter:-CRUD-methods#async-postitem)
  * [`async put(item [, force [, params]])`](./Adapter:-CRUD-methods#async-putitem--force--params)
  * [`async deleteByKey(key [, params])`](./Adapter:-CRUD-methods#async-deletebykeykey--params)
  * [`async delete(key [, params])`](./Adapter:-CRUD-methods#async-deletekey--params)
  * [`async patchByKey(key, item [, params])`](./Adapter:-CRUD-methods#async-patchbykeykey-item--params)
  * [`async patch(item [, params])`](./Adapter:-CRUD-methods#async-patchitem--params)
  * [`async cloneByKey(key, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-clonebykeykey-mapfn--force--params--returnraw)
  * [`async clone(item, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-cloneitem-mapfn--force--params--returnraw)
  * [`async moveByKey(key, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-movebykeykey-mapfn--force--params--returnraw)
  * [`async move(item, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-moveitem-mapfn--force--params--returnraw)
* [Mass methods](./Adapter:-mass-methods):
  * [`async scanAllByParams(params [, fields [, returnRaw]])`](./Adapter:-mass-methods#async-scanallbyparamsparams--fields--returnraw)
  * [`async getAllByParams(params [, options [, returnRaw]])`](./Adapter:-mass-methods#async-getallbyparamsparams--options--returnraw)
  * [`async getByKeys(keys [, fields [, params [, returnRaw]]])`](./Adapter:-mass-methods#async-getbykeyskeys--fields--params--returnraw)
  * [`async getAll(options, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-getalloptions-item--index--returnraw)
  * [`async putAll(items)`](./Adapter:-mass-methods#async-putallitems)
  * [`async deleteAllByParams(params)`](./Adapter:-mass-methods#async-deleteallbyparamsparams)
  * [`async deleteByKeys(keys)`](./Adapter:-mass-methods#async-deletebykeyskeys)
  * [`async deleteAll(options, item [, index])`](./Adapter:-mass-methods#async-deletealloptions-item--index)
  * [`async cloneAllByParams(params, mapFn [, returnRaw])`](./Adapter:-mass-methods#async-cloneallbyparamsparams-mapfn--returnraw)
  * [`async cloneByKeys(keys, mapFn [, returnRaw])`](./Adapter:-mass-methods#async-clonebykeyskeys-mapfn--returnraw)
  * [`async cloneAll(options, mapFn, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-clonealloptions-mapfn-item--index--returnraw)
  * [`async moveAllByParams(params, mapFn [, returnRaw])`](./Adapter:-mass-methods#async-moveallbyparamsparams-mapfn--returnraw)
  * [`async moveByKeys(keys, mapFn [, returnRaw])`](./Adapter:-mass-methods#async-movebykeyskeys-mapfn--returnraw)
  * [`async moveAll(options, mapFn, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-movealloptions-mapfn-item--index--returnraw)
* [Generic methods](./Adapter:-generic-methods):
  * [`async genericGetByKeys(keys [, fields [, params [, returnRaw]]])`](./Adapter:-generic-methods#async-genericgetbykeyskeys--fields--params--returnraw)
  * [`async genericPutAll(items)`](./Adapter:-generic-methods#async-genericputallitems)
  * [`async genericDeleteAllByParams(params)`](./Adapter:-generic-methods#async-genericdeleteallbyparamsparams)
  * [`async genericDeleteByKeys(keys)`](./Adapter:-generic-methods#async-genericdeletebykeyskeys)
  * [`async genericCloneAllByParams(params, mapFn [, returnRaw])`](./Adapter:-generic-methods#async-genericcloneallbyparamsparams-mapfn--returnraw)
  * [`async genericCloneByKeys(keys, mapFn [, returnRaw])`](./Adapter:-generic-methods#async-genericclonebykeyskeys-mapfn--returnraw)
  * [`async genericMoveAllByParams(params, mapFn [, returnRaw])`](./Adapter:-generic-methods#async-genericmoveallbyparamsparams-mapfn--returnraw)
  * [`async genericMoveByKeys(keys, mapFn [, returnRaw])`](./Adapter:-generic-methods#async-genericmovebykeyskeys-mapfn--returnraw)
* [Adapter-specific utilities](./Adapter:-utilities):
  * [`makeParams(options [, project [, params [, skipSelect]]])`](./Adapter:-utilities#makeparamsoptions--project--params--skipselect)
  * [`cloneParams(params)`](./Adapter:-utilities#cloneparamsparams)
  * [`cleanGetParams(params)`](./Adapter:-utilities#cleangetparamsparams)
  * [`checkExistence(params [, invert])`](./Adapter:-utilities#checkexistenceparams--invert)
  * [`makeListParams(options, project, item [, index])`](./Adapter:-utilities#makelistparamsoptions-project-item--index)
  * [`addKeyFields(params [, skipSelect])`](./Adapter:-utilities#addkeyfieldsparams--skipselect)
  * [`convertFrom(item [, ignoreSpecialTypes])`](./Adapter:-utilities#convertfromitem--ignorespecialtypes)
  * [`convertTo(item [, ignoreSpecialTypes])`](./Adapter:-utilities#converttoitem--ignorespecialtypes)
  * [`fromDynamo(item [, fields [, returnRaw]])`](./Adapter:-utilities#fromdynamoitem--fields--returnraw)
  * [`toDynamo(item)`](./Adapter:-utilities#todynamoitem)
  * [`toDynamoKey(key [, index])`](./Adapter:-utilities#todynamokeykey--index)
  * [`fromDynamoRaw(item)`](./Adapter:-utilities#fromdynamorawitem)
  * [`toDynamoRaw(item)`](./Adapter:-utilities#todynamorawitem)
  * [`async validateItems(items [, isPatch])`](./Adapter:-utilities#async-validateitemsitems--ispatch)


# Static methods and properties

## `make(options)`

A factory function which creates an `Adapter` instance:

```js
static make(options) {
  return new Adapter(options);
}
```

## `adapt(options)`

An alias to `make(options)`.

## `Raw`

The class used to mark an item as `raw` (see [data representations](./Adapter:-general-ideas#three-data-representations)).

It is a trivial class with no own methods and properties. The full definition:

```js
class Raw {
  constructor(source) {
    Object.assign(this, source);
  }
  static make(source) {
    return new Raw(source);
  }
}
```

Example:

```js
const dbItem = await adapter.getByKey(
  {planet: 'Pluto'},
  'planet, mass, diameter, distance',
  null,
  'raw'
);
// now dbItem is in the raw format as requested
dbItem instanceof Adapter.Raw; // true
// let's modify it and write back
dbItem.planet = 'Pluto-9';
await adapter.post(dbItem);

// Let's create a raw item from scratch and write it to the database:
await adapter.post(Adapter.Raw({
  planet: 'Pluto-7',
  mass: 1.309e22,    // kg
  diameter: 2,376.6, // km
  distance: 39       // AU
}));
```

## `DbRaw`

The class used to mark an item as `db-raw` (see [data representations](./Adapter:-general-ideas#three-data-representations)).

It is a trivial class with no own methods and properties. The full definition:

```js
class DbRaw extends Raw {
  static make(source) {
    return new DbRaw(source);
  }
}
```

Example:

```js
const dbItem = await adapter.getByKey(
  {planet: 'Pluto'},
  'planet, mass, diameter, distance',
  null,
  'db-raw'
);
// now dbItem is in the db-raw format as requested
dbItem instanceof Adapter.Raw; // true
dbItem instanceof Adapter.DbRaw; // true
// let's modify it and write back
dbItem.planet.S = 'Pluto-9';
await adapter.post(dbItem); // no transforms are run

// Let's create a db-raw item from scratch and write it to the database:
await adapter.post(Adapter.DbRaw({
  planet: {S: 'Pluto-7'},
  mass: {N: 1.309e22},    // kg
  diameter: {N: 2,376.6}, // km
  distance: {N: 39}       // AU
})); // no transforms are run

// an alternative
await adapter.post(Adapter.DbRaw(
  adapter.toDynamoRaw({
    planet: 'Pluto-5',
    mass: 1.309e22,    // kg
    diameter: 2,376.6, // km
    distance: 39       // AU
  })
)); // no transforms are run
```
