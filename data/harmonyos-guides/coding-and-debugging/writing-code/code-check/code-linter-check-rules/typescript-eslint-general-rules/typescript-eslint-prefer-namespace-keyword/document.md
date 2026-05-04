# @typescript-eslint/prefer-namespace-keyword

Require using the **namespace** keyword over the **module** keyword to declare custom TypeScript modules.

This rule applies only to .js and .ts files.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/prefer-namespace-keyword": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export namespace Example {}

#### Example of Incorrect Code

export module Example {}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
