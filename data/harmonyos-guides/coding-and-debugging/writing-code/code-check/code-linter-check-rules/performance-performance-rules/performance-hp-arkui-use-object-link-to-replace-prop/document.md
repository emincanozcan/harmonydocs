# @performance/hp-arkui-use-object-link-to-replace-prop

Replace @Prop with @ObjectLink to minimize unnecessary deep copy.

In common frame loss scenarios, modify the code according to this rule whenever possible.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/hp-arkui-use-object-link-to-replace-prop": "warn",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Observed
class ClassA {
  public c: number = 0;
  constructor(c: number) {
    this.c = c;
  }
}
@Component
struct PropChild {
  // @ObjectLink does not make a deep copy.
  // When ClassA is decorated by ObjectLink, it must also be decorated by @Observed.
  @ObjectLink testNum: ClassA;
  build() {
    Text(\`PropChild testNum ${this.testNum.c}\`)
  }
}
@Entry
@Component
struct Parent {
  @State testNum: ClassA\[\] = \[new ClassA(1)\];
  build() {
    Column() {
      Text(\`Parent testNum ${this.testNum\[0\].c}\`)
        .onClick(() => {
          this.testNum\[0\].c += 1;
        })
      // When a child component does not need to be changed locally, @ObjectLink is preferred over @Prop, whose deep copy can result in an increase in overhead.
      PropChild({ testNum: this.testNum\[0\] })
    }
  }}

#### Example of Incorrect Code

@Observed
class ClassA {
  public c: number = 0;
  constructor(c: number) {
    this.c = c;
  }
}
@Component
struct PropChild {
  // @Prop makes a deep copy.
  @Prop testNum: ClassA;
  build() {
    Text(\`PropChild testNum ${this.testNum.c}\`)
  }
}
@Entry
@Component
struct Parent {
  @State testNum: ClassA\[\] = \[new ClassA(1)\];
  build() {
    Column() {
      Text(\`Parent testNum ${this.testNum\[0\].c}\`)
        .onClick(() => {
          this.testNum\[0\].c += 1;
        })
      // PropChild does not change the value of @Prop testNum: ClassA. Therefore, @ObjectLink is a better choice.
      PropChild({ testNum: this.testNum\[0\] })
    }
  }
}

#### Rule Set

plugin:@performance/recommended
plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
