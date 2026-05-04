# What does it mean if rowCount in resultSet returned by RdbStore.query() is -1?

When **RdbStore.query()** is used to obtain the **resultSet** object, the query fails and the return value is **\-1**.

A possible cause is as follows:

When **query()** is called after an incorrect table name is passed to the **RdbPredicates** object, the **resultSet** returned is not empty and no exception is thrown. However, an exception will be thrown when the **resultSet** object is operated.

**ROWCOUNT == 0**: No data is contained in the table.

**ROWCOUNT == -1**: No table exists.
