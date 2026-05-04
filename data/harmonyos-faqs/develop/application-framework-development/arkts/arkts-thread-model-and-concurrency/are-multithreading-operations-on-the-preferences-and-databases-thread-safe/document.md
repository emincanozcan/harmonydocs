# Are multithreading operations on the preferences and databases thread-safe?

The methods are thread-safe.

-   The preferences APIs are thread-safe and support multi-thread access, but synchronization control is essential for write operations to ensure data consistency.
-   The SQLite database and ORM framework are thread-safe, but connections and operations must be properly managed.
