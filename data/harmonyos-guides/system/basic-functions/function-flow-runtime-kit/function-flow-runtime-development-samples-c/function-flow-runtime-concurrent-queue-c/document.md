# Function Flow Runtime Concurrent Queue (C)

#### Overview

The FFRT concurrent queue provides the capability of setting the priority and queue concurrency. Tasks in the queue can be executed on multiple threads at the same time, achieving better effects.

-   **Queue concurrency**: You can set the maximum concurrency of a queue to control the number of tasks that can be executed at the same time. This avoids system resource impact caused by excessive concurrent tasks, ensuring system stability and performance.
-   **Task priority**: You can set a priority for each task. Different tasks are scheduled and executed strictly based on the priority. Tasks with the same priority are executed in sequence. Tasks with higher priorities are executed prior to those with lower priorities to ensure that key tasks can be processed in a timely manner.

#### Example: Bank Service System

For example, each customer (common customer or VIP customer) submits a service request to the bank service system. The service request of the VIP customer can be processed first. The bank system has two windows for handling service requests submitted by customers.

You can use the FFRT paradigm to perform the following modeling:

-   **Queuing logic**: concurrent queue.
-   **Service window**: concurrency of the concurrent queue, which also equals the number of FFRT Worker threads.
-   **Customer level**: priority of concurrent queue tasks.

The implementation code is as follows:

#include <stdio.h>
#include <unistd.h>
#include "ffrt/ffrt.h" // From the HarmonyOS third-party library "@ppd/ffrt"

ffrt\_queue\_t create\_bank\_system(const char \*name, int concurrency)
{
    ffrt\_queue\_attr\_t queue\_attr;
    (void)ffrt\_queue\_attr\_init(&queue\_attr);
    ffrt\_queue\_attr\_set\_max\_concurrency(&queue\_attr, concurrency);

    // Create a concurrent queue.
    ffrt\_queue\_t queue = ffrt\_queue\_create(ffrt\_queue\_concurrent, name, &queue\_attr);

    // Destroy the queue attributes after the queue is created.
    ffrt\_queue\_attr\_destroy(&queue\_attr);
    if (!queue) {
        printf("create queue failed\\n");
        return NULL;
    }

    printf("create bank system successfully\\n");
    return queue;
}

void destroy\_bank\_system(ffrt\_queue\_t queue\_handle)
{
    ffrt\_queue\_destroy(queue\_handle);
    printf("destroy bank system successfully\\n");
}

void bank\_business(void \*arg)
{
    usleep(100 \* 1000);
    const char \*data = (const char \*)arg;
    printf("saving or withdraw for %s\\n", data);
}

// Encapsulate the operation of submitting a task to a queue into a function.
ffrt\_task\_handle\_t commit\_request(ffrt\_queue\_t bank, void (\*func)(void \*), const char \*name,
    ffrt\_queue\_priority\_t level, int delay)
{
    ffrt\_task\_attr\_t task\_attr;
    (void)ffrt\_task\_attr\_init(&task\_attr);
    ffrt\_task\_attr\_set\_name(&task\_attr, name);
    ffrt\_task\_attr\_set\_queue\_priority(&task\_attr, level);
    ffrt\_task\_attr\_set\_delay(&task\_attr, delay);

    return ffrt\_queue\_submit\_h\_f(bank, func, name, &task\_attr);
}

// Encapsulate the operation of canceling a task in a queue into a function.
int cancel\_request(ffrt\_task\_handle\_t request)
{
    return ffrt\_queue\_cancel(request);
}

// Encapsulate the operation of waiting for a task in a queue into a function.
void wait\_for\_request(ffrt\_task\_handle\_t task)
{
    ffrt\_queue\_wait(task);
}

