# Will the main thread be blocked if await is used in the main thread of ArkTS?

await suspends the current asynchronous task and wakes up the task until the conditions are met, allowing the main thread to process other tasks.
