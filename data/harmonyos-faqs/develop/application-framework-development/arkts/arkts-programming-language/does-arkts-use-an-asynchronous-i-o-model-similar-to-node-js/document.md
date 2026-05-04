# Does ArkTS use an asynchronous I/O model similar to Node.js?

Node.js uses the event loop system to process asynchronous operations and supports callback functions and promises. Similarly, ArkTS uses a coroutine-based asynchronous I/O mechanism, in which I/O events are distributed to I/O threads without blocking JS threads. Asynchronous operations can be processed using callback functions or Promise/async/await paradigm.
