# @typescript-eslint/type-annotation-spacing

Enforce a consistent spacing pattern around type annotations.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/type-annotation-spacing": "error"
  }
}

#### Options

This rule supports the following options:

type Options = {
  before: boolean;
  after: boolean;
  overrides: {
    colon: {
      before: boolean;
      after: boolean;
    };
    arrow: {
      before: boolean;
      after: boolean;
    };
    variable: {
      before: boolean;
      after: boolean;
    };
    parameter: {
      before: boolean;
      after: boolean;
    };
    property: {
      before: boolean;
      after: boolean;
    };
    returnType: {
      before: boolean;
      after: boolean;
    };
  }
}

-   **before**/**after**: Boolean type. The value can be **true** or **false**. **true** indicates that a space is required before or after the colon (:) or arrow (=>) in a type annotation; **false** indicates that a space is prohibited before or after the colon (:) or arrow (=>) in a type annotation.
-   **overrides**: An object that allows differentiated configuration for specific syntactic contexts. Supported properties:
    -   **colon**: An object that customizes spacing around the colon (:) in type annotations. Supported properties:
        -   **before**: Boolean type. The value can be **true** or **false** (default). **false** indicates that a space is not required before the colon (:); **true** indicates that a space is required before the colon (:).
        -   **after**: Boolean type. The value can be **true** or **false** (default). **false** indicates that a space is not required after the colon (:); **true** indicates that a space is required after the colon (:).
    -   **arrow**: An object that customizes spacing around the arrow (=>) in type annotations. Supported properties:
        -   **before**: Boolean type. The value can be **true** (default) or **false**. **true** indicates that a space is required before the arrow (=>); **false** indicates that a space is not required before the arrow (=>).
        -   **after**: Boolean type. The value can be **true** (default) or **false**. **true** indicates that a space is required after the arrow (=>); **false** indicates that a space is not required after the arrow (=>).
    -   **variable**: An object that customizes spacing around the colon (:) for type annotations in variable declarations. Supported properties:
        -   **before**/**after**: Boolean type. The value **true** indicates that a space is required before or after the colon (:) in type annotations.
    -   **parameter**: An object that customizes spacing around the colon (:) for type annotations in parameter declarations. Supported properties:
        -   **before**/**after**: Boolean type. The value **true** indicates that a space is required before or after the colon (:) in type annotations.
    -   **property**: An object that customizes spacing around the colon (:) for type annotations in class/API member declarations. Supported properties:
        -   **before**/**after**: Boolean type. The value **true** indicates that a space is required before or after the colon (:) in type annotations.
    -   **returnType**: An object that customizes spacing around the colon (:) for type annotations in function return type declarations. Supported properties:
        -   **before**/**after**: Boolean type. The value **true** indicates that a space is required before or after the colon (:) in type annotations.

Example:

"@typescript-eslint/type-annotation-spacing": \[
  "error",
  {
    "before": true,
    "after": true,
    "overrides": {
      "colon": {
        "before": false,
        "after": true
      },
      "arrow": {
        "before": true,
        "after": true
      },
      "variable": {
        "before": true,
        "after": false
      },
      "parameter": {
        "before": false,
        "after": true
      },
      "property": {
        "before": true,
        "after": false
      },
      "returnType": {
        "before": true,
        "after": false
      }
    }
  }
\]

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/sLgRKxhHSPSDJtoLBhq-rw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062143Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DA2A1757A554BAEC8224F53D254914CD1D795F122B1529A62AF3ADC8C9FCB23A)

Configuration options follow a priority order: settings under **overrides** take precedence over those outside of **overrides**. Specifically, the priority hierarchy is: **overrides.variable**/**overrides.parameter**/**overrides.property**/**overrides.returnType** > **overrides.colon**/**overrides.arrow** > **before**/**after**.

#### Example of Correct Code

// By default, there should be no space before the colon (:) and one space after the colon (:).
export const foo1: string = 'bar';

export declare function foo2(): string;

export class Foo3 {
  public name: string = 'hello';
}
// By default, there should be spaces before and after the arrow.
export declare type Foo4 = () => void;

#### Example of Incorrect Code

// By default, there should be no space before the colon (:) and one space after the colon (:).
export const foo1 :string = 'bar';

export declare function foo2() :string;

export class Foo3 {
  public name :string = 'hello';
}
// By default, there should be spaces before and after the arrow.
export declare type Foo4 = ()=>void;

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
