# Why does performance degrade when LocalStorage frequently reads and writes complex objects?

The read and write operations of LocalStorage are synchronous, which means that the program blocks and waits for the operation to complete before continuing to execute subsequent code. Due to the synchronous blocking feature, frequent operations will cause the main thread to freeze, especially when complex objects need to be serialized or deserialized. Therefore, frequent modification of complex objects is not recommended.
