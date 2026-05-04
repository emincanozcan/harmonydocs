# Is there a limit on the number of HSPs that can be referenced in a HAP?

Currently, there is no specific limit.

However, because each loaded [HSP](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/in-app-hsp) consumes system resources, having too many HSPs can impact the performance of your application.

If your application requires a large number of HSPs, you are advised to use a single [HAP](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hap-package) with multiple [HARs](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/har-package), and use HSPs in scenarios where dynamic loading is needed.
