# @previewer/no-unallowed-decorator-on-root-component

Direct preview of child components that contain the @Consume, @Link, @ObjectLink, or @Prop decorator is not allowed.

Create a parent component with complete, valid, and runtime-independent default values, and use this parent component to inspect the preview effect of the child components.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@previewer/no-unallowed-decorator-on-root-component": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Entry
@Component
struct LinkSampleContainer {
  @State message: string = 'Hello World';
  build() {
    Row() {
      LinkSample({message: this.message})
    }
  }
}
@Component
struct LinkSample {
  @Link message: string;
  build() {
    Row() {
      Text(this.message)
    }
  }
}

#### Example of Incorrect Code

@Preview
@Component
struct LinkSample {
  @Link message: string;
  build() {
    Row() {
      Text(this.message)
    }
  }
}

#### Rule Set

plugin:@previewer/recommended
plugin:@previewer/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
