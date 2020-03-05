[DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html) has a relatively steep learning curve: individual operations, batches, transactions, mass operations, a specific encoding of data objects, no obvious way to do many "normal" database operations like joins, sorting, paging, and so on. Over time certain "pattern" emerge, which are usually manifest themselves in repeating code and the "dreaded" cut-and-paste, both of them can outweigh and obscure a business logic, which is generally unacceptable.

The toolkit is meant to simplify creating data processing utilities and REST APIs using the best practices. It doesn't shield a developer from learning DynamoDB but provides numerous light-weight helpers with reasonable defaults.

# Data format

DynamoDB is a NoSQL key/value database without a fixed schema. Keys can be a singular hashable value or a combination of a hashable value and a sortable/orderable value. A related data can be an arbitrary JSON-like object.