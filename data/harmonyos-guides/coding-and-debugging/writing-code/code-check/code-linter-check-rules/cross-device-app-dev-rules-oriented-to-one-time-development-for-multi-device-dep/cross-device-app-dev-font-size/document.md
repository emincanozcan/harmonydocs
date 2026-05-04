# @cross-device-app-dev/font-size

Enforce a font size of at least 8 fp for easy reading.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@cross-device-app-dev/font-size": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

const FONT\_SIZE = 12;

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text('message').fontSize(12)
      Text('message').fontSize('12fp')
    }
  }
}

#### Example of Incorrect Code

const FONT\_SIZE = 7;

@Entry
@Component
struct Index1 {
  build() {
    RelativeContainer() {
      Text('message').fontSize(FONT\_SIZE)
      Text('message').fontSize('7fp')
    }
  }
}

#### Rule Set

plugin:@cross-device-app-dev/recommended
plugin:@cross-device-app-dev/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
