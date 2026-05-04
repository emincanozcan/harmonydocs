# What should I do if the WAL file size is abnormal after data is inserted?

**Solution**

If data is added, deleted, and modified frequently when a read transaction is open or the result set is not closed, error 14800047 will be thrown when the WAL file size exceeds the default upper limit.

To solve this problem, check the result set or transaction status.
