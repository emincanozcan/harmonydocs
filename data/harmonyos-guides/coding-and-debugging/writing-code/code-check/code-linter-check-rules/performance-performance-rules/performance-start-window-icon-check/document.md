# @performance/start-window-icon-check

Disallow startup icons larger than 256 \* 256.

In [scenarios where cold start response time needs to be optimized](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-application-cold-start-optimization#section5953164714132), modify the code according to this rule.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/start-window-icon-check": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

1\. **startWindowIcon** is configured in the ability corresponding to **mainElement** in **entry/src/main/module.json5**.

2\. The resolution of the image file in the **entry/src/main/resources/base/media** directory is less than or equal to 256 \* 256.

#### Example of Incorrect Code

1\. **startWindowIcon** is configured in the ability corresponding to **mainElement** in **entry/src/main/module.json5**.

2\. The resolution of the image file in the **entry/src/main/resources/base/media** directory is greater than 256 \* 256.

#### Rule Set

plugin:@performance/recommended
plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
