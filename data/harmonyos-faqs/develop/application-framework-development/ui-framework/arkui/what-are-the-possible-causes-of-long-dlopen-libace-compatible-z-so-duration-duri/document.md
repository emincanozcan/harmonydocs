# What are the possible causes of long dlopen:libace\_compatible.z.so duration during cold start of an application?

**libace\_compatible.z.so** is the core dynamic library of the ArkUI engine. It is abnormal if the loading of this .so file takes a long time.

In common scenarios, this issue occurs at a low probability. However, it may occur frequently when system resources are insufficient. The main causes are as follows: CPU resources are preempted (for example, the CPU is occupied by other high-priority processes in the system), lock conflicts occur (for example, resource competition exists between the loading module and other modules), and the system memory is insufficient (causing frequent page swapping during dynamic link library loading).
