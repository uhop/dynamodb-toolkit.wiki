This utility allows iterating over retrieved items (specified by a `params` object) with a convenient interface of an asynchronous generator.

For REST-style services consider using [paginateList()](./Utility:-paginateList()).

# How to use

Two interfaces are provided:

```js
// signatures
const iterateList = async function*(client, params) { /* ... */ }
iterateList.byItem = async function*(client, params) { /* ... */ }
```

It can be included like that:

```js
const iterateList = require('dynamodb-toolkit/utils/iterateList');
```

Example:

```js
const iterateList = require('dynamodb-toolkit/utils/iterateList');

// ...

// #1
for await (const data of iterateList(client, params)) {
  data.Items.forEach(item => console.log(item));
}

// #2
for await (const item of iterateList.byItem(client, params)) {
  console.log(item);
}
```

# Arguments

The following parameters are supported:

* `client` &mdash; a **required** object. It is an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) or [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property).
* `params` &mdash; a **required** `params` object suitable for DynamoDB's `query()` or `scan()` operations.

# Behavior and the returned value

The functions return an asynchronous generator suitable to be iterated with `for await(...)`. `iterateList()` iterates over results of [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property). `iterateList.byItem()` iterates over individual items.

It duplicates the functionality of [readList()](./Utility:-readList()) and provides a more convenient interface. The big difference is that asynchronous generators are supported starting with Node 10, while `readList()` will work in earlier versions.

Internally it uses DynamoDB's [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) if `KeyConditionExpression` is present in `params` or [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property) otherwise. If `client` is an instance of [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html), then its [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#query-property) and [scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#scan-property) will be used.
