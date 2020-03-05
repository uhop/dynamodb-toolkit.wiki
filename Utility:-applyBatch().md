This utility is used run a batch of updates as defined in [batchWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchWriteItem-property). It uses [batch objects](./Batch-objects) as input and process only "put" and "delete" actions ignoring the rest. These objects can be created by `makePost()`, `makePut()` and/or `makeDelete()` of [Adapter's batch methods](./Adapter:-batch-methods) or manually.

# How to use

The utility as an asynchronous function, which takes a variable number of parameters:

```js
// signature
const applyBatch = async (client, ...requests) { /*...*/ };
```

It can be included like this:

```js
const applyBatch = require('dynamodb-toolkit/utils/applyBatch');
```

# Arguments

The first argument is mandatory and it should be a client object to process a batch. It can be `client` property of [Adapter](./Adapter) or it can be created manually:

```js
const AWS = require('aws-sdk');
const client = new AWS.DynamoDB();
```

Or using a helper function [createClient()](./Utility:-createClient()):

```js
const createClient = require('dynamodb-toolkit/utils/applyBatch');
const AWS = require('aws-sdk');
const client = new AWS.DynamoDB();
```
