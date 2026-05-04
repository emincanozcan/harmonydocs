# How do I troubleshoot initialization errors at runtime caused by inter-module circular dependencies?

**Background**

Circular dependencies among modules may result in uninitialized variables in module dependencies during application runtime. The dependent **page.ets** file is executed prior to the **index.ets** file. However, the execution of the **page.ets** file depends on the foo symbol exported by the **index.ets** file. At this moment, the **index.ets** file is not executed, and the **foo** variable is not initialized. As a result, an exception occurs at runtime.

// index.ets
import { bar } from './page'

export function foo() {
  bar()
}

// page.ets
import { foo } from './index'

export function bar() {
  foo()
}
bar()

**Symptom**

A JS crash occurs at runtime. The error information "Error message: foo is not initialized" is recorded in the crash log.

**Solution**

Use Code Linter in DevEco Studio to identify circular dependencies in the code and remove them through code reconstructing. For details about the tool, see [Code Linter Check](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-code-linter). The procedure is as follows:

1.  Create the code-linter.json5 file in the root directory of your project. Add "@security/no-cycle": "error" to rules to configure the circular dependency check rule. For details, see [Configuring Code Check Rules](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-code-linter#section19310459444).
2.  In the project management window, right-click the root directory of the project and choose **Code Linter** > **Full Linter** to perform a full code check.
3.  Based on the check result, reconstruct the code that involves circular dependencies.
