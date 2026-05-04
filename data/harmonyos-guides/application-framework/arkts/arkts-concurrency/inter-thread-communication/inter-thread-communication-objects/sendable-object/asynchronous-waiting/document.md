# Asynchronous Waiting

To address timing control issues in multithreaded tasks, ArkTS has introduced asynchronous waiting and notification capabilities. The [ConditionVariable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-arkts-utils-locks#conditionvariable18) object supports pass-by-reference across threads.

ArkTS, which supports asynchronous operations, now provides the capability for asynchronous tasks to wait and be awakened. When a wake-up notification is received or the waiting times out, the asynchronous task continues executing.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/WWlP7Z_2T5yxoq7gdQzSMQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061923Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4164B22E314EB1FE91D1CB6C9533D1AC070973BDE6F19F27276FE0AA1004A5C4)

Asynchronous methods must be marked as **async**, and the caller must use the **await** keyword to ensure correct timing.

#### Usage Example

The following example demonstrates how to control asynchronous task waiting and awakening using [Sendable](../overview-of-sendable-objects/document.md) objects across threads.

import { ArkTSUtils, taskpool } from '@kit.ArkTS';

@Concurrent
function notifyAll(conditionVariable: ArkTSUtils.locks.ConditionVariable) {
  console.info(\`TaskPool Thread notifyAll\`);
  conditionVariable.notifyAll();
}

@Concurrent
function notifyOne(conditionVariable: ArkTSUtils.locks.ConditionVariable) {
  console.info(\`TaskPool Thread notifyOne\`);
  conditionVariable.notifyOne();
}

@Concurrent
async function wait(conditionVariable: ArkTSUtils.locks.ConditionVariable) {
  conditionVariable.wait().then(() => {
    console.info(\`TaskPool Thread Wait: success\`);
  });
}

@Concurrent
async function waitFor(conditionVariable: ArkTSUtils.locks.ConditionVariable) {
  conditionVariable.waitFor(3000).then(() => {
    console.info(\`TaskPool Thread WaitFor: success\`);
  });
}

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column() {
        Button(this.message)
          .fontSize(25)
          .fontWeight(FontWeight.Bold)
          .onClick(async () => {
            // Create a conditionVariable object.
            const conditionVariable: ArkTSUtils.locks.ConditionVariable = new ArkTSUtils.locks.ConditionVariable();
            // Pass the conditionVariable object to the wait thread.
            await taskpool.execute(wait, conditionVariable);
            // Pass the conditionVariable object to the notifyAll thread to wake up the wait thread. The log information "TaskPool Thread Wait: success" is displayed.
            await taskpool.execute(notifyAll, conditionVariable);
            // Pass the conditionVariable object to the waitFor thread.
            await taskpool.execute(waitFor, conditionVariable);
            // Pass the conditionVariable object to the notifyOne thread to wake up the waitFor thread. The log information "TaskPool Thread WaitFor: success" is displayed.
            await taskpool.execute(notifyOne, conditionVariable);

            // Create a conditionVariable object with a name.
            const conditionVariableRequest: ArkTSUtils.locks.ConditionVariable =
              ArkTSUtils.locks.ConditionVariable.request('Request1');
            // Pass the conditionVariableRequest object to the wait thread.
            await taskpool.execute(wait, conditionVariableRequest);
            // Pass the conditionVariableRequest object to the notifyAll thread to wake up the wait thread. The log information "TaskPool Thread Wait: success" is displayed.
            await taskpool.execute(notifyAll, conditionVariableRequest);
            // Pass the conditionVariableRequest object to the waitFor thread.
            await taskpool.execute(waitFor, conditionVariableRequest);
            // Pass the conditionVariableRequest object to the notifyOne thread to wake up the waitFor thread. The log information "TaskPool Thread WaitFor: success" is displayed.
            await taskpool.execute(notifyOne, conditionVariableRequest);
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}
