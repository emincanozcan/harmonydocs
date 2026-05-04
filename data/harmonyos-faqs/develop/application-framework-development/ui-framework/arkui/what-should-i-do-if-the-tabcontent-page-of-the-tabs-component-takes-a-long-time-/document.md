# What should I do if the TabContent page of the Tabs component takes a long time to load and preloading is not working?

**Possible Causes**

When [aboutToAppear()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttoappear) is called, the **Tabs** component has not been rendered. As a result, the **preloadItems** method preloads an index that does not exist.

**Solution**

The [onWillShow()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabcontent#onwillshow12) method in **TabContent** can implement preloading. However, the **onWillShow()** callback is triggered each time the **Tabs** is switched, which requires throttling.
