# @typescript-eslint/init-declarations

Require or disallow initialization in variable declarations.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/init-declarations": "error"
  }
}

#### Options

For details, see [@typescript-eslint/init-declarations](https://eslint.org/docs/latest/rules/init-declarations#options).

#### Example of Correct Code

// By default, the variable must be initialized at the time of declaration.
export function foo() {
  console.info('hello');
}

export let bar = 1;
export let qux = 3;

#### Example of Incorrect Code

// By default, the variable must be initialized at the time of declaration.
export function foo() {
  console.info('hello');
}

export let bar: string;
export let qux: number;

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
