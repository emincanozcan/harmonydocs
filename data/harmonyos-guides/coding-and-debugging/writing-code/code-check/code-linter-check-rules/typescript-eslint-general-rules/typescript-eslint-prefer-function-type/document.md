# @typescript-eslint/prefer-function-type

Enforce using function types instead of interfaces with call signatures.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/prefer-function-type": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export function foo(example: () => number): number {
  return example();
}

// returns the function itself, not the \`this\` argument.
export type ReturnsSelf = (arg: string) => ReturnsSelf;

export interface Foo {
  bar: string;
}

#### Example of Incorrect Code

interface GeneratedTypeLiteralInterface {
  (): number;
}

export function foo(example: GeneratedTypeLiteralInterface): number {
  return example();
}

export interface Foo {
  (bar: string): this;
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
