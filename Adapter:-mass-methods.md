Mass methods are patterned on [individual (CRUD) methods](./Adapter:-CRUD-methods) but work with multiple items at once. Mass methods are usually about efficiency and may cut some corners for speed. They rarely use transactions, or do consistency checks, relying on batch operations. If you need complex consistency checks, consider [generic methods](./Adapter:-generic-methods).

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* [`async scanAllByParams(params [, fields [, returnRaw [, ignoreIndirection]]])`](#async-scanallbyparamsparams--fields--returnraw--ignoreindirection)
* [`async getAllByParams(params [, options [, returnRaw [, ignoreIndirection]]])`](#async-getallbyparamsparams--options--returnraw--ignoreindirection)
* [`async getByKeys(keys [, fields [, params [, returnRaw [, ignoreIndirection]]]])`](#async-getbykeyskeys--fields--params--returnraw--ignoreindirection)
* [`async getAll(options, item [, index [, returnRaw [, ignoreIndirection]]])`](#async-getalloptions-item--index--returnraw--ignoreindirection)
* [`async putAll(items)`](#async-putallitems)
* [`async deleteAllByParams(params)`](#async-deleteallbyparamsparams)
* [`async deleteByKeys(keys)`](#async-deletebykeyskeys)
* [`async deleteAll(options, item [, index])`](#async-deletealloptions-item--index)
* [`async cloneAllByParams(params, mapFn [, returnRaw])`](#async-cloneallbyparamsparams-mapfn--returnraw)
* [`async cloneByKeys(keys, mapFn [, returnRaw])`](#async-clonebykeyskeys-mapfn--returnraw)
* [`async cloneAll(options, mapFn, item [, index [, returnRaw]])`](#async-clonealloptions-mapfn-item--index--returnraw)
* [`async moveAllByParams(params, mapFn [, returnRaw])`](#async-moveallbyparamsparams-mapfn--returnraw)
* [`async moveByKeys(keys, mapFn [, returnRaw])`](#async-movebykeyskeys-mapfn--returnraw)
* [`async moveAll(options, mapFn, item [, index [, returnRaw]])`](#async-movealloptions-mapfn-item--index--returnraw)

### `async scanAllByParams(params [, fields [, returnRaw [, ignoreIndirection]]])`

This method is used by the user's data processing code to iterate over items. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `fields` &mdash; an optional string or an array that defines a list of fields to be retrieved from a database.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
* `ignoreIndirection` &mdash; an optional boolean value. If it is truthy, a possible indirection will be ignored. Otherwise, the behavior depends on the value returned by [Adapter's isIndirectIndex()](./Adapter:-settings#isindirectindexindex).

The method returns an object with the following properties:

* `items` &mdash; an array of retrieved items in the order.
* `nextParams` &mdash; if `scanAllByParams()` may continue iterations, this is a value of the next `params`. Otherwise, it is `null`.

Example of use:

```js
// start iterations
let params = initialParams;
while (params) {
  const result = await adapter.scanAllByParams(params);

  // do something with items
  for (const item of result.items) console.log(item);

  params = result.nextParams;
}
// done
```

### `async getAllByParams(params [, options [, returnRaw [, ignoreIndirection]]])`

This method returns items according to `params`. The result is paged and subsetted. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `options` &mdash; an optional object described in [argument `options`](./Adapter:-general-ideas#options). Only `offset`, `limit`, and `fields` properties are used.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
* `ignoreIndirection` &mdash; an optional boolean value. If it is truthy, a possible indirection will be ignored. Otherwise, the behavior depends on the value returned by [Adapter's isIndirectIndex()](./Adapter:-settings#isindirectindexindex).

It returns `{data, offset, limit, total}` as described in [Paging](./General-ideas#paging).

### `async getByKeys(keys [, fields [, params [, returnRaw [, ignoreIndirection]]]])`

This method retrieves several items by their keys with an optional subsetting. The following parameters are supported:

* `keys` &mdash; an array of key objects.
* `fields` &mdash; an optional string or an array that defines a list of fields to be retrieved from a database.
* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
* `ignoreIndirection` &mdash; an optional boolean value. If it is truthy, a possible indirection will be ignored. Otherwise, the behavior depends on the value returned by [Adapter's isIndirectIndex()](./Adapter:-settings#isindirectindexindex).

It returns an array of found items. Note that if an item is not found, e.g., a key was not correct, it will be silently ignored and not included in the result.

### `async getAll(options, item [, index [, returnRaw [, ignoreIndirection]]])`

This method is similar to `getAllByParams()` but it builds `params` using generic mechanisms: `options` and `item`. The following parameters are supported:

* `options` &mdash; an optional object described in [argument `options`](./Adapter:-general-ideas#options). All available properties can be used.
* `item` &mdash; an object used by user-specified `Adapter.prepareListParams()` to build `params` that properly list objects. It can be anything accepted by the said method.
* `index` &mdash; an optional string for the index name.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
* `ignoreIndirection` &mdash; an optional boolean value. If it is truthy, a possible indirection will be ignored. Otherwise, the behavior depends on the value returned by [Adapter's isIndirectIndex()](./Adapter:-settings#isindirectindexindex).

It returns an array of found items. Note that if an item is not found, e.g., a key was not correct, it will be silently ignored and not included in the result.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async getAll(options, item, index, returnRaw, ignoreIndirection) {
  const params = this.makeListParams(options, true, item, index);
  return this.getAllByParams(params, options, returnRaw, ignoreIndirection);
}
```

### `async putAll(items)`

This method writes multiple items to the database at once. It can override existing items. The following parameters are supported:

* `items` &mdash; an array of items to write.

It returns a number of processed items.

### `async deleteAllByParams(params)`

This method deletes all items that match `params`. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.

It returns a number of processed items.

### `async deleteByKeys(keys)`

This method deletes items by their keys. The following parameters are supported:

* `keys` &mdash; an array of key objects.

It returns a number of processed items.

### `async deleteAll(options, item [, index])`

This method is similar to `deleteAllByParams()` but it builds `params` using generic mechanisms: `options` and `item`. The following parameters are supported:

* `options` &mdash; an optional object described in [argument `options`](./Adapter:-general-ideas#options). Only `filter` can be used.
* `item` &mdash; an object used by user-specified `Adapter.prepareListParams()` to build `params` that properly list objects. It can be anything accepted by the said method.
* `index` &mdash; an optional string for the index name.

It deletes found items and returns a number of processed items.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async deleteAll(options, item, index) {
  const params = this.makeListParams(options, false, item, index);
  return this.deleteAllByParams(params);
}
```

### `async cloneAllByParams(params, mapFn [, returnRaw])`

This method clones/copies all items that match `params` after mutating them with a user-supplied function. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
  * Note that this method does not return an item. `returnRaw` is used to specify data format for the argument of `mapFn`.

It returns a number of processed items.

### `async cloneByKeys(keys, mapFn [, returnRaw])`

This method clones/copies items by their keys after mutating them with a user-supplied function. The following parameters are supported:

* `keys` &mdash; an array of key objects.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
  * Note that this method does not return an item. `returnRaw` is used to specify data format for the argument of `mapFn`.

It returns a number of processed items.

### `async cloneAll(options, mapFn, item [, index [, returnRaw]])`

This method is similar to `cloneAllByParams()` but it builds `params` using generic mechanisms: `options` and `item`. The following parameters are supported:

* `options` &mdash; an optional object described in [argument `options`](./Adapter:-general-ideas#options). All available properties can be used.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `item` &mdash; an object used by user-specified `Adapter.prepareListParams()` to build `params` that properly list objects. It can be anything accepted by the said method.
* `index` &mdash; an optional string for the index name.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
  * Note that this method does not return an item. `returnRaw` is used to specify data format for the argument of `mapFn`.

It clones/copies found items after mutating them with a user-supplied function and returns a number of processed items.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async cloneAll(options, mapFn, item, index, returnRaw) {
  const params = this.makeListParams(options, false, item, index);
  return this.cloneAllByParams(params, mapFn, returnRaw);
}
```

### `async moveAllByParams(params, mapFn [, returnRaw])`

This method moves/renames all items that match `params` after mutating them with a user-supplied function. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
  * Note that this method does not return an item. `returnRaw` is used to specify data format for the argument of `mapFn`.

It returns a number of processed items.

### `async moveByKeys(keys, mapFn [, returnRaw])`

This method moves/renames items by their keys after mutating them with a user-supplied function. The following parameters are supported:

* `keys` &mdash; an array of key objects.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
  * Note that this method does not return an item. `returnRaw` is used to specify data format for the argument of `mapFn`.

It returns a number of processed items.

### `async moveAll(options, mapFn, item [, index [, returnRaw]])`

This method is similar to `moveAllByParams()` but it builds `params` using generic mechanisms: `options` and `item`. The following parameters are supported:

* `options` &mdash; an optional object described in [argument `options`](./Adapter:-general-ideas#options). All available properties can be used.
* `mapFn` &mdash; a required function. It takes an object in a format defined by `returnRaw` and returns a transformed object to be saved.
  * Try to avoid paradoxes and modify keys of the object, so it will be saved as a different object.
* `item` &mdash; an object used by user-specified `Adapter.prepareListParams()` to build `params` that properly list objects. It can be anything accepted by the said method.
* `index` &mdash; an optional string for the index name.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).
  * Note that this method does not return an item. `returnRaw` is used to specify data format for the argument of `mapFn`.

It moves/renames found items after mutating them with a user-supplied function and returns a number of processed items.

This is a generic method, which is implemented in terms of other methods. This is its full implementation:

```js
async moveAll(options, mapFn, item, index, returnRaw) {
  const params = this.makeListParams(options, false, item, index),
    result = await this.cloneAllByParams(params, mapFn, returnRaw);
  await this.deleteAllByParams(params);
  return result;
}
```
