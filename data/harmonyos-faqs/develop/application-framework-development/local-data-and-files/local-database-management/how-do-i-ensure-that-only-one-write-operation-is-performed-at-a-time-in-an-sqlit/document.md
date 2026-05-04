# How do I ensure that only one write operation is performed at a time in an SQLite-based database? How do I create an index?

You can use transactions to ensure that only one write operation is performed at a time. To create an index, refer to the index creation syntax specifications in the SQLite official document.

1\. Define constants of the SQL statement.

const SQL\_CREATE\_TABLE = 'CREATE TABLE IF NOT EXISTS employee (id INTEGER PRIMARY KEY AUTOINCREMENT,name TEXT NOT NULL,age INTEGER,salary REAL)';

const CREATE\_INDEX = 'CREATE INDEX idx\_name ON employee (name)';

2\. Use **executeSql** to execute the SQL statement that contains specified parameters but does not return values.

this.rdbStore.executeSql(SQL\_CREATE\_TABLE);

this.rdbStore.executeSql(CREATE\_INDEX);

**Reference**

[beginTransaction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-data-relationalstore-rdbstore#begintransaction)
