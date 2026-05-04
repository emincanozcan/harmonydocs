# @typescript-eslint/no-non-null-asserted-optional-chain

Disallow non-null assertions after an optional chain expression.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-non-null-asserted-optional-chain": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

class CC {
  public bar = 'hello';
  public foo(): void {
    console.info('foo');
  }
}
function getInstance(): CC | undefined {
  return new CC();
}

const instance = getInstance();
console.info(\`${instance?.bar}\`);
instance?.foo();

#### Example of Incorrect Code

class CC {
  public bar: string = 'hello';

  public foo() {
    console.info('foo');
  }
}

function getInstance(): CC | undefined {
  return new CC();
}

const instance = getInstance();
console.info(\`${instance?.bar!}\`);
instance?.foo()!;

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
