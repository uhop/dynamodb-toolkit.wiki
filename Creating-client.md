Many utilities use `client` as a mandatory parameter, which defines what account and what region we should use for our communications with a database. How to create one?

It can be `client` property of [Adapter](./Adapter) or it can be created manually:

```js
const AWS = require('aws-sdk');
const client = new AWS.DynamoDB();
```

Alternatively it can be created using a helper function [createClient()](./Utility:-createClient()):

```js
const createClient = require('dynamodb-toolkit/utils/applyBatch');
const AWS = require('aws-sdk');
const client = createClient(AWS, 'prod');
```

`createClient()` can take a profile name and read corresponding `credentials` and `config` files to extract necessary secrets and a region.