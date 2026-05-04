# If most background tasks (computing, tracking, and storage) in ArkTS use asynchronous concurrency mode, will the main thread become slower and finally cause frame freezing and frame loss?

If I/O operations are not involved, asynchronous tasks of ArkTS APIs are triggered during the main thread's micro task execution phase and still occupy the main thread. You are advised to use TaskPool to distribute tasks to the background task pool for execution.
