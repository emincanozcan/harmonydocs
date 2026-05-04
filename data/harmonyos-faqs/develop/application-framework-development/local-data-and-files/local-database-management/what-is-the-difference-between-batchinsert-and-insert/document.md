# What is the difference between **batchInsert()** and **insert()**?

**batchInsert()** offers 100 times higher efficiency than **insert()**. When 100 records need to be inserted, 100 operations are required for transaction insertion, but only one operation is required for batch insertion. The **batchInsert()** API writes data in a single operation, and the internal transaction processing mechanism is included.
