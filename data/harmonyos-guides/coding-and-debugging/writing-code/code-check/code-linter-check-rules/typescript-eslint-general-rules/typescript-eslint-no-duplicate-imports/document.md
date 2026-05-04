# @typescript-eslint/no-duplicate-imports

Disallow duplicate module imports.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-duplicate-imports": "error"
  }
}

#### Options

For details, see [eslint/no-duplicate-imports](https://eslint.org/docs/latest/rules/no-duplicate-imports#options).

#### Example of Correct Code

// foo and bar indicate two files.
import { foo } from './foo';
import bar from './bar';

#### Example of Incorrect Code

// foo indicates a file.
import { foo } from './foo';
import { bar } from './foo';

#### Rule Set

plugin:@typescript-eslint/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
