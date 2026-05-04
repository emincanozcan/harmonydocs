# How do worker threads and TaskPool threads communicate with the host thread in ArkTS?

Worker can throw tasks to the parent thread through **PostMessage**. TaskPool can send messages to the parent thread through **sendData** to trigger tasks.

An example of a **PostMessage** call is as follows:

import { worker } from '@kit.ArkTS';

const workerInstance = new worker.ThreadWorker("entry/ets/workers/worker.ets");
let buffer = new ArrayBuffer(8);
workerInstance.postMessage(buffer, \[buffer\]);

An example of a **sendData** call is as follows:

import { taskpool } from '@kit.ArkTS';

@Concurrent
function ConcurrentFunc(num: number): number {
  let res: number = num \* 10;
  taskpool.Task.sendData(res);
  return num;
}

**Reference**

[postMessage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-worker#postmessage9) and [sendData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-taskpool#senddata11)
