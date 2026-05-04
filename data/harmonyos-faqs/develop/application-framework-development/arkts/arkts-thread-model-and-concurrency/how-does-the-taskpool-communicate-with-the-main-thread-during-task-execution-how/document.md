# How does the TaskPool communicate with the main thread during task execution? How do I implement simultaneous access to the same memory variable?

Tasks in the TaskPool can trigger the **onReceiveData** callback of the main thread through **sendData**. However, communication from the main thread to child threads is not supported yet.

Multiple threads can operate the same memory by using SharedArrayBuffer.
