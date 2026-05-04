# How do I distinguish between the two scenarios of onPageHide: when the application is switched to the background and when a new page is opened?

**Question**

How do I determine whether the **onPageHide** of the current page is caused by the user manually hiding the application process to the home screen, or by the user opening a new page that covers the current entry page?

**Solution**

The [onBackground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onbackground) lifecycle callback of the UIAbility component is triggered when the application is switched to the background, but not triggered when a new page is opened. You can call the **getAbilityState()** method of **UIAbilityContext** in the **onPageHide** callback of the **Page** component and combine it with the **onBackground** triggering status to determine the scenario.
