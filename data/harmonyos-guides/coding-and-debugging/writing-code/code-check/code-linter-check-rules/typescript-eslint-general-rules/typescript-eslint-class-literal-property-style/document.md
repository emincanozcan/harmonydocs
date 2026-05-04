# @typescript-eslint/class-literal-property-style

Enforce that literals on classes are exposed in a consistent style.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/class-literal-property-style": "error"
  }
}

#### Options

For details, see [@typescript-eslint/class-literal-property-style](https://typescript-eslint.io/rules/class-literal-property-style#options).

#### Example of Correct Code

class Mx {
  public readonly myField1 = 'hello';

  public readonly myField2 = \['a', 'b'\];

  public readonly \['myField3'\] = 'hello world';

  public get myField4() {
    return \`hello ${this.myField1}\`;
  }
}

export { Mx };

#### Example of Incorrect Code

class Mx {
  public static get myField1() {
    return '1';
  }

  public get \['myField2'\]() {
    return 'hello world';
  }
}

export { Mx };

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
