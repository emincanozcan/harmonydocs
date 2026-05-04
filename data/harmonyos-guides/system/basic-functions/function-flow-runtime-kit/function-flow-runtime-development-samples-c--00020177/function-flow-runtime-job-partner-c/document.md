# Function Flow Runtime Job Partner (C++)

#### Overview

Function flow runtime (FFRT) supports the Job Partner function starting from API version 20. In some services, a thread (for example, the UI rendering thread) may take a long time, and the multi-core capability of the CPU cannot be fully utilized. In this case, you can split the large task of the original thread into multiple small tasks and assign them to other threads for execution. However, two problems may occur in practice:

-   Problem 1: Some segments of small tasks must be executed on a specified thread due to certain reasons (for example, accessing variables in the JS virtual machine).
-   Problem 2: Small tasks may be split into multiple smaller segments (possibly due to problem 1 or other reasons). The execution time of each segment may only be at the microsecond level, while the overhead of waking up a single thread is several tens of microseconds, making it difficult to obtain concurrency benefits.

To solve the preceding problems, the job partner concurrency paradigm is introduced.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/BpGxgyWJQIecs9SUblETgw/en-us_image_0000002568684817.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062022Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A7C29D68A660D585CE924532A617F130B3663466D7BAA78D688E6AD104B874A8)

In the job partner concurrency paradigm, the original thread is defined as the master thread, and partner threads can be dynamically managed. This paradigm addresses the aforementioned problems through the following two features:

-   Feature 1 (for problem 1): The partner thread can suspend the execution of the current task, send the task to the master thread for execution, and continue the execution of the original task on the partner thread after the master thread completes the task.
-   Feature 2 (for problem 2): Multiple small tasks can be dynamically combined into a larger FFRT task to average the scheduling overhead of a single small task.

#### Example: A Mall System

Nodes of a mall system can be created in parallel. Some code snippets created by a node must run in the JS thread, and other code snippets can run in any thread.

The original pseudocode is as follows:

namespace market\_system {
    // Create nodes in batches. The API is called on the JS thread.
    void create\_nodes(std::array<Node>& nodes)
    {
        for (int i = 0; i < nodes.size(); i++) {
            code1(); // Code snippet that can be executed on any thread.
            code2(); // Code snippet that must be executed on the JS thread.
            code3(); // Code snippet that can be executed on any thread.
        }
    }
};

The pseudocode after job partner parallelization is as follows:

#include <array>
#include <memory>
#include "ffrt/ffrt.h" // From the HarmonyOS third-party library "@ppd/ffrt"

namespace market\_system {
    // Create nodes in batches. The API is called on the JS thread.
    void create\_nodes(std::array<Node>& nodes)
    {
        constexpr uint64\_t stack\_size = 16 \* 1024;
        auto stack = std::make\_unique<std::array<char, stack\_size>\[\]>(nodes.size()); // Create a specified number (defined by job\_num) of execution stacks.
        auto partner = ffrt::job\_partner<>::get\_partner\_of\_this\_thread(); // Obtain the partner of the current JS thread.
        for (int i = 0; i < nodes.size(); i++) {
            partner->submit(\[&\] { // Submit the creation of each node to the partner.
                code1(); // Code snippet that can be executed on any thread.
                ffrt::job\_partner<>::submit\_to\_master(\[&\] { // Send the task that must be executed on the master thread to the main thread and wait synchronously.
                    code2(); // Code snippet that must be executed on the JS thread.
                });
                code3(); // Code snippet that can be executed on any thread.
            }, &stack\[i\], stack\_size);
        }
        partner->wait(); // Wait until all nodes are created.
    }
};

#### Available APIs

The key FFRT APIs involved in the preceding example are as follows:

| API | Description |
| :-- | :-- |
| [job\_partner](https://gitcode.com/openharmony/resourceschedule_ffrt/blob/master/docs/ffrt-api-guideline-cpp.md#job_partner) | Fine-grained job partner API. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/c0Vad7knRimzrG3gHIoa4Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062022Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7C8593F644A1B4E0DDFEC89D0C7F02DBD3FE1B5A0BBD368A941D8F8754E6D027)

-   For details about how to use FFRT C++ APIs, see [Using FFRT C++ APIs](../../function-flow-runtime-development/document.md#using-ffrt-c-api-1).
-   When using FFRT C or C++ APIs, you can use the FFRT C++ API third-party library to simplify header file inclusion, that is, use the #include "ffrt/ffrt.h" header file to include statements.

#### Constraints

-   The job partner concurrency paradigm applies to a large number of tasks that are fine-grained and do not block threads for an extended period.
-   If tasks are coarse-grained (for example, taking more than hundreds of microseconds), you are advised to use the more general task submission API of FFRT.
-   If tasks are not in large batches, using the job partner concurrency paradigm will not significantly reduce scheduling overhead.
