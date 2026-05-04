# @performance/no-high-loaded-frame-rate-range

Disallow locking the frame rate at the maximum for operations.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/no-high-loaded-frame-rate-range": "warn",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import { displaySync } from '@kit.ArkGraphics2D';
let sync = displaySync.create();
sync.setExpectedFrameRateRange({
  expected: 60,
  min: 45,
  max: 60,
});

#### Example of Incorrect Code

import { displaySync } from '@kit.ArkGraphics2D';
let sync = displaySync.create();
sync.setExpectedFrameRateRange({
  expected: 120,
  min: 120,
  max: 120,
});

#### Rule Set

plugin:@performance/all
plugin:@performance/recommended

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
