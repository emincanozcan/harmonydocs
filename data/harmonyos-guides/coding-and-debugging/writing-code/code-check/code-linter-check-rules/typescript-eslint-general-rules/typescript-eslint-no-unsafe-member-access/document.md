# @typescript-eslint/no-unsafe-member-access

Disallow member access on a value with type **any**.

This rule applies only to .js and .ts files.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unsafe-member-access": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

declare const properlyTyped: { prop: { a: string } };

export const v1 = properlyTyped.prop.a;

const key = 'a';
export const v2 = properlyTyped.prop\[key\];

const arr = \['1', '2', '3'\];
let idx = 1;
export const v3 = arr\[idx\];
export const v4 = arr\[idx++\];

#### Example of Incorrect Code

declare const properlyTyped: { prop: { a: any } };

export const v1 = properlyTyped.prop.a;

const key = 'a' as any;
export const v2 = properlyTyped.prop\[key\];

const arr = \['1', '2', '3'\];
let idx: any = 1;
export const v3 = arr\[idx\];
export const v4 = arr\[idx++\];

#### Rule Set

plugin:@typescript-eslint/recommended
plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
