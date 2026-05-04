# What should I do if the UI does not refresh with ForEach and LazyForEach when the data source is changed?

For **ForEach** and **LazyForEach**, if a custom **keyGenerator** is not provided, the framework will automatically generate a key using the following default logic: **(item: T, index: number) => index + '\_\_' + JSON.stringify(item)**. When the data source is modified, **ForEach** or **LazyForEach** detects changes in the key and triggers a rebuild of the component nodes to refresh the UI.

**Reference**

[LazyForEach: Lazy Data Loading](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-rendering-control-lazyforeach), [ForEach: Rendering Repeated Content](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-rendering-control-foreach)
