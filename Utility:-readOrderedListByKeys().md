This utility retrieves a list of items by keys and returns them in the order of keys. Its modeled on [readListByKeys()](./Utility:-readListByKeys()) and based on it.

# How to use

The following interface is provided:

```js
// signature
const readOrderedListByKeys = async (client, tableName, keys, params) => { /*...*/ };
```

It can be included like that:

```js
const readOrderedListByKeys = require('dynamodb-toolkit/utils/readOrderedListByKeys');
```

Example:

```js
const readOrderedListByKeys = require('dynamodb-toolkit/utils/readOrderedListByKeys');

// ...

const items = await readOrderedListByKeys(client, 'main-db', [key1, key2, key3]);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `tableName` &mdash; a **required** table name as a string. It will override `TableName` in `params`.
* `keys` &mdash; a **required** array of keys to retrieve.
  * Keys should be in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.
* `params` &mdash; an optional `params` object. If present, its properties will be used to retrieve items.

# Behavior and the returned value

The function returns an array of items. Items correspond to the array of keys. Duplicated keys are prohibited by DynamoDB. If a key does not correspond to any item, it will be represented by `undefined` in the result and no error will be thrown.

This utility assumes that `params` retrieves all necessary keys either by not restricting returned items or including necessary fields in `ProjectionExpression`.
