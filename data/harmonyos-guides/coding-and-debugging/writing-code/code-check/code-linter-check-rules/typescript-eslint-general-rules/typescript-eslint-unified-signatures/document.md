# @typescript-eslint/unified-signatures

Disallow two overloads that could be unified into one with a union parameter (|), an optional parameter (?), or a rest parameter (...).

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/unified-signatures": "error"
  }
}

#### Options

For details, see [@typescript-eslint/unified-signatures](https://typescript-eslint.nodejs.cn/rules/unified-signatures/#options).

#### Example of Correct Code

export declare function x(a: number | string): void;
export declare function y(...a: readonly number\[\]): void;

#### Example of Incorrect Code

export declare function x(a: number): void;
export declare function x(a: string): void;

export declare function y(): void;
export declare function y(...a: readonly number\[\]): void;

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
