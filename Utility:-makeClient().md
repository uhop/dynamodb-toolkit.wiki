This module includes two related utilities:

* Create options with filled-in region and credentials depending on a profile name.
* Create a DynamoDB client using those options.

# How to use

The utility takes the following parameters:

```js
// signatures
const makeClient = (AWS, pragmas, options) => { /*...*/ };
makeClient.getOptions = (AWS, pragmas = {}) => { /*...*/ };
```

It can be included like that:

```js
const makeClient = require('dynamodb-toolkit/utils/makeClient');
```

Example:

```js
const makeClient = require('dynamodb-toolkit/utils/makeClient');

const AWS = require('aws-sdk');

// ...

const client = makeClient(AWS);
```

# Arguments

The following parameters are supported:

* `AWS` &mdash; a **required** [AWS](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/) object (with services).
* `pragmas` &mdash; an optional object. The default: `{}`. The following optional properties are recognized:
  * `profile` &mdash; a profile name as a string. If not specified it is determined by [getProfileName()](./Utility:-getProfileName()).
  * `warn` &mdash; a boolean flag. If it is truthy, it prints to the console the decisions. The default: `false`.
  * `docClient` &mdash; a boolean flag. If it is truthy, an instance of [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html) is created. Otherwise, an instance of [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html) is made. The default: `false`.
* `options` &mdash; an optional object, which is used to configure a client. The initial value (region and credentials) are provided by `makeClient.getOptions()`, then it is overlayed by `options`. The result should be suitable to be an argument for a client's constructor. See [AWS.DynamoDB.DocumentClient()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#constructor-property) and [AWS.DynamoDB()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) for more details.

# Behavior and the returned value

`makeClient.getOptions()` returns an options object with filled-in region and credentials, if it was possible to detect them. It uses the following algorithm:

* It reads `config` file to determine a region using a profile name.
  * If it is not present, it tries to read a region from the `default` profile.
  * Otherwise, a region is not set.
* It reads `credentials` file to determine credentials using a profile name.
  * If it is not present, it tries to read credentials from the `default` profile.
  * Otherwise, credentials are not set.

`makeClient()` returns a prepared client.

It is up to a developer to set up the proper `config` and `credentials` files. See [AWS configuration files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) for more details.

The main value of `makeClient` is to run command-line utilities with a simple way to switch profiles or to run lambdas locally and in the cloud without any major setup efforts &mdash; just run as something like: `npm start -- --profile dev`.
