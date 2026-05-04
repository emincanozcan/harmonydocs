# @typescript-eslint/no-unnecessary-type-constraint

Disallow unnecessary constraints on generic types.

Generic type parameters (<T>) may be "constrained" with an **extends** keyword. When no **extends** is provided, type parameters default a constraint to **unknown**. Therefore, **extends any** and **extends unknown** are unnecessary, as in **<T extends any>** and **<T extends unknown>**.

This rule applies only to .js and .ts files.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unnecessary-type-constraint": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export interface Foo<T> {
  foo: T;
}

export const bar = <T>(param: T): void => {
  console.info(\`${param as string}\`);
};

export function foo<T>(param: T): void {
  console.info(\`${param as string}\`);
}

#### Example of Incorrect Code

// extends any and extends unknown are unnecessary.
export interface Foo<T extends any> {
  foo: T;
}

export const bar = <T extends unknown>(param: T): void => {
  console.info(\`${param as string}\`);
};

export function foo<T extends any>(param: T): void {
  console.info(\`${param as string}\`);
}

#### Rule Set

plugin:@typescript-eslint/recommended
plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
