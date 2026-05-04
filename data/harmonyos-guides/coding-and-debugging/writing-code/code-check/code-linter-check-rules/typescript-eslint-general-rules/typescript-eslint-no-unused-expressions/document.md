# @typescript-eslint/no-unused-expressions

Disallow unused expressions.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unused-expressions": "error"
  }
}

#### Options

For details, see [@typescript-eslint/no-unused-expressions](https://typescript-eslint.io/rules/no-unused-expressions#options).

#### Example of Correct Code

export const v1 = Number.MAX\_VALUE;

if ('hello'.length === v1) {
  console.info('hello');
}

{
  const v2 = '0';
  console.info(v2);
}

#### Example of Incorrect Code

Number.MAX\_VALUE;

if ('0') '0';

{'0';}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
