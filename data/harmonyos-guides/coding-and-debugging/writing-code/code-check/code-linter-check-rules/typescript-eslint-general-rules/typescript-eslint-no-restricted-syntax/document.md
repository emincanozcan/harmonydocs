# @typescript-eslint/no-restricted-syntax

Disallow specified (that is, user-defined) syntax.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
      "@typescript-eslint/no-restricted-syntax": \[
         "error",
         {
             "selector": "FunctionExpression",
             "message": "Function expressions are not allowed."
         },
         {
             "selector": "CallExpression\[callee.name='setTimeout'\]\[arguments.length!=2\]",
             "message": "setTimeout must always be invoked with two arguments."
         }
     \]
  }
}

#### Options

For details, see [@typescript-eslint/no-restricted-syntax](https://eslint.org/docs/latest/rules/no-restricted-syntax#options).

#### Example of Correct Code

/\* eslint no-restricted-syntax: \["error", "ClassDeclaration"\] \*/
export function doSomething() {
  console.info('doSomething');
}

#### Example of Incorrect Code

/\* eslint no-restricted-syntax: \["error", "ClassDeclaration"\] \*/
export class CC {
  public name: string;

  public constructor(name: string) {
    this.name = name;
  }
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
