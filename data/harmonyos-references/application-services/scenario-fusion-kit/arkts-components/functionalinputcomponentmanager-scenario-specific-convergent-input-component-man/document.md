# functionalInputComponentManager (Scenario-specific Convergent Input Component Management)

This module provides logic management for the FunctionalInput component, helping HarmonyOS apps and atomic services quickly display the region selection page for users.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 5.1.0(18).

**System capability**: SystemCapability.AtomicserviceComponent.UIComponent

**Start version**: 5.1.0(18)

#### Modules to Import

import { functionalInputComponentManager } from '@kit.ScenarioFusionKit';

#### InputType

This enumeration defines the function type of the province/city/district selector.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 5.1.0(18).

**System capability**: SystemCapability.AtomicserviceComponent.UIComponent

**Start version**: 5.1.0(18)

| 
Parameter

 | 

Value

 | 

Description

 |
| :-- | :-- | :-- |
| 

SELECT\_DISTRICT

 | 

0

 | 

The default value is **0**, indicating the province/city/district selector.

 |

#### FunctionalInputParams

Defines the parameters of the FunctionalInput component, including the type, style, and icon of the province/city/district selector.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 5.1.0(18).

**System capability**: SystemCapability.AtomicserviceComponent.UIComponent

**Start version**: 5.1.0(18)

| 
Parameter

 | 

Type

 | 

Read-Only

 | 

Optional

 | 

Description

 |
| :-- | :-- | :-- | :-- | :-- |
| 

inputType

 | 

