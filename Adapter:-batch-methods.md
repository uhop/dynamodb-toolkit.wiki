Batch methods are used to generate [batch objects](./Batch-objects), which are used internally and can be used by [applyBatch()](./Utility:-applyBatch()), [applyTransaction()](./Utility:-applyTransaction()), [getBatch()](./Utility:-getBatch()), and [getTransaction()](./Utility:-getTransaction()). The batch methods deal with individual database records and return a built batch object.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* [`async makeGet(key [, fields [, params]])`](#async-makegetkey--fields--params)
* [`async makeCheck(key, params)`](#async-makecheckkey-params)
* [`async makePost(item)`](#async-makepostitem)
* [`async makePut(item [, force [, params]])`](#async-makeputitem--force--params)
* [`async makePatch(key, item [, params])`](#async-makepatchkey-item--params)
* [`async makeDelete(key [, params])`](#async-makedeletekey--params)

### `async makeGet(key [, fields [, params]])`

This method builds a structure suitable to read an object from a database based on its combination of keys. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `fields` &mdash; an optional string or object that defines a list of fields to be retrieved from a database. If it is falsy, all non-technical fields will be retrieved. Otherwise, it can be one of two:
  * String with comma-separated field names.
  * Array of field names as strings.
* `params` &mdash; an optional `params` object as it is defined by [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.

The method returns a "get" [batch object](./Batch-objects) with this shape: `{action: "get", adapter, params}`.

### `async makeCheck(key, params)`

This method builds a structure suitable to run checks on an object from a database based on its combination of keys. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `params` &mdash; a required `params` object as it is defined in [transactWriteItems()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactWriteItems-property) for `ConditionCheck`. It should be used to specify conditions, indices, and other pertinent technical or logical parameters.

The method returns a "check" [batch object](./Batch-objects) with this shape: `{action: "check", params}`.

### `async makePost(item)`

This method builds a structure suitable to write a new object to a database. The following parameters are supported:

* `item` &mdash; a required object to write to a database. It should contain all the necessary key properties.

The method returns a "put" [batch object](./Batch-objects) with this shape: `{action: "put", params}`.

The only difference between this method and `makePut()` (described next) is that `makePost()` checks that there is no existing object with the same keys &mdash; it does not allow to override an exiting object and fails.

### `async makePut(item [, force [, params]])`

This method builds a structure suitable to replace an existing object in a database. The following parameters are supported:

* `item` &mdash; a required object to write to a database. It should contain all the necessary key properties.
* `force` &mdash; an optional boolean value. If it is falsy (the default), a check is generated to make sure that the object already exists. If it is truthy, the object will be written to a database no matter what.
* `params` &mdash; an optional `params` object as it is defined by [putItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#putItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.

The method returns a "put" [batch object](./Batch-objects) with this shape: `{action: "put", params}`.

Unlike `makePost()` (see above) this method can be used to write data items unconditionally overriding existing objects if any. If `force` is falsy, the method checks for an existing object and fails if it is not there.

### `async makePatch(key, item [, params])`

This method builds a structure suitable to replace an existing object in a database. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `item` &mdash; a required [patch object](./Patching) to update fields of an existing object in a database.
* `params` &mdash; an optional `params` object as it is defined by [updateItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#updateItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.

The method returns a "patch" [batch object](./Batch-objects) with this shape: `{action: "patch", params}`.

### `async makeDelete(key [, params])`

This method builds a structure suitable to delete an object from a database based on its combination of keys. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `params` &mdash; a required `params` object as it is defined by [deleteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#deleteItem-property). It can be used to specify conditions, indices, and other pertinent technical or logical parameters.

The method returns a "delete" [batch object](./Batch-objects) with this shape: `{action: "delete", params}`.

# Example

Batch methods are used to implement many [individual (CRUD) methods](./Adapter:-CRUD-methods). They are especially useful for writing custom algorithms. This is how `Adapter`'s `moveByKey()` is implemented:

```js
async moveByKey(key, mapFn, force, params, returnRaw) {
  const item = await this.getByKey(key, null, this.cleanGetParams(params), returnRaw);
  if (typeof item == 'undefined') return false;
  const clonedItem = mapFn(item),
    writeBatch = await (force ? this.makePut(clonedItem, true, params) : this.makePost(clonedItem)),
    writeChecks = await this.checkConsistency(writeBatch),
    deleteBatch = await this.makeDelete(key, params),
    deleteChecks = await this.checkConsistency(deleteBatch);
  await applyTransaction(this.client, writeChecks, writeBatch, deleteChecks, deleteBatch);
  return true;
}
```

All mutating operations (writing the cloned object and deleting the original) are grouped into one transaction together with possible consistency checks ensuring that our database stays consistent.