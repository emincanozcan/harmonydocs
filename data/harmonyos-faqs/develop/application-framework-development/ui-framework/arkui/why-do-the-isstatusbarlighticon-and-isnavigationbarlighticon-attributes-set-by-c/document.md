# Why do the isStatusBarLightIcon and isNavigationBarLightIcon attributes set by calling setWindowSystemBarProperties not take effect?

**Symptom**

The **isStatusBarLightIcon** and **isNavigationBarLightIcon** attributes do not take effect when **setWindowSystemBarProperties** is called.

**Solution**

The **isStatusBarLightIcon** and **isNavigationBarLightIcon** attributes turn the font white when set to **true**. If **statusBarContentColor** is also set in **setWindowSystemBarProperties**, the **isStatusBarLightIcon** attribute does not take effect. Similarly, if **navigationBarContentColor** is set, the **isNavigationBarLightIcon** attribute does not take effect.

**Reference**

[window.setWindowSystemBarProperties](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarproperties9)
