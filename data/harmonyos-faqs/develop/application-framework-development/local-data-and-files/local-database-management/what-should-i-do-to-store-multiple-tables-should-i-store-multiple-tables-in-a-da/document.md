# What should I do to store multiple tables? Should I store multiple tables in a database or store each table in a database? What are the principles of using these two solutions?

You are advised to store multiple tables in a database. Creating an independent database for each table results in a linear increase in the number of database instances, significantly increasing O&M complexity and resource overhead. In addition, the multi-database solution consumes connection pool resources and introduces architecture complexity when cross-database JOIN or transaction is required.
