# What is the difference between pushPathByName and pushDestinationByName in Navigation?

[pushDestinationByName](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navigation#pushdestinationbyname11) has the context object bound and verifies the context consistency when called, while [pushPathByName](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navigation#pushpathbyname10) does not perform this verification.

Different windows run different UIContexts. In the single-window scenario, only the return values are different. In the cross-window scenario, you need to pay attention to the matching of UIContext.
