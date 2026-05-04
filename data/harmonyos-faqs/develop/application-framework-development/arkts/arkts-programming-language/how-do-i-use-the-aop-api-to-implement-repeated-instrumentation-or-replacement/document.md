# How do I use the AOP API to implement repeated instrumentation or replacement?

The AOP API supports repeated instrumentation or replacement of methods.

The following uses **addBefore** as an example. During repeated instrumentation, the code segment instrumented later is preferentially executed.

import { util } from '@kit.ArkTS';

class Test {
  static data: string = "initData";

  static printData(): void {
    console.log("execute original printData");
  }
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
            Test.printData();
            util.Aspect.addBefore(Test, "printData", true, (classObj: Test) => {
              console.log("execute before 1");
            });
            Test.printData();
            util.Aspect.addBefore(Test, "printData", true, (classObj: Test) => {
              console.log("execute before 2");
            });
            util.Aspect.addBefore(Test, "printData", true, (classObj: Test) => {
              console.log("execute before 3");
            });
            Test.printData();
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}
