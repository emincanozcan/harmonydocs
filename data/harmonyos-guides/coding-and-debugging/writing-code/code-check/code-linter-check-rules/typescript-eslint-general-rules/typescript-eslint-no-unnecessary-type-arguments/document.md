# @typescript-eslint/no-unnecessary-type-arguments

Disallow type arguments that are equal to the default.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-unnecessary-type-arguments": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

function f<T = number>(para: T): void {
  console.info(\`${para as number}\`);
}
f(Number.MAX\_VALUE);
f<string>('hello');

function g<T = number, U = string>(para1: T, para2?: U) {
  if (para2 !== undefined) {
    console.info(\`${para2 as string}\`);
  }
  console.info(\`${para1 as number}\`);
}
g<string>('para1', 'para2');
g<number, number>(Number.MAX\_VALUE);

class C<T = number> {
  public name: T;

  public constructor(name: T) {
    this.name = name;
  }
}
new C(Number.MAX\_VALUE);
new C<string>('hello');

#### Example of Incorrect Code

function f<T = number>(para: T): void {
  console.info(\`${para as number}\`);
}
// The default parameter type is number. You can directly use f().
f<number>(Number.MAX\_VALUE);

function g<T = number, U = string>(para1: T, para2?: U) {
  if (para2 !== undefined) {
    console.info(\`${para2 as string}\`);
  }
  console.info(\`${para1 as number}\`);
}
// The type of the second parameter is string by default. You can directly use g<string>().
g<string, string>('hello');

class C<T = number> {
  public meth(para: T): void {
    console.info(\`${para as number}\`);
  }
}
// The default parameter type is number. You can directly use new C().
new C<number>();

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