int main()
{
    ffrt\_queue\_t bank = create\_bank\_system("Bank", 2);
    if (!bank) {
        printf("create bank system failed\\n");
        return -1;
    }

    ffrt\_task\_handle\_t task1 = commit\_request(bank, bank\_business, "customer1", ffrt\_queue\_priority\_low, 0);
    ffrt\_task\_handle\_t task2 = commit\_request(bank, bank\_business, "customer2", ffrt\_queue\_priority\_low, 0);
    // VIP customers have the priority to enjoy services.
    ffrt\_task\_handle\_t task3 = commit\_request(bank, bank\_business, "customer3 VIP", ffrt\_queue\_priority\_high, 0);
    ffrt\_task\_handle\_t task4 = commit\_request(bank, bank\_business, "customer4", ffrt\_queue\_priority\_low, 0);
    ffrt\_task\_handle\_t task5 = commit\_request(bank, bank\_business, "customer5", ffrt\_queue\_priority\_low, 0);

    // Cancel the service for customer 4.
    cancel\_request(task4);

    // Wait until all customer services are complete.
    wait\_for\_request(task5);
    destroy\_bank\_system(bank);

    ffrt\_task\_handle\_destroy(task1);
    ffrt\_task\_handle\_destroy(task2);
    ffrt\_task\_handle\_destroy(task3);
    ffrt\_task\_handle\_destroy(task4);
    ffrt\_task\_handle\_destroy(task5);
    return 0;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/jLPM1Ck7SQyekR0eOEsv_Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062022Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5AF5DB6E80A52568DFD42B97B7ACDA622437634E210B94AE9E5EAB44FC8B7B56)

The ffrt\_queue\_submit\_h\_f API can receive a naked function pointer task as a parameter. If there are pre-processing and post-processing operations on the task, refer to the [ffrt\_alloc\_auto\_managed\_function\_storage\_base](../../function-flow-runtime-c-apis/document.md#ffrt_alloc_auto_managed_function_storage_base) function to construct the task structure.

#### Available APIs

The main FFRT APIs involved in the preceding example are as follows:

| Name | Description |
| :-- | :-- |
| [ffrt\_queue\_create](../../function-flow-runtime-c-apis/document.md#ffrt_queue_t) | Creates a queue. |
| [ffrt\_queue\_destroy](../../function-flow-runtime-c-apis/document.md#ffrt_queue_t) | Destroys a queue. |
| [ffrt\_task\_attr\_set\_queue\_priority](../../function-flow-runtime-c-apis/document.md#ffrt_task_attr_t) | Sets the priority of a task in a queue. |
| [ffrt\_queue\_attr\_set\_max\_concurrency](../../function-flow-runtime-c-apis/document.md#ffrt_queue_attr_t) | Sets the concurrency of the concurrent queue. |
| [ffrt\_queue\_submit\_h\_f](../../function-flow-runtime-c-apis/document.md#ffrt_queue_t) | 
Submits a task to a queue.

**Note**: This API is supported since API version 20.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Dl8VlFLWRV6gZnjgp9QJRg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062022Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6B3B46E9435CDD799844178EEB97873F526F3C48BAE2E0FB96D9A899DE6C39A0)

-   For details about how to use FFRT C++ APIs, see [Using FFRT C++ APIs](../../function-flow-runtime-development/document.md#using-ffrt-c-api-1).
-   When using FFRT C or C++ APIs, you can use the FFRT C++ API third-party library to simplify header file inclusion, that is, use the #include "ffrt/ffrt.h" header file to include statements.

#### Constraints

1.  ffrt\_queue\_attr\_t must be initialized by calling ffrt\_queue\_attr\_init before the attribute is set or obtained. If ffrt\_queue\_attr\_t is no longer used, ffrt\_queue\_attr\_destroy needs to be explicitly called to release resources.
2.  ffrt\_queue\_t must explicitly call ffrt\_queue\_destroy to release resources before the process exits.
3.  It is recommended that the maximum concurrency of a concurrent queue be within a proper range. If the value is too large, it is meaningless to exceed the number of Worker threads. If the value is too small, the system resource utilization may be low.