[InputType](#section247541082213)

 | 

No

 | 

No

 | 

Input component function scenario. The default value is **SELECT\_DISTRICT**.

 |
| 

textInputValue

 | 

[TextInputOptions](../../../../application-framework/arkui/arkts-components/text-and-input/textinput/document.md#textinputoptions)

 | 

No

 | 

No

 | 

Prompt and default input text displayed when the user does not input any content in the TextInput component.

 |
| 

inputAttributeModifier

 | 

[TextInputModifier](../../../../application-framework/arkui/arkts-components/universal-attributes/modifiers-and-custom-property/attribute-modifier/document.md#custom-modifier)

 | 

No

 | 

Yes

 | 

Event and attribute settings of the component. This setting supports come [universal events](../../../../application-framework/arkui/arkts-components/universal-events/document.md), [universal attributes](../../../../application-framework/arkui/arkts-components/universal-attributes/document.md), TextInput events, and TextInput attributes.

If the **icon** parameter is empty, no default value is set for this parameter. If the **icon** parameter has a value, the default value is as follows:
padding({
        top: 8,
        bottom: 8,
        left: 16,
        right: 48,
      })
If the device language is set to a mirrored language, the default value is as follows:
padding({
        top: 8,
        bottom: 8,
        left: 48,
        right: 16,
      })

NOTE:

This parameter does not work for the following events and attributes:

Events: onFocus, onBlur, onClick, onKeyEvent, onKeyPreIme, onSubmit, onEditChange, onCopy, onCut, onPaste, onTextSelectionChange, onSecurityStateChange, onWillInsert, onDidInsert, onWillDelete, onDidDelete

Attributes: focusable, tabIndex, defaultFocus, groupDefaultFocus, focusOnTouch, focusBox, type, enterKeyType, caretColor, copyOption, showPasswordIcon, selectedBackgroundColor, caretStyle, caretPosition, passwordIcon, enableKeyboardOnFocus, customKeyboard, passwordRules, selectAll, contentType, showPassword

 |
| 

icon

 | 

[Resource](../../../../application-framework/arkui/arkts-components/common-definitions/basic-types/document.md#resource)

 | 

No

 | 

Yes

 | 

Icon settings of the component. Supported types are symbol and image. No icon is displayed by default.

 |
| 

iconImgModifier

 | 

[ImageModifier](../../../../application-framework/arkui/arkts-components/universal-attributes/modifiers-and-custom-property/attribute-modifier/document.md#custom-modifier)

 | 

No

 | 

Yes

 | 

Event and style settings of the icon of the image type. This parameter is used when **icon** is set to **image**.

iconImgModifier
.size({ width: 24, height: 24 })
      .margin({
        start: 8,
        end: 16,
      })

 |
| 

iconSymbolModifier

 | 

[SymbolGlyphModifier](../../../../application-framework/arkui/arkts-components/universal-attributes/modifiers-and-custom-property/attribute-modifier/document.md#custom-modifier)

 | 

No

 | 

Yes

 | 

Event and style settings of the icon of the symbol type. This parameter is used when **icon** is set to **symbol**.

iconSymbolModifier
.fontColor(\[$r('sys.color.ohos\_id\_color\_fourth')\])
      .margin({
        start: 8,
        end: 16
      })

 |

#### DistrictSelectResult

Response body returned after region selection.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 5.1.0(18).

**System capability**: SystemCapability.AtomicserviceComponent.UIComponent

**Device behavior differences**: This API is supported on phones, tablets, and 2-in-1 devices. On other devices, it returns error code 801.

**Start version**: 5.1.0(18)

| 
Parameter

 | 

Type

 | 

Read-Only

 | 

Optional

 | 

Description

 |
| :-- | :-- | :-- | :-- | :-- |
| 

inputContent

 | 

string

 | 

No

 | 

No

 | 

Selected region information. Format: province, city, district, and street.

 |
| 

districtSelectResult

 | 

[sceneMap.DistrictSelectResult](../../../map-kit/arkts-apis/scenemap-scenario-based-controls/document.md#section3745121172118)

 | 

No

 | 

No

 | 

Selected district information.

 |

#### Events

Common events are not supported. Only specific events are supported.

#### FunctionalInputController

FunctionalInput component controller, which is used to receive click events of the component.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 5.1.0(18).

**System capability**: SystemCapability.AtomicserviceComponent.UIComponent

**Start version**: 5.1.0(18)

#### \[h2\]onSelectDistrict

onSelectDistrict(callback: AsyncCallback<DistrictSelectResult>): FunctionalInputController

Registers click events of the FunctionalInput component for implementing region selection. An asynchronous callback is used to return the result.

This API depends on Map Kit. For details, please refer to [selectDistrict](../../../map-kit/arkts-apis/scenemap-scenario-based-controls/document.md#section1567213912302).

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 5.1.0(18).

**System capability**: SystemCapability.AtomicserviceComponent.UIComponent

**Device behavior differences**: This API is supported on phones, tablets, and 2-in-1 devices. On other devices, it returns error code 801.

**Start version**: 5.1.0(18)

**Parameters**:

| 
Parameter

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

callback

 | 

AsyncCallback<[DistrictSelectResult](#section593445861420)\>

 | 

Yes

 | 

Callback function, which is used to return the selected district information.

 |

**Returns:**

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[FunctionalInputController](#section942719311715)

 | 

[FunctionalInput](../functionalinput-input-component/document.md) component controller.

 |

**Example:**

import { FunctionalInput, functionalInputComponentManager } from '@kit.ScenarioFusionKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { SymbolGlyphModifier, TextInputModifier } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  @State inputContent: string = '';

  build() {
    Column() {
      Row() {
        Text('Region').width(64)
        // Declare FunctionalInput.
        FunctionalInput({
          params: {
            // **InputType.SELECT\_DISTRICT** indicates the province/city/district selector input type.
            inputType: functionalInputComponentManager.InputType.SELECT\_DISTRICT,
            textInputValue: {
              text: this.inputContent,
              placeholder: 'Province, city, district, street',
            },
            // Adjust the TextInput style.
            inputAttributeModifier: new TextInputModifier()
              .fontColor($r('sys.color.ohos\_id\_color\_badge\_red'))
              .onChange((value) => {
                if (value !== this.inputContent) {
                  this.inputContent = value;
                }
              }),
            // Place the icon at the end.
            icon: $r('sys.symbol.xmark'),
            // Set the event and style of the icon.
            iconSymbolModifier: new SymbolGlyphModifier()
              .onClick(() => {
                this.inputContent = '';
              })
              .fontSize(32),
          },
          // When **InputType** is set to **SELECT\_DISTRICT**, the callback must be **onSelectDistrict**.
          controller: new functionalInputComponentManager.FunctionalInputController().onSelectDistrict((err,
            data: functionalInputComponentManager.DistrictSelectResult) => {
            if (err) {
              // Error processing.
              hilog.error(0x0000, "testTag", "error: %{public}d %{public}s", err.code, err.message);
              return;
            }
            // Success processing.
            hilog.info(0x0000, "testTag", "succeeded in selecting district");
            // Display the selected region information in the input component.
            this.inputContent = data.inputContent;
          })
        })
          .layoutWeight(1)
      }.height('100%')
    }.width('100%')
  }
}
