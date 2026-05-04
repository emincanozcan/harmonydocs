# @performance/hp-arkui-no-high-freq-log (Deprecated)

Comment out or delete the log printing code in the officially released version. This rule is deprecated since 5.0.3.403.

#### Example of Correct Code

import hilog from '@ohos.hilog';
@Entry
@Component
struct MyComponent{
  build() {
    Column() {
      Scroll()
        .onScroll(() => {
          // Correct
          //hilog.info(1001, 'Index', 'onScroll')
          // do something
        })
    }
  }
}

#### Example of Incorrect Code

import hilog from '@ohos.hilog';
@Entry
@Component
struct MyComponent{
  build() {
    Column() {
      Scroll()
        .onScroll(() => {
          // Avoid printing logs in frequent operations.
          hilog.info(1001, 'Index', 'onScroll')
          // do something
        })
    }
  }
}

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
