# @typescript-eslint/no-unnecessary-boolean-literal-compare

Disallow unnecessary equality comparisons against boolean literals.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unnecessary-boolean-literal-compare": "error"
  }
}

#### Options

For details, see [@typescript-eslint/no-unnecessary-boolean-literal-compare](https://typescript-eslint.io/rules/no-unnecessary-boolean-literal-compare/#options).

#### Example of Correct Code

declare const someCondition: boolean;
if (someCondition) {
}

declare const someObjectBoolean: boolean | Record<string, object>;
if (someObjectBoolean === true) {
}

declare const someStringBoolean: boolean | string;
if (someStringBoolean === true) {
}

#### Example of Incorrect Code

declare const someCondition: boolean;
// Comparing boolean values to boolean literals is not allowed. Use someCondition instead.
if (someCondition === true) {
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
