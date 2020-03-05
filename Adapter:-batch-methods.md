Batch methods are used to generate [batch objects](./Batch-objects), which are used internally and can be used by [applyBatch()](./Utility:-applyBatch()), [applyTransaction()](./Utility:-applyTransaction()), [getBatch()](./Utility:-getBatch()), and [getTransaction()](./Utility:-getTransaction()). The batch methods deal with individual database records.

# `async makeGet(key, [fields, [params]])`

This method builds a structure suitable to read an object from a database based on its combination of keys. The following parameters are supported:

* `key` &mdash; a mandatory object, which contains necessary keys as properties.
* `fields` &mdash; an optional string or object that defines a list of fields to be retrieved from a database. If it is falsy, all non-technical fields will be retrieved. Otherwise it can be one of two:
  * String with comma-separated field names.
  * Object with properties named as required field names. Their payload is usually set to `1`.
* `params` &mdash; an optional `params` object as it is defined by [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property). It can be used to specify additional conditions, indicies, and other pertinent technical or logical parameters.

The method returns a "get" [batch object](./Batch-objects) with this shape: `{action: "get", adapter, params}`.

# `async makeCheck(key, params)`

This method builds a structure suitable to run checks on an object from a database based on its combination of keys. The following parameters are supported:

* `key` &mdash; a mandatory object, which contains necessary keys as properties.
* `params` &mdash; a mandatory `params` object as it is defined in [transactWriteItems()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactWriteItems-property) for `ConditionCheck`. It should be used to specify conditions, indicies, and other pertinent technical or logical parameters.

The method returns a "check" [batch object](./Batch-objects) with this shape: `{action: "check", params}`.