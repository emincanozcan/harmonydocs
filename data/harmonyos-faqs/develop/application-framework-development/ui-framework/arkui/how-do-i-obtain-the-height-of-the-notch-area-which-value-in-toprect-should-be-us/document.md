# How do I obtain the height of the notch area? Which value in topRect should be used: height, top, or the sum of height and top?

To obtain the height of the notch area, you can use **Window.getWindowAvoidArea()**. In **topRect**, **top** refers to the pixel value of the notch area's origin (the upper left corner of the rectangle) from the top edge of the screen, **left** refers to the pixel value from the left edge of the screen, and **width** and **height** refer to the width and height of the outer rectangle where the notch is located, respectively. Perform the calculation based on these values.

**Reference**

[getWindowAvoidArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#getwindowavoidarea9)

[AvoidArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-i#avoidarea7)

[Rect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-i#rect7)
