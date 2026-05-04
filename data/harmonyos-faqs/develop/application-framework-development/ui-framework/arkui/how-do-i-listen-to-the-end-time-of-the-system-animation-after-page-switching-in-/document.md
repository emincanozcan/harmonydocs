# How do I listen to the end time of the system animation after page switching in the Navigation component?

**Symptom**

It is required to perform operations when the pop animation of **Navigation** ends. Is there an animation end time in the **Navigation** component?

**Solution**

When pop operation is performed in **Navigation**, the **onDisappear** lifecycle of the exit page is executed after the animation ends. You can perform logic processing in **onDisappear()**.

**Reference**

[Page Lifecycle](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-navigation-navigation#page-lifecycle)
