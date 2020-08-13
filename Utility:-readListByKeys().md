This utility retrieves a list of items by keys.

# How to use

Two interfaces and a shortcut are provided:

```js
// signature
const readListByKeys = async (client, tableName, keys, params) => { /*...*/ };
```

It can be included like that:

```js
const readListByKeys = require('dynamodb-toolkit/utils/readListByKeys');
```

Example:

```js
const readListByKeys = require('dynamodb-toolkit/utils/readListByKeys');

// ...

const items = await readListByKeys(client, 'main-db', [key1, key2, key3]);
```

Alternatively, it can be used via a shortcut through [readList()](./Utility:-readList()):

```js
const readList = require('dynamodb-toolkit/utils/readList');

// ...

const items = await readList.byKeys(client, 'main-db', [key1, key2, key3]);
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `tableName` &mdash; a **required** table name as a string. It will override `TableName` in `params`.
* `keys` &mdash; a **required** array of keys to retrieve.
  * Keys should be in `db-raw` or `raw` format depending on `client`'s type. See [data representations](./Adapter:-general-ideas#three-data-representations) for more details.
* `params` &mdash; an optional `params` object. If present, its properties will be used to retrieve items.

# Behavior and the returned value

The function returns an array of items. Items do not correspond to the array of keys and can be in any order. Duplicated keys are prohibited by DynamoDB. If a key does not correspond to any item, it will be missing in the result and no error will be thrown.

Internally it uses [getBatch()](./Utility:-getBatch()) for efficiency.
