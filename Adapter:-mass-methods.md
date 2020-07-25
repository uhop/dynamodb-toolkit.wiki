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

The method returns a requested object or `undefined` if it was not found.

