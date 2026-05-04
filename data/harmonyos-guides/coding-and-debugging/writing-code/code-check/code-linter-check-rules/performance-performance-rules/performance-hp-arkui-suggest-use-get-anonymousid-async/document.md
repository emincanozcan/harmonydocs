# @performance/hp-arkui-suggest-use-get-anonymousid-async

Asynchronously obtain the anonymous ID for IFAA passwordless authentication on the main thread.

In scenarios where functions are time-consuming, modify the code according to this rule whenever possible.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/hp-arkui-suggest-use-get-anonymousid-async": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import { ifaa } from '@kit.OnlineAuthenticationKit'
import { BusinessError } from '@kit.BasicServicesKit';

// Construct an input parameter based on the TLV format of IIFAA and convert it into a Uint8Array parameter. Here, the arg value needs to be replaced with the actual input parameter.
let arg = new Uint8Array(\[0\]);
let getAnonIdPromise: Promise<Uint8Array> = ifaa.getAnonymousId(arg);
getAnonIdPromise.then(result => {
  console.info("Succeeded in doing getAnonymousId.");
  // Process the result.
}).catch((err: BusinessError) => {
  console.error(\`Failed to call getAnonymousId. Code: ${err.code}, message: ${err.message}\`);
});

#### Example of Incorrect Code

import { ifaa } from '@kit.OnlineAuthenticationKit'

// Construct an input parameter based on the TLV format of IIFAA and convert it into a Uint8Array parameter. Here, the arg value needs to be replaced with the actual input parameter.
let arg = new Uint8Array(\[0\]);
let getAnonIdResult: Uint8Array = ifaa.getAnonymousIdSync(arg);

#### Rule Set

plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
