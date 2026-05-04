# @typescript-eslint/require-await

Disallow async functions which do not return promises and have no **await** expression.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/require-await": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

async function doSomething(): Promise<void> {
  return Promise.resolve();
}

export async function foo() {
  await doSomething();
}

export function baz() {
  doSomething().catch(() => {
    console.info('error');
  });
}

#### Example of Incorrect Code

async function doSomething(): Promise<void> {
  return Promise.resolve();
}

export async function foo() {
  doSomething();
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
