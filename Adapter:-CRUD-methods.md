Individual methods are building blocks or a REST-like API ([CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)), which manipulate individual objects. Internally they use [batch methods](./Adapter:-batch-methods) to generate transactions or call corresponding DynamoDB methods directly.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* [`async getByKey(key [, fields [, params [, returnRaw [, ignoreIndirection]]]])`](#async-getbykeykey--fields--params--returnraw--ignoreindirection)
* [`async get(key [, fields [, params [, returnRaw [, ignoreIndirection]]]])`](#async-getkey--fields--params--returnraw--ignoreindirection)
* [`async post(item)`](#async-postitem)
* [`async put(item [, force [, params]])`](#async-putitem--force--params)
* [`async deleteByKey(key [, params])`](#async-deletebykeykey--params)
* [`async delete(key [, params])`](#async-deletekey--params)
* [`async patchByKey(key, item [, params])`](#async-patchbykeykey-item--params)
* [`async patch(item [, params])`](#async-patchitem--params)
* [`async cloneByKey(key, mapFn [, force [, params [, returnRaw]]])`](#async-clonebykeykey-mapfn--force--params--returnraw)
* [`async clone(item, mapFn [, force [, params [, returnRaw]]])`](#async-cloneitem-mapfn--force--params--returnraw)
* [`async moveByKey(key, mapFn [, force [, params [, returnRaw]]])`](#async-movebykeykey-mapfn--force--params--returnraw)
* [`async move(item, mapFn [, force [, params [, returnRaw]]])`](#async-moveitem-mapfn--force--params--returnraw)

### `async getByKey(key [, fields [, params [, returnRaw [, ignoreIndirection]]]])`

This method retrieves an object by its key. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `fields` &mdash; an optional string or an array that defines a list of fields to be retrieved from a database.
* `params` &mdash; an optional `params` object as it is defined by [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `returnRaw` &mdash; an optional string as defined in [Adapter: general ideas](./Adapter:-general-ideas) (`db-raw`, `raw`, or nothing).
* `ignoreIndirection` &mdash; an optional boolean value. If it is truthy, a possible indirection will be ignored. Otherwise, the behavior depends on the value returned by [Adapter's isIndirectIndex()](./Adapter:-settings#isindirectindexindex).

The method returns a requested object or `undefined` if it was not found.

### `async get(key [, fields [, params [, returnRaw [, ignoreIndirection]]]])`

This method calls `getByKey()` to do its job. It has exactly the same behavior. It is defined for two reasons:

* As a handy alias.
* To be overridden separately if required.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async get(item, fields, params, returnRaw, isIndirectIndex) {
  return this.getByKey(item, fields, params, returnRaw, isIndirectIndex);
}
```

### `async post(item)`

This method writes a new object to a database. The following parameters are supported:

* `item` &mdash; a required object to write to a database. It should contain all the necessary key properties.

The only difference between this method and `put()` (described below) is that `post()` checks that there is no existing object with the same keys &mdash; it does not allow to override an exiting object and fails.

### `async put(item [, force [, params]])`

This method replaces an existing object in a database. The following parameters are supported:

* `item` &mdash; a required object to write to a database. It should contain all the necessary key properties.
* `force` &mdash; an optional boolean value. If it is falsy (the default), a check is generated to make sure that the object already exists. If it is truthy, the object will be written to a database no matter what.
* `params` &mdash; an optional `params` object as it is defined by [putItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#putItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.

Unlike `post()` (see above) this method can be used to write data items unconditionally overriding existing objects if any. If `force` is falsy, the method checks for an existing object and fails if it is not there.

### `async deleteByKey(key [, params])`

This method deletes an object from a database based on its combination of keys. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `params` &mdash; an optional `params` object as it is defined by [deleteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#deleteItem-property). It can be used to specify conditions, indices, and other pertinent technical or logical parameters.

### `async delete(key [, params])`

This method calls `deleteByKey()` to do its job. It has exactly the same behavior. It is defined for two reasons:

* As a handy alias.
* To be overridden separately if required.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async delete(item, params) {
  return this.deleteByKey(item, params);
}
```

### `async patchByKey(key, item [, params])`

This method partially updates an existing object in a database. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
  * If it has some extra properties, they are going to be removed.
* `item` &mdash; a required [patch object](./Patching) to update fields of an existing object in a database.
  * If it has some key properties, they are going to be removed because a patch cannot update keys.
* `params` &mdash; an optional `params` object as it is defined by [updateItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#updateItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.

### `async patch(item [, params])`

This method calls `patchByKey()` to do its job passing `item` as `key` as well assuming that `item` has required key fields as well. It has exactly the same behavior. It is defined for two reasons:

* As a handy alias.
* To be overridden separately if required.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async patch(item, params) {
  return this.patchByKey(item, item, params);
}
```

### `async cloneByKey(key, mapFn [, force [, params [, returnRaw]]])`

This method clones/copies an existing object by modifying it with a function and saving the result to the database. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `force` &mdash; an optional boolean value. If it is falsy (the default), a check is generated to make sure that the object already exists. If it is truthy, the object will be written to a database no matter what.
* `params` &mdash; an optional `params` object as it is defined by [putItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#putItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `returnRaw` &mdash; an optional string as defined in [Adapter: general ideas](./Adapter:-general-ideas).

If the original object was found by `key`, the method will return `true`. Otherwise, it will return `false`.

This method is not a canonical REST operation, but it is frequent enough to warrant its inclusion.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async cloneByKey(key, mapFn, force, params, returnRaw) {
  const item = await this.getByKey(key, null, this.cleanGetParams(params), returnRaw);
  if (typeof item == 'undefined') return false;
  const clonedItem = mapFn(item);
  if (force) {
    await this.put(clonedItem, true, params);
  } else {
    await this.post(clonedItem);
  }
  return true;
}
```

### `async clone(item, mapFn [, force [, params [, returnRaw]]])`

This method calls `cloneByKey()` to do its job. It has exactly the same behavior. It is defined for two reasons:

* As a handy alias.
* To be overridden separately if required.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async clone(item, mapFn, force, params, returnRaw) {
  return this.cloneByKey(item, mapFn, force, params, returnRaw);
}
```

### `async moveByKey(key, mapFn [, force [, params [, returnRaw]]])`

This method moves/renames an existing object by modifying it with a function, saving the result to the database, and deleting the original. Effectively it is very similar to `cloneByKey()` described above and uses the same parameters. The difference is that after copying it deletes the original.

This method is not a canonical REST operation, but it is frequent enough to warrant its inclusion.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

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

### `async move(item, mapFn [, force [, params [, returnRaw]]])`

This method calls `moveByKey()` to do its job. It has exactly the same behavior. It is defined for two reasons:

* As a handy alias.
* To be overridden separately if required.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async move(item, mapFn, force, params, returnRaw) {
  return this.moveByKey(item, mapFn, force, params, returnRaw);
}
```
