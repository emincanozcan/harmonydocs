# @performance/dark-color-mode-check

Enabling the dark mode can further reduce power consumption. Your app should adapt its UI based on the device's current theme settings.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/dark-color-mode-check": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

src
├── main  
│   ├── ets    
│   └── resources
│       └── dark    
│           └── element
│               └── color.json     
│           
├── mock
│   └── mock-config.json5

#### Example of Incorrect Code

src
├── main  
│   ├── ets    
│   └── resources
│       └── dark    
│           └── element
│           
├── mock
│   └── mock-config.json5

#### Rule Set

plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
