# @typescript-eslint/no-misused-new

Enforce valid definition of **new** and **constructor**.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-misused-new": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export declare class C {
  public name: string;

  public constructor();
}

#### Example of Incorrect Code

export declare class C {
  // Should be defined as constructor(): C.
  public new(): C;
}

export interface I {
  // Should not be defined as constructor.
  constructor(): void;
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
