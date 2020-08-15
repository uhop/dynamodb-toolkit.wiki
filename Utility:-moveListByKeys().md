This utility moves a list of items by keys. It is similar to [moveListByKeys()](./Utility:-moveListByKeys()), but after copying it removes originals.

# How to use

The following interface is provided:

```js
// signature
const moveListByKeys = async (client, tableName, keys, mapFn) => { /*...*/ };
```

It can be included like that:

```js
const moveListByKeys = require('dynamodb-toolkit/utils/moveListByKeys');
```

Example:

```js
const moveListByKeys = require('dynamodb-toolkit/utils/moveListByKeys');

// ...

const total = await moveListByKeys(client, 'main-db', [key1, key2, key3], item => {
  item.name += ' (copy)';
  return item;
});
```

Alternatively, it can be used via a shortcut through [moveList()](./Utility:-moveList()):

```js
const moveList = require('dynamodb-toolkit/utils/moveList');

// ...

const total = await moveList.byKeys(client, 'main-db', [key1, key2, key3], item => {
  item.name += ' (copy)';
  return item;
});
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `tableName` &mdash; a **required** table name as a string. It will override `TableName` in `params`.
* `keys` &mdash; a **required** array of keys to retrieve.
  * Keys should be in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.
* `mapFn` &mdash; a **required** function. It takes an item from `items` and returns a transformed item.
  * Both the original and transfomed items are in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.

# Behavior and the returned value

The function moves the requested items and returns their number. Duplicated keys are prohibited by DynamoDB. If a key does not correspond to any item, it will be skipped and no error will be thrown.

Internally it uses [readListByKeys()](./Utility:-readListByKeys()) and [applyBatch()](./Utility:-applyBatch()).
