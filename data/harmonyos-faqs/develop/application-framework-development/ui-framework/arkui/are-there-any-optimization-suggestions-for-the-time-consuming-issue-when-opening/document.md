# Are there any optimization suggestions for the time-consuming issue when opening a page using the Navigation component?

**Symptom**

In service scenarios, when opening a subpage via **Navigation**, the parent container layout is a **Row** container with a **Navigation** nested inside, and the subpage is just a regular component. Tests show that it takes 10 to 15 ms from the parent container's **aboutToAppear** to the subpage's **aboutToAppear**. Can this time be optimized?

**Solution**

It is normal to take 10 to 15 ms from the parent container's **aboutToAppear** to the subpage's **aboutToAppear**.

**Reference**

[Page Lifecycle](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-navigation-navigation#page-lifecycle)
