# How do I disable the default bottom sliding animation triggered by the **removeByName** method of the **Navigation** component?

You can set [disableAnimation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navigation#disableanimation11) of **NavPathStack** to **true** to disable the route transition animations. **disableAnimation** also controls the animation switch for route operations such as **removeByName**. The sample code is as follows:

this.pageStack.disableAnimation(true);
