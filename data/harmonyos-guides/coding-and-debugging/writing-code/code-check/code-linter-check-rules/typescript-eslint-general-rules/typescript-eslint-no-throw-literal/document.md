# @typescript-eslint/no-throw-literal

Disallow throwing literals as exceptions.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-throw-literal": "error"
  }
}

#### Options

For details, see [@typescript-eslint/no-throw-literal](https://eslint.org/docs/latest/rules/no-throw-literal#options).

#### Example of Correct Code

// Throw an Error object.
throw new Error();

const e = new Error('error');
throw e;

const err1 = new Error();
throw err1;

function err2() {
  return new Error();
}
throw err2();

class CustomError extends Error {
  // ...
}
throw new CustomError();

#### Example of Incorrect Code

throw 'error';

throw 0;

throw undefined;

throw null;

const err1 = new Error();
throw 'an ' + err1;

const err2 = new Error();
throw \`${err2}\`;

const err3 = '';
throw err3;

function err() {
  return '';
}
throw err();

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
