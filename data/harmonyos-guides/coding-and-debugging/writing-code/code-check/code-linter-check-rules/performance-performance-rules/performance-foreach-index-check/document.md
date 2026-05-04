# @performance/foreach-index-check

For a sound rendering performance, avoid using the index as the return value or part of the return value for the **keyGenerator** parameter of **ForEach**.

In [scenarios where frame loss occurs during scrolling](../../../../../../application-framework/arkui/ui-development-arkts-based-declarative-development-paradigm/ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md#reduced-rendering-performance), modify the code according to this rule.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/foreach-index-check": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Entry
@Component
struct ForeachTest {
  private data: string\[\] = \['one', 'two', 'three'\];
  build() {
    RelativeContainer() {
      List() {
        ForEach(this.data, (item: string, index: number) => {
          ListItem() {
            Text(item);
          }
        }, (item: string, index: number) => item)
      }
      .width('100%')
      .height('100%')
    }
    .height('100%')
    .width('100%')
  }
}

#### Example of Incorrect Code

@Entry
@Component
struct ForeachTest {
  private data: string\[\] = \['one', 'two', 'three'\];
  build() {
    RelativeContainer() {
      List() {
        // warning line
        ForEach(this.data, (item: string, index: number) => {
          ListItem() {
            Text(item);
          }
        }, (item: string, index: number) => item + index)
      }
      .width('100%')
      .height('100%')
    }
    .height('100%')
    .width('100%')
  }
}

#### Rule Set

plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
