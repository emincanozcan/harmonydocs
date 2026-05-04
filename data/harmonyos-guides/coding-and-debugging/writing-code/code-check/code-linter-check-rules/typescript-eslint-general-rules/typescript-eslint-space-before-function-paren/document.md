# @typescript-eslint/space-before-function-paren

Enforce consistent spacing before a function name and opening parenthesis.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/XyA3gidsTwSqxi4peQlEFQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062143Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BB290B32EE571465DCE08492BE9B1297BE906F237E00C883FDFFF35C2B34EB0)

-   By default, this rule requires a space between a function name and opening parenthesis. For any adjustments, see [Options](#section182418564158).
-   This rule is recommended for checking .ts files. To check .ets files, consider using [@hw-stylistic/space-before-function-paren](../../hw-stylistic-arkts-code-style-rules/hw-stylistic-space-before-function-paren/document.md).

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/space-before-function-paren": "error"
  }
}

#### Options

For details, see [@typescript-eslint/space-before-function-paren](https://eslint.nodejs.cn/docs/rules/space-before-function-paren#选项).

#### Example of Correct Code

// By default, a space is required between foo and (.
export function foo () {
  // ...
}

#### Example of Incorrect Code

// By default, a space is required between foo and (.
export function foo() {
  // ...
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
