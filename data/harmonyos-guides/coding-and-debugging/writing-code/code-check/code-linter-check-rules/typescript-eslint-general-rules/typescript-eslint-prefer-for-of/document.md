# @typescript-eslint/prefer-for-of

Enforce the use of **for-of** loop over the standard **for** loop where possible.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/prefer-for-of": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

declare const array: string\[\];

for (const x of array) {
  console.log(x);
}

for (let i = 0; i < array.length; i++) {
  // i is used, so for-of could not be used.
  console.log(\`${i}-${array\[i\]}\`);
}

#### Example of Incorrect Code

declare const array: string\[\];

for (const x of array) {
  console.log(x);
}

for (let i = 0; i < array.length; i++) {
  console.log(array\[i\]);
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
