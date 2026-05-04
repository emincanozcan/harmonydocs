# @typescript-eslint/ban-tslint-comment

Disallow comments in // tslint:<rule-flag> format.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/ban-tslint-comment": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

// This is a comment that just happens to mention tslint
/\* This is a multiline comment that just happens to mention tslint \*/
console.log('hello'); // This is a comment that just happens to mention tslint

#### Example of Incorrect Code

/\* tslint:disable \*/
/\* tslint:enable \*/
/\* tslint:disable:rule1 rule2 rule3... \*/
/\* tslint:enable:rule1 rule2 rule3... \*/
// tslint:disable-next-line
console.log('hello'); // tslint:disable-line
// tslint:disable-next-line:rule1 rule2 rule3...

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
