# @cross-device-app-dev/font-size-unit

Use fp as the font size unit to adapt to the system font settings.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@cross-device-app-dev/font-size-unit": "warn"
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
      Text('message').fontSize(FONT\_SIZE)
      Text('message').fontSize('12fp')
    }
  }
}

#### Example of Incorrect Code

@Entry
@Component
struct Index1 {
  build() {
    RelativeContainer() {
      Text('message').fontSize('12vp')
      Text('message').fontSize('12px')
      Text('message').fontSize('12lpx')
    }
  }
}

#### Rule Set

plugin:@cross-device-app-dev/recommended
plugin:@cross-device-app-dev/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
