# @typescript-eslint/no-unnecessary-qualifier

Disallow unnecessary namespace qualifiers.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unnecessary-qualifier": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export enum A {
  b = 'x',
  c = b
}

export namespace B {
  export type C = number;
  export const x: C = 3;
}

#### Example of Incorrect Code

export enum A {
  b = 'x',
  c = A.b
}

export namespace B {
  export type C = number;
  export const x: B.C = 3;
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
