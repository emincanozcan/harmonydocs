# @performance/hp-arkui-use-word-break-to-replace-zero-width-space

Use **word-break** to replace zero-width spaces (\\u200b).

You are advised to modify the code to comply with the ArkUI programming specifications.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/hp-arkui-use-word-break-to-replace-zero-width-space": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Component
export struct MyComponent {
  private diskName: string = '';

  build() {
    Text(this.diskName)
      .textAlign(TextAlign.Start)
      .wordBreak(WordBreak.BREAK\_ALL)
  }
}

#### Example of Incorrect Code

@Component
export struct MyComponent {
  private diskName: string = '';

  build() {
    Text(this.diskName.split("").join("\\u200B"))
      .textAlign(TextAlign.Start)
  }
}

#### Rule Set

plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
