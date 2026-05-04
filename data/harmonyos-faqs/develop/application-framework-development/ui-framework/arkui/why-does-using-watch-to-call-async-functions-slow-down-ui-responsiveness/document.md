# Why does using @Watch to call async functions slow down UI responsiveness?

@Watch is designed for quick calculations and is executed before UI re-rendering. Avoid using **async** or **await** within @Watch as it can delay re-rendering and lead to performance issues.

**Reference**

[@Watch Decorator: Getting Notified of State Variable Changes](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-watch)
