# Asynchronous Lock

To address data race issues in concurrent multithreading instances, ArkTS introduces asynchronous locks. These locks can be held by class objects. To simplify access across concurrent instances, the [AsyncLock object](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-arkts-utils-locks#asynclock) supports pass-by-reference across threads.

Given that ArkTS supports asynchronous operations, blocking locks are prone to deadlocks. Therefore, ArkTS only supports asynchronous locks (non-blocking locks). In addition, asynchronous locks can ensure the temporal consistency of asynchronous tasks within a single thread, preventing synchronization issues caused by uncertain task timing.

For more details about asynchronous lock APIs, see [ArkTSUtils.locks](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-arkts-utils-locks).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/yaKu2rasSJ25SABFadKv3Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061923Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7EF5D8E47023D6732412B66CF9B6042E57849B6FE66E9EABA83D26C7DAF406BE)

Methods using asynchronous locks must be marked as **async**, and the caller must use the **await** keyword to ensure correct timing.

#### Usage Example

To prevent data races when modifying shared variables across threads with [@Sendable objects](../overview-of-sendable-objects/document.md), asynchronous locks can be used for data protection. The sample code is as follows:

import { ArkTSUtils, taskpool } from '@kit.ArkTS';

@Sendable
export class A {
  private count\_: number = 0;
  lock\_: ArkTSUtils.locks.AsyncLock = new ArkTSUtils.locks.AsyncLock();

  public getCount(): Promise<number> {
    // Add an asynchronous lock to protect the data.
    return this.lock\_.lockAsync(() => {
      return this.count\_;
    })
  }

  public async increaseCount() {
    // Add an asynchronous lock to protect the data.
    await this.lock\_.lockAsync(() => {
      this.count\_++;
    })
  }
}

@Concurrent
async function printCount(a: A) {
  a.increaseCount();
  console.info("InputModule: count is:" + await a.getCount());
}

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    RelativeContainer() {
      Text(this.message)
        .id('HelloWorld')
        .fontSize(50)
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '\_\_container\_\_', align: VerticalAlign.Center },
          middle: { anchor: '\_\_container\_\_', align: HorizontalAlign.Center }
        })
        .onClick(async () => {
          // Create the Sendable object a.
          let a: A = new A();
          // Pass object a to a child thread.
          await taskpool.execute(printCount, a);
        })
    }
    .height('100%')
    .width('100%')
  }
}
