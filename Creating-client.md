Many utilities use `client` as a mandatory parameter, which defines what account and what region we should use for our communications with a database. How to create one?

It can be created manually:

```js
const AWS = require('aws-sdk');
const client = new AWS.DynamoDB();
```

Alternatively it can be created using a helper function [makeClient()](./Utility:-makeClient()):

```js
const makeClient = require('dynamodb-toolkit/utils/makeClient');
const AWS = require('aws-sdk');
const client = makeClient(AWS, {profile: 'prod'});
```

`makeClient()` can take a profile name and read corresponding `credentials` and `config` files to extract necessary secrets and a region. If `profile` is not specified, the command-line arguments will be inspected to find it. See [makeClient()](./Utility:-makeClient()) for more details.
