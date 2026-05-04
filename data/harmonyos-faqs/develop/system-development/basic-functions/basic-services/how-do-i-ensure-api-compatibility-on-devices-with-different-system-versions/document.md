# How do I ensure API compatibility on devices with different system versions?

**Question**

For example, if an application uses the API of version 6.0.0(20) for a feature, how do I implement compatibility protection on devices of an earlier version (for example, 5.0.0(17))?

**Solution**

-   API compatibility protection based on the ArkTS language
    
    Use the **distributionOSApiVersion** property of the [@ohos.deviceInfo (Device Information)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-device-info) module to obtain the SDK version of the current device and compare it with the target version.
    
    For example, the following sample code uses the [HdsActionBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ui-design-hdsactionbar) component supported since 6.0.0(20). In 6.0.0(20) and later versions, the **HdsActionBar** component is used to implement the operation bar component. In versions earlier than 6.0.0(20), the **Row** and **Button** components are used together to implement the operation bar component.
    
    build() {
      Column() {
        // Regarding the proprietary interfaces of HarmonyOS, specifically the interfaces marked as since M.F.S(N).
        // Compatibility judgment, the value corresponding to version 6.0.0(20) is 60000,
        // which is derived from the new interface's since field 6\*10000 + 0\*100 + 0.
        if (deviceInfo.distributionOSApiVersion >= 60000) {
          // Component that calls the API of version 6.0.0(20)
          HdsActionBar({
            startButtons: \[new ActionBarButton({
              baseIcon: $r('sys.symbol.stopwatch\_fill')
            })\],
            endButtons: \[new ActionBarButton({
              baseIcon: $r('sys.symbol.mic\_fill')
            })\],
            // ...
          })
        } else {
          // Downgrading plan
          Row({ space: 25 }) {
            // ...
          }
          // ...
        }
      }
      // ...
    }
    
-   API compatibility protection based on the C++ language
    
    Use the [OH\_GetDistributionOSApiVersion()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-deviceinfo-h#oh_getdistributionosapiversion) method to obtain the SDK version of the current device and compare it with the target version.
    
    The following uses the **Button** component on the native side as an example. In 5.1.1(19) or later versions, use **ARKUI\_BUTTON\_ROUNDED\_RECTANGLE** of the [ArkUI\_ButtonType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-type-h#arkui_buttontype) enumeration to set the rounded corner effect of the button. In versions earlier than 5.1.1(19), use **ARKUI\_BUTTON\_TYPE\_CAPSULE** to set the rounded corner effect of the button.
    
    std::shared\_ptr<ArkUIBaseNode> CreateButtonExample()
    {
        auto textNode = std::make\_shared<ArkUIButtonNode>();
        textNode->SetTextContent(std::string("Hello World"));
        // ...
        // Regarding the proprietary interfaces of HarmonyOS, specifically the interfaces marked as since M.F.S(N).
        // Compatibility judgment, the value corresponding to version 5.1.1(19) is 50101,
        // which is derived from the new interface's since field 5\*10000 + 1\*100 + 1.
        if (OH\_GetDistributionOSApiVersion() >= 50101) {
            textNode->SetButtonType(ARKUI\_BUTTON\_ROUNDED\_RECTANGLE);
        } else {
            textNode->SetButtonType(ARKUI\_BUTTON\_TYPE\_CAPSULE);
        }
        return textNode;
    }
    
    void ArkUIButtonNode::SetButtonType(int32\_t buttonType)
    {
        assert(handle\_);
        ArkUI\_NumberValue value\[\] = {{.i32 = buttonType}};
        ArkUI\_AttributeItem item = {value, 1};
        nativeModule\_->setAttribute(handle\_, NODE\_BUTTON\_TYPE , &item);
    }
    

**Reference**

[Implementing Multi-API Version Compatibility](https://gitcode.com/harmonyos_samples/APILevelAdapt)
