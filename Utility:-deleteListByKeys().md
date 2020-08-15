This utility deletes a list of items by keys.

# How to use

The following interface is provided:

```js
// signature
const deleteListByKeys = async (client, tableName, keys) => { /*...*/ };
```

It can be included like that:

```js
const deleteListByKeys = require('dynamodb-toolkit/utils/deleteListByKeys');
```

Example:

```js
const deleteListByKeys = require('dynamodb-toolkit/utils/deleteListByKeys');

// ...

const total = await deleteListByKeys(client, 'main-db', [key1, key2, key3]);
```

Alternatively, it can be used via a shortcut through [deleteList()](./Utility:-deleteList()):

```js
const deleteList = require('dynamodb-toolkit/utils/deleteList');

// ...

const total = await deleteList.byKeys(client, 'main-db', [key1, key2, key3]);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `tableName` &mdash; a **required** table name as a string. It will override `TableName` in `params`.
* `keys` &mdash; a **required** array of keys to retrieve.
  * Keys should be in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.

# Behavior and the returned value

The function deletes the requested items and returns their number. Duplicated keys are prohibited by DynamoDB. If a key does not correspond to any item, it will be skipped and no error will be thrown.

Internally it uses [applyBatch()](./Utility:-applyBatch()) for efficiency.
