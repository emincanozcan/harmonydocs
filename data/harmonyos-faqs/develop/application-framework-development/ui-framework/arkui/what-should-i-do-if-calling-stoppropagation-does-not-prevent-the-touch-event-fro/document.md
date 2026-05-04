# What should I do if calling stopPropagation does not prevent the touch event from being dispatched?

**Symptom**

When a button is nested in another button, calling **stopPropagation** on the outer button does not prevent the inner button from triggering the **onTouch** event.

Button() {
  Button()
    .onTouch(xx)
}
.onTouch((event: TouchEvent) => {
  // This does not prevent the inner button from triggering the onTouch event.
  event.stopPropagation();
})

**Solution**

Since event bubbling is from the inner layer to the outer layer, **stopPropagation** of the outer button can only prevent the event from continuing to bubble outward, but cannot affect the already triggered inner-layer events. As such, setting it on the outer button has no effect. To prevent the inner button from triggering a touch event, you can add **.hitTestBehavior(HitTestMode.Block)** to the outer button.

**Reference**

[Hit Test Control](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-hit-test-behavior)
