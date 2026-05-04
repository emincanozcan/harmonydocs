# @typescript-eslint/no-unnecessary-condition

Disallow conditionals where the type is always truthy or always falsy.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unnecessary-condition": "error"
  }
}

#### Options

For details, see [@typescript-eslint/no-unnecessary-condition](https://typescript-eslint.io/rules/no-unnecessary-condition/#options).

#### Example of Correct Code

const index = 0;
export function head(items: readonly string\[\]): string {
  // Necessary, since items.length might be 0
  if (items.length) {
    return items\[index\].toUpperCase();
  } else {
    return '';
  }
}

export function foo(arg: string): void {
  // Necessary, since foo might be ''.
  if (arg) {
  }
}

export function bar(arg?: string | null) {
  // Necessary, since arg might be nullish
  return arg?.length;
}

#### Example of Incorrect Code

const index = 0;
export function head(items: readonly string\[\]) {
  // items can never be nullable, so this is unnecessary
  if (items) {
    return items\[index\].toUpperCase();
  } else {
    return '';
  }
}

export function foo(arg: 'bar' | 'baz') {
  // arg is never nullable or empty string, so this is unnecessary
  if (arg) {
  }
}

export function bar(arg: string) {
  // arg can never be nullish, so ?. is unnecessary
  return arg?.length;
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
