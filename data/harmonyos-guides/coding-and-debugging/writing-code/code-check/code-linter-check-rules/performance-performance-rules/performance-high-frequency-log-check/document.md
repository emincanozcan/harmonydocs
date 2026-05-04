# @performance/high-frequency-log-check

Avoid using HiLog in frequent functions.

Frequent functions include the following: **onTouch**, **onItemDragMove**, **onDragMove**, **onMouse**, **onVisibleAreaChange**, **onAreaChange**, **onScroll** (deprecated), and **onWillScroll**.

In scenarios where functions are time-consuming, modify the code according to this rule whenever possible.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/high-frequency-log-check": "warn",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

// Test.ets
@Entry
@Component
struct Index {
  build() {
    Column() {
      Scroll()
        .onWillScroll(() => {
          const TAG = 'onWillScroll';
        })
    }
  }
}

#### Example of Incorrect Code

// Test.ets
import hilog from '@ohos.hilog';

@Entry
@Component
struct Index {
  build() {
    Column() {
      Scroll()
        .onWillScroll(() => {
          // Avoid printing logs
          hilog.info(1001, 'Index', 'onWillScroll');
        })
    }
  }
}

#### Rule Set

plugin:@performance/recommended
plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
