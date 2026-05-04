# @performance/hp-arkts-no-use-any-export-current

Avoid using export \* to export the types and data defined in the current module.

In cold start delay scenarios, modify the code according to this rule whenever possible.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/hp-arkts-no-use-any-export-current": "warn",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

export class User {
  id?: number;
  name?: string;
}

#### Example of Incorrect Code

class User {
  id?: number;
  name?: string;
}
// Current file User.ets
export \* from './User';
// Current file User.ets
export \* as XX from './User';

#### Rule Set

plugin:@performance/recommended
plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
