# Function Flow Runtime Concurrent Queue (C++)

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

#include <iostream>
#include <unistd.h>
#include "ffrt/ffrt.h" // From the HarmonyOS third-party library "@ppd/ffrt"

class BankQueueSystem {
private:
    std::unique\_ptr<ffrt::queue> queue\_;

public:
    BankQueueSystem(const char \*name, int concurrency)
    {
        queue\_ = std::make\_unique<ffrt::queue>(
            ffrt::queue\_concurrent, name, ffrt::queue\_attr().max\_concurrency(concurrency));
        std::cout << "bank system has been initialized" << std::endl;
    }

    ~BankQueueSystem()
    {
        queue\_ = nullptr;
        std::cout << "bank system has been destroyed" << std::endl;
    }

    // Start to queue, that is, submit queue tasks.
    ffrt::task\_handle Enter(const std::function<void()>& func, const char \*name, ffrt\_queue\_priority\_t level, int delay)
    {
        return queue\_->submit\_h(func, ffrt::task\_attr().name(name).priority(level).delay(delay));
    }

    // Exit the queue, that is, cancel queue tasks.
    int Exit(const ffrt::task\_handle &t)
    {
        return queue\_->cancel(t);
    }

    // Wait for tasks in the queue.
    void Wait(const ffrt::task\_handle& handle)
    {
        queue\_->wait(handle);
    }
};

void BankBusiness()
{
    usleep(100 \* 1000);
    std::cout << "saving or withdraw ordinary customer" << std::endl;
}

void BankBusinessVIP()
{
    usleep(100 \* 1000);
    std::cout << "saving or withdraw VIP" << std::endl;
}

int main()
{
    BankQueueSystem bankQueue("Bank", 2);

    auto task1 = bankQueue.Enter(BankBusiness, "customer1", ffrt\_queue\_priority\_low, 0);
    auto task2 = bankQueue.Enter(BankBusiness, "customer2", ffrt\_queue\_priority\_low, 0);
    // VIP customers have the priority to enjoy services.
    auto task3 = bankQueue.Enter(BankBusinessVIP, "customer3 vip", ffrt\_queue\_priority\_high, 0);
    auto task4 = bankQueue.Enter(BankBusiness, "customer4", ffrt\_queue\_priority\_low, 0);
    auto task5 = bankQueue.Enter(BankBusiness, "customer5", ffrt\_queue\_priority\_low, 0);

    // Cancel the service for customer 4.
    bankQueue.Exit(task4);

    // Wait until all customer services are complete.
    bankQueue.Wait(task5);
    return 0;
}

#### Available APIs

The main FFRT APIs involved in the preceding example are as follows:

| Name | Description |
| :-- | :-- |
| class [task\_attr](https://gitcode.com/openharmony/resourceschedule_ffrt/blob/master/docs/ffrt-api-guideline-cpp.md#task_attr) | Task attribute class. |
| class [queue\_attr](https://gitcode.com/openharmony/resourceschedule_ffrt/blob/master/docs/ffrt-api-guideline-cpp.md#queue_attr) | Queue attribute class. |
| class [queue](https://gitcode.com/openharmony/resourceschedule_ffrt/blob/master/docs/ffrt-api-guideline-cpp.md#queue) | Queue class. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/g_4iZVJuRAq0C1YiMggLZA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062022Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=94C2043010BCADFDCB6E837558A1440648E367E9ECC3200240599550D0D9D1B5)

-   For details about how to use FFRT C++ APIs, see [Using FFRT C++ APIs](../../function-flow-runtime-development/document.md#using-ffrt-c-api-1).
-   When using FFRT C or C++ APIs, you can use the FFRT C++ API third-party library to simplify the header file inclusion, that is, use the #include "ffrt/ffrt.h" header file to include statements.

#### Constraints

It is recommended that the maximum concurrency of a concurrent queue be within a proper range. If the value is too large, it is meaningless to exceed the number of Worker threads. If the value is too small, the system resource utilization may be low.
