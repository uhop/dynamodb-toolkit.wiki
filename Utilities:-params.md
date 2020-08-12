The following utilities dealing with `params` object of DynamoDB are available:

* Low-level:
  * [cloneParams()](./Utility:-cloneParams()) &mdash; creates a writable copy of `params`.
  * [cleanParams()](./Utility:-cleanParams()) &mdash; removes unused items from `ExpressionAttributeNames` and `ExpressionAttributeValues`.
  * [combineParams()](./Utility:-combineParams()) &mdash; combines `ExpressionAttributeNames` and `ExpressionAttributeValues` of two `params` objects.
* High-level:
  * [addProjection()](./Utility:-addProjection()) &mdash; adds the requested fields to `ProjectionExpression` updating `ExpressionAttributeNames` as necessary.
  * [filtering()](./Utility:-filtering()) &mdash; generates `FilterExpression` for a substring search updating `ExpressionAttributeNames` and `ExpressionAttributeValues`.
  * [prepareUpdate()](./Utility:-prepareUpdate()) &mdash; generates `UpdateExpression` for a [patch object](./Patching) updating `ExpressionAttributeNames` and `ExpressionAttributeValues`.
