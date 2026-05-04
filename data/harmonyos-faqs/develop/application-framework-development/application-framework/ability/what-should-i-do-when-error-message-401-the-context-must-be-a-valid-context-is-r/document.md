# What should I do when error message 401"The context must be a valid Context" is reported during the use of UIAbilityContext?

Error code 401 indicates that the context is invalid. You need to use the context of the UIAbility. To obtain [UIAbilityContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext), use the code snippet below:

import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
    let uiAbilityContext = this.context;
    // ...
  }
}

**Reference**

[Context (Stage Model)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/application-context-stage)
