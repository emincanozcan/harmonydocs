# @typescript-eslint/member-ordering

Require a consistent member declaration order for classes, interfaces, and type literals.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/member-ordering": "error"
  }
}

#### Options

For details, see [@typescript-eslint/member-ordering](https://typescript-eslint.io/rules/member-ordering/#options).

#### Example of Correct Code

// Default sorting rule: field-constructor-method
export class Foo2 {
  // -> field
  protected static e: string = '';

  public d: string = '';

  private readonly c: string = '';

  // -> constructor
  public constructor() {
    console.info('constructor');
  }

  // -> method
  public static a(): void {
    console.info('static method');
  }

  public b(): void {
    console.info(this.c);
  }
}

#### Example of Incorrect Code

// Default sorting rule: field-constructor-method
export class Foo2 {
  // -> method
  public static a(): void {
    console.info('static method');
  }

  public b(): void {
    console.info(this.c);
  }

  // -> field
  protected static e: string = '';

  private readonly c: string = '';

  public d: string = '';

  // -> constructor
  public constructor() {
    console.info('constructor');
  }
}

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
