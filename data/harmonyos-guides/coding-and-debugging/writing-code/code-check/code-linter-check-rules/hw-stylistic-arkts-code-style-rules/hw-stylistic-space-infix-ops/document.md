# @hw-stylistic/space-infix-ops

Enforce spacing around operators. This rule only checks .ets files.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@hw-stylistic/space-infix-ops": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export function test(size: number) {
  for (let i = 0; i < size; i++) {
    console.info(\`${i}\`);
  }
}

export function test1(a: boolean, b: boolean, c: boolean) {
  return a || (b && c);
}

#### Example of Incorrect Code

export function test(size: number) {
  // Operator '=' must be spaced.
  // Operator '<' must be spaced.
  for (let i=0; i<size; i++) {
    console.info(\`${i}\`);
  }
}

export function test1(a: boolean, b: boolean, c: boolean) {
  // Operator '||' must be spaced.
  // Operator '&&' must be spaced.
  return a||b&&c;
}

#### Rule Set

"plugin:@hw-stylistic/recommended"
"plugin:@hw-stylistic/all"

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
