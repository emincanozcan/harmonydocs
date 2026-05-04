# Is it possible for developers to manage the number of threads?

You can manage the number of threads on the native side, but not the ArkTS side.

Maximum number of threads:

-   TaskPool: The maximum number of threads is an important configuration parameter. TaskPool adjusts the number of threads properly based on system resources, task types, performance requirements, and task load, without exceeding the predefined maximum limit.
-   Worker: Developers are responsible for controlling the quantity and lifecycle of worker threads, with a maximum of 64 threads allowed. An exception is thrown when the maximum number is exceeded.
-   The number of threads created in C++ is not limited.
