# @typescript-eslint/promise-function-async

Require any function or method that returns a Promise to be marked async.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/promise-function-async": "error"
  }
}

#### Options

For details, see [@typescript-eslint/promise-function-async](https://typescript-eslint.nodejs.cn/rules/promise-function-async/#options).

#### Example of Correct Code

export const arrowFunctionReturnsPromise = async () => Promise.resolve('value');

export async function functionReturnsPromise() {
  return Promise.resolve('value');
}

// An explicit return type that is not Promise means this function cannot be made async, so it is ignored by the rule
export function functionReturnsUnionWithPromiseExplicitly(
  p: boolean
): string | Promise<string> {
  return p ? 'value' : Promise.resolve('value');
}

export async function functionReturnsUnionWithPromiseImplicitly(p: boolean) {
  return p ? 'value' : Promise.resolve('value');
}

#### Example of Incorrect Code

export const arrowFunctionReturnsPromise = () => Promise.resolve('value');

export function functionReturnsPromise() {
  return Promise.resolve('value');
}

export function functionReturnsUnionWithPromiseImplicitly(p: boolean) {
  return p ? 'value' : Promise.resolve('value');
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
