# What are the process resource usage specifications during application running?

The memory resource quota is 2 GB. When the memory usage exceeds 2 GB for one consecutive minute, an alarm is generated in the foreground and the process is ended in the background.

CPU: It is the core component of a computer system, responsible for executing instructions and processing data.

-   If the average single-core usage is higher than 10% within 10 minutes, the process is ended.
-   If the average single-core usage is higher than 7.5% within 20 minutes, the process is ended.
-   If the average single-core usage is higher than 2.5% within 60 minutes, the process is ended.
-   If the average single-core usage is higher than 1.3% within 120 minutes, the process is ended.
    
    I/O: The resource quota is 1 GB. The quota is reset after process restart.
    

**Reference**

[Stage Model Development Overview](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/stage-model-development-overview)

[Background Tasks Kit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/background-tasks-api)
