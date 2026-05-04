# @previewer/no-page-method-on-preview-component

Disallow page methods such as **onPageShow**, **onPageHide**, and **onBackPress** on components other than @Entry decorated components.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@previewer/no-page-method-on-preview-component": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';
  onPageShow(): void {}
  onPageHide(): void {}
  onBackPress(): void {}
  build() {
    Row() {
      Column() {
        Text(this.message)
      }
    }
  }
}

#### Example of Incorrect Code

@Preview
@Component
struct Index {
  @State message: string = 'Hello World';
  onPageShow(): void {}
  onPageHide(): void {}
  onBackPress(): void {}
  build() {
    Column() {
      Text(this.message)
    }
  }
}

#### Rule Set

plugin:@previewer/recommended
plugin:@previewer/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
