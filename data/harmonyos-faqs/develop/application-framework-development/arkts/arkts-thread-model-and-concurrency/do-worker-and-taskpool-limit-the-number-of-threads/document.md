# Do Worker and TaskPool limit the number of threads?

TaskPool dynamically adjusts the number of threads and does not support manual configuration. You only need to add tasks to the pool and make sure high-priority tasks are executed first.

Up to 64 worker threads can be created. If the number of worker threads exceeds the upper limit, the creation fails.

TaskPool and Worker are independent of each other. Therefore, TaskPool remains unaffected when the number of worker threads reaches the upper limit, and dynamically adjusts the number of threads based on hardware conditions and task loads.

**Reference**

[Comparison Between TaskPool and Worker](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/taskpool-vs-worker)
