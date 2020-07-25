Individual methods are building blocks or a REST-like API, which manipulate individual objects. Internally they use [batch methods](./Adapter:-batch-methods) to generate transactions or call corresponding DynamoDB methods directly.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* [`async scanAllByParams(params [, fields [, returnRaw]])`](#)
* [`async getAllByParams(params [, options [, returnRaw]])`](#)
* [`async getByKeys(keys [, fields [, params [, returnRaw]]])`](#)
* [`async getAll(options, item [, index [, returnRaw]])`](#)
* [`async putAll(items)`](#)
* [`async deleteAllByParams(params)`](#)
* [`async deleteByKeys(keys)`](#)
* [`async deleteAll(options, item [, index])`](#)
* [`async cloneAllByParams(params, mapFn [, returnRaw])`](#)
* [`async cloneByKeys(keys, mapFn [, returnRaw])`](#)
* [`async cloneAll(options, mapFn, item [, index [, returnRaw]])`](#)
* [`async moveAllByParams(params, mapFn [, returnRaw])`](#)
* [`async moveByKeys(keys, mapFn [, returnRaw])`](#)
* [`async moveAll(options, mapFn, item [, index [, returnRaw]])`](#)

### `async scanAllByParams(params [, fields [, returnRaw]])`

This method is used by the user's data processing code to iterate over items. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `fields` &mdash; an optional string or object that defines a list of fields to be retrieved from a database.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).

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

### `async getAllByParams(params [, options [, returnRaw]])`

This method returns items according to `params`. The result is paged and subsetted. The following parameters are supported:

* `params` &mdash; an optional `params` object as it is defined by [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `options` &mdash; an optional object described in [argument `options`](./Adapter:-general-ideas#options). Only `offset`, `limit`, and `fields` properties are used.
* `returnRaw` &mdash; an optional string for a returned data format (`db-raw`, `raw`, or nothing).

It returns `{data, offset, limit, total}` as described in [Paging](./General-ideas#paging).