# What are the search capabilities supported by the RDB store?

SQL query: The RDB store leverages the SQLite underlying, which supports standard SQL query syntax and can perform operations such as **SELECT**, **INSERT**, **UPDATE**, and **DELETE**.

Index: You can create indexes for columns to improve query performance. You can use the **CREATE INDEX** statement to create an index in SQLite.

Join query: You can use the **JOIN** keyword to perform multi-table join query.

Full-text search: SQLite support full-text search through the FTS3 extension module.
