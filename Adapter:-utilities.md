Adapter-specific utilities are used in its implementation and can help the user to create their own algorithms. Most of them are helpers for data-conversion and making `params` objects.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* [`makeParams(options [, project [, params [, skipSelect]]])`](#makeparamsoptions--project--params--skipselect)
* [`cloneParams(params)`](#cloneparamsparams)
* [`cleanGetParams(params)`](#cleangetparamsparams)
* [`checkExistence(params [, invert])`](#checkexistenceparams--invert)
* [`makeListParams(options, project, item [, index])`](#makelistparamsoptions-project-item--index)
* [`addKeyFields(params [, skipSelect])`](#addkeyfieldsparams--skipselect)
* [`convertFrom(item [, ignoreSpecialTypes])`](#convertfromitem--ignorespecialtypes)
* [`convertTo(item [, ignoreSpecialTypes])`](#converttoitem--ignorespecialtypes)
* [`fromDynamo(item [, fields [, returnRaw]])`](#fromdynamoitem--fields--returnraw)
* [`toDynamo(item)`](#todynamoitem)
* [`toDynamoKey(key [, index])`](#todynamokeykey--index)
* [`fromDynamoRaw(item)`](#fromdynamorawitem)
* [`toDynamoRaw(item)`](#todynamorawitem)
* [`async validateItems(items [, isPatch])`](#async-validateitemsitems--ispatch)

### `makeParams(options [, project [, params [, skipSelect]]])`

This method builds a new `params` object based on `options` using the optional argument `params`. The following parameters are supported:

* `options` &mdash; a **required** object. The method may use all possible properties of [options](./Adapter:-general-ideas#options).
* `project` &mdash; an optional boolean. If truthy, a `ProjectionExpression` will be added.
* `params` &mdash; an optional `params` object, which serves as a foundation. See [params](./Adapter:-general-ideas#params) for more details.
* `skipSelect` &mdash; an optional boolean. If truthy, no `Select` property is set. It is required for certain DynamoDB methods.

It returns a new `params` object.

### `cloneParams(params)`

This method creates a copy of its argument and sets a table name. The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be cloned. See [params](./Adapter:-general-ideas#params) for more details.

It returns a new `params` object.

### `cleanGetParams(params)`

This method cleans its argument from properties that make no sense for GET operations. Specifically, it removes `ConditionExpression`.

The method is used in methods, which perform GET and PUT operations sharing the same `params` object, like `cloneXXX()` or `moveXXX()`.

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be processed. See [params](./Adapter:-general-ideas#params) for more details.

It returns a new `params` object.

### `checkExistence(params [, invert])`

This method generates a new `params` object by adding an existence check to an existing `params`. This way an operation can ensure that it doesn't override an existing item, or works with an existing object.

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be processed. See [params](./Adapter:-general-ideas#params) for more details.
* `invert` &mdash; an optional boolean. If truthy, a check for non-existence will be generated. Otherwise, a check for existence.

It returns a new `params` object.

### `makeListParams(options, project, item [, index])`

This method generates a `param` object suitable for mass operations. The following parameters are supported:

* `options` &mdash; a **required** object. The method may use all possible properties of [options](./Adapter:-general-ideas#options).
* `params` &mdash; an optional `params` object, which serves as a foundation. See [params](./Adapter:-general-ideas#params) for more details.
* `item` &mdash; an object used by user-specified `Adapter.prepareListParams()` to build `params` that properly list objects. It can be anything accepted by the said method.
* `index` &mdash; an optional string for the index name.

It returns a new `params` object.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
makeListParams(options, project, item, index) {
  return this.makeParams(options, project, this.prepareListParams(item, index));
}
```

### `addKeyFields(params [, skipSelect])`

This method adds key fields to `ProjectionExpression`. The following parameters are supported:

* `params` &mdash; an optional `params` object, which serves as a foundation. See [params](./Adapter:-general-ideas#params) for more details.
* `skipSelect` &mdash; an optional boolean. If truthy, no `Select` property is set. It is required for certain DynamoDB methods.

It returns a new `params` object.

### `convertFrom(item [, ignoreSpecialTypes])`

This method converts an object from the native DynamoDB format to the regular JSON-like format using the configured converter. The following parameters are supported:

* `item` &mdash; a ** required** object in the native DynamoDB format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.
* `ignoreSpecialTypes` &mdash; an optional boolean. If truthy, no special conversions are performed. See [Utility: convertTypes](./Utility:-convertTypes) for more details.

It returns a converted object.

### `convertTo(item [, ignoreSpecialTypes])`

This method converts an object from the regular JSON-like format to the native DynamoDB format using the configured converter. The following parameters are supported:

* `item` &mdash; a ** required** object in the JSON-like format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.
* `ignoreSpecialTypes` &mdash; an optional boolean. If truthy, no special conversions are performed. See [Utility: convertTypes](./Utility:-convertTypes) for more details.

It returns a converted object.

### `fromDynamo(item [, fields [, returnRaw]])`

This method converts an object retrieved from DynamoDB to a requested data format. The following parameters are supported:

* `item` &mdash; a **required** object. It can be in the native DynamoDB format or the JSON-like format used by `DocumentClient`. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.
* `fields` &mdash; an optional string or an array of strings, which specify what fields we are interested in. See [fields](./Adapter:-general-ideas#fields) for more details.
* `returnRaw` &mdash; an optional string as defined in [Adapter: general ideas](./Adapter:-general-ideas) (`db-raw`, `raw`, or nothing).

It returns a converted object in a given format. The object is marked according to [Indicating data representation](./Adapter:-general-ideas#indicating-representation).

### `toDynamo(item)`

This method converts an object from any data format to a storable format (`db-raw` for `AWS.DynamoDB` client, `raw` for `AWS.DynamoDB.DocumentClient`). The following parameters are supported:

* `item` &mdash; a **required** object. It should be in a supported format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details. The format is recognized as described in [Indicating data representation](./Adapter:-general-ideas#indicating-representation).

It returns a converted object.

### `toDynamoKey(key [, index])`

This method converts a key object from any data format to a storable format (`db-raw` for `AWS.DynamoDB` client, `raw` for `AWS.DynamoDB.DocumentClient`). It works similarly to `toDynamo()` above. Additionally, it sanitizes a key by remove non-key properties. The following parameters are supported:

* `key` &mdash; a **required** object. It should be in a supported format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details. The format is recognized as described in [Indicating data representation](./Adapter:-general-ideas#indicating-representation).
* `index` &mdash; an optional string for the index name.

It returns a converted object.

### `fromDynamoRaw(item)`

This method converts an object from a storable format (`db-raw` for `AWS.DynamoDB` client, `raw` for `AWS.DynamoDB.DocumentClient`) to `raw`. No `specialTypes` processing is performed. It is used to process `Key` and `ExpressionAttributeValues` of `params`.

The following parameters are supported:

* `item` &mdash; a **required** object. It can be in the native DynamoDB format or the JSON-like format used by `DocumentClient` depending on what type of client is used by the adapter. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.

It returns a converted object.

### `toDynamoRaw(item)`

This method converts an object from `raw to a storable format (`db-raw` for `AWS.DynamoDB` client, `raw` for `AWS.DynamoDB.DocumentClient`). No `specialTypes` processing is performed. It is used to create `Key` and `ExpressionAttributeValues` of `params`.

The following parameters are supported:

* `item` &mdash; a **required** object. It should be in `raw` format. See [Data representation](./Adapter:-general-ideas#three-data-representations) for more details.

It returns a converted object.

### `async validateItems(items [, isPatch])`

This method validates an array of items by running `validateItem()` on every item. The following parameters are supported:

* `items` &mdash; a **required** array of items.
* `isPatch` &mdash; an optional boolean. If truthy, `items` contain patches.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async validateItems(items, isPatch) {
  for (let i = 0; i < items.length; ++i) {
    await this.validateItem(items[i], isPatch);
  }
}
```

It returns nothing but may throw an error if an item is not validated properly.
