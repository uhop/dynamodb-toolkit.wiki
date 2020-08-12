The following utilities dealing with [batches](./Batch-objects) are available:

* Low-level:
  * Batch utilities implement the recommended [exponential backoff and jitter algorithm](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) and use the efficient batching techniques:
    * [batchGet()](./Utility:-batchGet()) &mdash; retrieves a group of objects.
    * [batchWrite()](./Utility:-batchWrite()) &mdash; writes a group of objects.
* High-level:
  * Batches:
    * [getBatch()](./Utility:-getBatch()) &mdash; reads efficiently multiple objects.
    * [applyBatch()](./Utility:-applyBatch()) &mdash; writes reads efficiently multiple objects.
  * Transactions:
    * [getTransaction()](./Utility:-getTransaction()) &mdash; runs a read transaction.
    * [applyTransaction()](./Utility:-applyTransaction()) &mdash; runs a write transaction.

Batches can be created manually but [Adapter's batch methods](./Adapter:-batch-methods) help a lot.