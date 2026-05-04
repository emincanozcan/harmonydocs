# How do I use TaskPool to call object member functions in a subthread?

Make the object sendable before using the methods of the object. Refer to the code snippet below.

// TestClass.ets
@Sendable
export class TestClass {
  value: number = 888;

  GetValue(): number {
    return this.value;
  }

  Print(): void {
    console.info('value:' + this.value);
  }
}

// xxx.ets:
import { taskpool } from '@kit.ArkTS';
import { TestClass } from './TestClass'; // Return static handle

// Step 1: Define concurrent functions and internally call synchronization methods
@Concurrent
function func(num: number): number {
  // Call synchronous wait call implemented in static class objects
  let testClass = new TestClass();
  let sum = testClass.GetValue() + num;
  return sum;
}

// Step 2: Create a task and execute it
function asyncGet(): void {
  // Create a task and pass it in the function func
  let task: taskpool.Task = new taskpool.Task(func, 1);
  // Execute task tasks and operate on the synchronized logic results
  taskpool.execute(task).then((result: object) => {
    console.info('testTag result:' + result);
  });
}

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            // Step 3: Perform concurrent operations
            asyncGet();
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}
