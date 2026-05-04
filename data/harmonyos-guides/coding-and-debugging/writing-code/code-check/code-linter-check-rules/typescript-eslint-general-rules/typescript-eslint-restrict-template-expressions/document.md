# @typescript-eslint/restrict-template-expressions

Enforce template literal expressions to be of string type.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/restrict-template-expressions": "error"
  }
}

#### Options

For details, see [@typescript-eslint/restrict-template-expressions](https://typescript-eslint.nodejs.cn/rules/restrict-template-expressions/#options).

#### Example of Correct Code

const arg: string | undefined = 'foo';
export const msg1 = \`arg = ${arg}\`;
export const msg2 = \`arg = ${arg || 'default'}\`;

#### Example of Incorrect Code

const arg1 = \['1', '2'\];
export const msg1 = \`arg1 = ${arg1}\`;

interface GeneratedObjectLiteralInterface {
  name: string;
}

const arg2: GeneratedObjectLiteralInterface = { name: 'Foo' };
export const msg2 = \`arg2 = ${arg2 || null}\`;

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
