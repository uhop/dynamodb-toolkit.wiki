Batch objects are used to generate structures consumable by batch-related DynamoDB API calls:

* [batchGetItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchGetItem-property)
* [batchWriteItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#batchWriteItem-property)
* [transactGetItems()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactGetItems-property)
* [transactWriteItems()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactWriteItems-property)

They can be created by [Adapter's batch methods](./Adapter:-batch-methods) and executed with the following utilities:

* [applyBatch()](./Utility:-applyBatch())
* [applyTransaction()](./Utility:-applyTransaction())
* [getBatch()](./Utility:-getBatch())
* [getTransaction()](./Utility:-getTransaction())

A batch object has the following properties:

* `action` &mdash; a string indicating a type of action:
  * `"get"`
  * `"check"`
  * `"put"`
  * `"patch"`
  * `"delete"`
* `params` &mdash; an object suitable as a parameter depending on action's value:
  * `"get"` &mdash; [getItem(params)](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property)
  * `"check"` &mdash; `ConditionCheck` described in [transactWriteItems()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#transactWriteItems-property)
  * `"put"` &mdash; [putItem(params)](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#putItem-property)
  * `"patch"` &mdash; [updateItem(params)](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#updateItem-property)
  * `"delete"` &mdash; [deleteItem(params)](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#deleteItem-property)
* `adapter` &mdash; an [Adapter](./Adapter) object. It should be specified for `get` actions.