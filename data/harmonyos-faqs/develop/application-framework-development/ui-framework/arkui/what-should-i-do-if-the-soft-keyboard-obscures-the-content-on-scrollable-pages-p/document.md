# What should I do if the soft keyboard obscures the content on scrollable pages, preventing upward scrolling?

Calculate the height of the soft keyboard, and then set the bottom margin to the height of the soft keyboard. When the soft keyboard disappears, set the bottom margin to 0. The height of the soft keyboard can be obtained by listening for the display event of the soft keyboard.

**Reference**

[@ohos.inputMethod (Input Method Framework)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inputmethod)
