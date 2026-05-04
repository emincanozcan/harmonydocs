# Overview of ArkTS Widget Editing

ArkTS widgets provide the page editing capability to allow users to customize widget content, for example, editing a contact widget, modifying contacts displayed in a widget, and editing a weather widget.

#### How to Implement

The home screen provides a unified widget editing page. The widget provider uses the [startSecondPage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-formeditextensioncontext#startsecondpage) method provided by FormEditExtensionContext of the [FormEditExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formeditextensionability) component to transfer the level-2 editing page information to the home screen. After the level-2 editing page is started, the page content can be edited.

The following figure shows the widget editing process.

**Figure 1** Widget editing process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/vmzsYOm3TPCT6x8RTiXONw/en-us_image_0000002537765062.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=391934E3A485E26B862AE228D89C713B37CB6E04E57F61003302CFFFAD6251BD)

1.  When a user taps a widget to edit it, the widget provider inherits [FormEditExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formeditextensionability) to implement the widget editing function.
    
2.  After the user identifies that the widget provider inherits [FormEditExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formeditextensionability), the level-1 editing page of the widget provider is displayed.
    
3.  The widget provider invokes the [startSecondPage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-formeditextensioncontext#startsecondpage) method of [FormEditExtensionContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-formeditextensioncontext) in the callback method [onSessionCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiextensionability#onsessioncreate) of [FormEditExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formeditextensionability) to transfer the level-2 page information of the widget provider to be started to the Widget Manager.
    
4.  The widget management service transfers the received level-2 page information of the widget provider to the user.
    
5.  Then the user opens the level-2 page to edit the page content.
