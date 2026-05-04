# How do I perform instrumentation and replacement on asynchronous methods?

You can use the Aspect class to perform instrumentation or replacement on class methods. The [addBefore()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-util#addbefore11) method can insert a function before the original method of a specified class object is executed, and the [replace()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-util#replace11) method can replace the original method of a specified class with another function.

Refer to the code snippet below.

import { util } from '@kit.ArkTS';

class Test1 {
  static data: string = "initData";

  static async printData(arg: string) { // asynchronous method
    console.log("execute original printData");
    console.log("Test.data is" + Test1.data);
    console.log('arg', arg);
    return 0;
  }
}

// Pile insertion
util.Aspect.addBefore(Test1, "printData", true,
  (classObj: Object, arg: string): void => {
    console.log("execute before");
    Reflect.set(classObj, "data", "dataChangedByBefore");
    console.log("arg is " + arg);
  }
);

Test1.printData("m1").then((res) => {
  console.log("res = " + res.toString());
  console.log("Test.data = " + Test1.data);
});

class Test2 {
  static data: string = "initData";

  static async printData(arg: string) { // asynchronous method
    console.log("execute original printData");
    console.log("Test.data is" + Test2.data);
    console.log('arg', arg);
    return 0;
  }
}

// replace
util.Aspect.replace(Test2, "printData", true,
  // Replace with another asynchronous function
  async (classObj: Object, arg: string): Promise<number> => {
    console.log("execute instead");
    Reflect.set(classObj, "data", "dataChangedByInstead");
    console.log("arg is " + arg);
    return Promise.resolve(100);
  });

Test2.printData("m1").then((res) => {
  console.log("res = " + res.toString());
  console.log("Test.data = " + Test2.data);
});
