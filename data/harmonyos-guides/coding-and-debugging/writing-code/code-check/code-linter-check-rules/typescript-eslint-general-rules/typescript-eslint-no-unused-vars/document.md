# @typescript-eslint/no-unused-vars

Disallow unused variables.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unused-vars": "error"
  }
}

#### Options

For details, see [@typescript-eslint/no-unused-vars](https://typescript-eslint.io/rules/no-unused-vars#options).

#### Example of Correct Code

const x = 10;
console.info(\`${x}\`);

((foo) => {
  return foo;
})();

const num = 50;
let myFunc1: () => number = () => num;
myFunc1 = () => setTimeout(() => {
  // myFunc is considered used
  myFunc1();
}, num);

#### Example of Incorrect Code

const x = 10;

((foo) => {
  return 'hello';
})();

const num = 50;
const myFunc1: () => number = () => num;

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
