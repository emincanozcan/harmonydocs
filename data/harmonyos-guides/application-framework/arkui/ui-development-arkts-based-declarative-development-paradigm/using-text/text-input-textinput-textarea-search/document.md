# Text Input (TextInput/TextArea/Search)

The **TextInput** and **TextArea** components are input components used to accept input from the user, such as comments, chat messages, and table content. They can be used in combination with other components to meet more diversified purposes, for example, login and registration. For details, see [TextInput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput) and [TextArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textarea). The **Search** component is a specialized input box (referred to as a "search box") with a default search icon in its style. For details, see [Search](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-search).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jnRhDU_GTKaalW1dnDZ1SA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CCB8660387927D6637B44BDD1B9668BFD1EA6A13C9D10CA72A8BBECE09AC1CB7)

Only plain text style is supported. For rich text requirements, use the [RichEditor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-richeditor) component instead.

#### Creating a Text Box

**TextInput** is a single-line input box, **TextArea** a multi-line input box, and **Search** a search box. Use the following APIs to create these components:

TextInput(value?:{placeholder?: ResourceStr, text?: ResourceStr, controller?: TextInputController})

TextArea(value?:{placeholder?: ResourceStr, text?: ResourceStr, controller?: TextAreaController})

Search(options?:{placeholder?: ResourceStr, value?: ResourceStr, controller?: SearchController, icon?: string})

-   Single-line input box
    
    TextInput()
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/0b8XWs-5SrW86Cyy9EeB-g/en-us_image_0000002537924576.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EB54999EDC63AA90C9FE173AB25305C83E086E17F81E05326CE49019D15EBE24)
    
-   Multi-line input box
    
    TextArea()
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/E-nOvnf6SoW-BlkVCrktJA/en-us_image_0000002568684353.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=91C70F51039AB5FF16C67FCCFD3622026122E5B729AB3F39181FEF18861C903F)
    
-   The **TextArea** component automatically wraps text so that each line does not have more than the width of the component.
    
    /\* Replace $r('app.string.CreatTextInput\_textContent') with the actual resource file. In this example, the value in the resource file is
     "I am TextArea I am TextArea I am TextArea I am TextArea." \*/
    TextArea({ text: $r('app.string.CreatTextInput\_textContent') })
      .width(300)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/kotgLbyCSXyGhqT3ZzUD4g/en-us_image_0000002568764363.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0E532EC35DD7700F481FAD1E7CD4EB774A7C4337860E2F43969D2A045699A79B)
    
-   Search box
    
    Search()
      // Replace $r('app.string.Creat\_TextInput\_Content') with the actual resource file. In this example, the value in the resource file is "Search."
      .searchButton($r('app.string.Creat\_TextInput\_Content'))
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/cn9wwzPYR7eosQlHGKbKxg/en-us_image_0000002537764638.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4C4BA49E799790F45AFF386D959B521C1C46C6FE1D88A368CDF48480A87904BF)
    

#### Setting the Input Box Type

The **type** attribute configures the input box type for **TextInput**, **TextArea**, and **Search**. The supported values vary slightly across components. The following examples use a single-line input box (**TextInput**).

The following types are available for **TextInput**: **Normal**, **Password**, **Email**, **Number**, **PhoneNumber**, **USER\_NAME**, **NEW\_PASSWORD**, **NUMBER\_PASSWORD**, **NUMBER\_DECIMAL**, and URL input mode. You can set the [type](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#type) attribute as follows:

## Normal Input Mode (Default Type)

TextInput()
  .type(InputType.Normal)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/oW6mNO4QS4qEr6jyUzeEiA/en-us_image_0000002537924578.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5CDA621364602CCE996694D988464FE15632F8CBF3798FF382168AAFFB0D3813)

## Password Mode

The password mode supports **Password**, **NUMBER\_PASSWORD**, and **NEW\_PASSWORD** input.

The following example is a password input box.

TextInput()
  .type(InputType.Password)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/PHvTHgfySAqkOVQAJ0QDFg/en-us_image_0000002568684355.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7FE8A89AA68E5E537993C7471A6FA7CCCD9D7CA616CC5AB86143703666493116)

## Email Address Input Mode

The email address input mode allows only one at sign (@) in the input.

TextInput()
  .type(InputType.Email)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/2dWcnmykTcSAL7Sed6DNzA/en-us_image_0000002568764365.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=78B01AAAB65AF621B86E2765CDCC5564A6DBFF5D37F308224C388075B3BDC83A)

## Numeric Input Mode

The numeric input mode allows only digits (0-9).

TextInput()
  .type(InputType.Number)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/V7yOI5F5T0WBIPy3U8BDew/en-us_image_0000002537764640.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ED10FAC248D49A1FA793C1B48B8BEEED0F13C137A6A6BF99B6A426A71DCD51C0)

## Phone Number Input Mode

The phone number input mode can contain digits, spaces, plus signs (+), minus signs (-), asterisks (\*), number signs (#), and parentheses (()). No length limit applies.

TextInput()
  .type(InputType.PhoneNumber)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/amv4sUHBRHm12uiJvBvcGg/en-us_image_0000002537924580.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0716231A4877A4D8E9A9EF7C94A3D66A59D0E82F0E70C139C6930CF97401AFED)

## Numeric Input Mode with Decimal Points

The numeric input mode with decimal points allows only digits (0-9) and a single decimal point (.).

TextInput()
  .type(InputType.NUMBER\_DECIMAL)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/e3Vn2uJjRe2msAi80M3jdw/en-us_image_0000002568684357.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1CC7DD49372423C1B6E9B9BEBF394E7D0065225C1BBF4E02ADCFB2E5C9D5DD9D)

## URL Input Mode

The URL input mode has no special restrictions on input.

TextInput()
  .type(InputType.URL)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/sSJeGICGQ3eQIyrugB2TWQ/en-us_image_0000002568764367.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0949DF78C736A6CBEE6D2650015ECE3716FF78C6E27A3CCDDAD6B7F15585C8EE)

#### Setting the Input Box Style

Both the **TextInput** and **TextArea** components support polymorphic styles, configured through the [style](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textarea#style10) attribute. The following examples use **TextArea**.

**TextArea** supports two styles: default style (**TextContentStyle.DEFAULT**) and inline style (**TextContentStyle.INLINE**).

## Default Style

In the default style, the appearance of the input box remains consistent whether it is being edited or not.

TextArea()
  .style(TextContentStyle.DEFAULT)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/j8IJto6eSvCZ6HeAWgVx_w/en-us_image_0000002537764642.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=83C59FFD3D3675B393EF7D2A6EE8B20B127C402514E8AD061FE302706CA3C71A)

## Inline Style

Inline style is also called inline input style. The input box in inline style has clearly distinguishable styles between its editing state and non-editing state.

TextArea()
  .style(TextContentStyle.INLINE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/avPZ3vOmSLCLOBftZAfNfw/en-us_image_0000002537924582.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D8BAABB41572F21109F459DB35C47D1FDE66181B3B031C6FC0B6ED8940EF7180)

#### Setting Styles

-   Set the placeholder text displayed when there is no input.
    
    // Replace $r('app.string.i\_am\_placeholder') with the actual resource file. In this example, the value in the resource file is "I am placeholder text."
    TextInput({ placeholder: $r('app.string.i\_am\_placeholder') })
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/cgNvhQ6-S0yxn7MbmiCdRA/en-us_image_0000002568684359.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4205C17AF8F16EFD6C8BCD9454E1A9263A7139B18DEB5A08D39D7B27E67AB3F5)
    
-   Set the current text input.
    
    TextInput({
      // Replace $r('app.string.i\_am\_placeholder') with the actual resource file. In this example, the value in the resource file is "I am placeholder text."
      placeholder: $r('app.string.i\_am\_placeholder'),
      // Replace $r('app.string.i\_am\_current\_text\_content') with the actual resource file. In this example, the value in the resource file is "I am current text input."
      text: $r('app.string.i\_am\_current\_text\_content')
    })
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/qu8VVKJ-TJ2ue8xgFUrwfw/en-us_image_0000002568764369.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ABFEC934C4C82B398709EED30452BC0330F436192884D6D8B44D3331D739D695)
    
-   Use **backgroundColor** to set the background color of the text box.
    
    TextInput({
      // Replace $r('app.string.i\_am\_placeholder') with the actual resource file. In this example, the value in the resource file is "I am placeholder text."
      placeholder: $r('app.string.i\_am\_placeholder'),
      // Replace $r('app.string.i\_am\_current\_text\_content') with the actual resource file. In this example, the value in the resource file is "I am current text input."
      text: $r('app.string.i\_am\_current\_text\_content')
    })
      .backgroundColor(Color.Pink)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/CJNQdqidRJ67Als2SgP70Q/en-us_image_0000002537764644.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8E3B52FFD7708B9107C9A824034308478D53965D7C9BC4CF4B4B44B6EE47E22F)
    
    More styles can be implemented by leveraging the [universal attributes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-component-general-attributes).
    

#### Adding Events

Input boxes capture user input and upload data. You can bind the following events: [onChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onchange) for retrieving updated text content when the input value changes, [onSubmit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onsubmit) for retrieving text submitted by the user when the **Enter** key is pressed, [onTextSelectionChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#ontextselectionchange10) for retrieving handle positions during text selection or caret position during text editing. You can also bind universal events for basic interactive operations.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/DbPiYCnqSUy1L0rdl5aiDQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=64375EDB164ABC75B888D6763191898ACC72F29F68F27B4D9C1B06BE88631590)

In password mode, when the [showPassword](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#showpassword12) attribute is set, add status synchronization logic in the [onSecurityStateChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onsecuritystatechange12) callback. For details, see the following example.

The [onWillInsert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onwillinsert12), [onDidInsert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#ondidinsert12), [onWillDelete](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onwilldelete12), and [onDidDelete](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#ondiddelete12) callbacks are supported with the system input method.

[onWillChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onwillchange15) is triggered after [onWillInsert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onwillinsert12) and [onWillDelete](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#onwilldelete12), and before [onDidInsert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#ondidinsert12) and [onDidDelete](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#ondiddelete12).

import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG = '\[Sample\_Textcomponent\]';
const DOMAIN = 0xF811;
const BUNDLE = 'Textcomponent\_';

@Entry
@Component
struct TextInputEventAdd {
  @State text: string = '';
  @State textStr1: string = '';
  @State textStr2: string = '';
  @State textStr3: string = '';
  @State textStr4: string = '';
  @State textStr5: string = '';
  @State textStr6: string = '';
  @State textStr7: string = '';
  @State textStr8: string = '';
  @State textStr9: string = '';
  @State passwordState: boolean = false;
  controller: TextInputController = new TextInputController();

  build() {
    Row() {
      Column() {
        Text(\`${this.textStr1}\\n${this.textStr2}\\n${this.textStr3}
          \\n${this.textStr4}\\n${this.textStr5}\\n${this.textStr6}
          \\n${this.textStr7}\\n${this.textStr8}\\n${this.textStr9}\`)
          .fontSize(20)
          .width('70%')
        TextInput({ text: this.text, placeholder: 'input your word...', controller: this.controller })
          .type(InputType.Password)
          .showPassword(this.passwordState)
          .onChange((value: string) => {
            // Triggered when the text content changes.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onChange is triggering: ' + value);
            this.textStr1 = \`onChange is triggering: ${value}\`;
          })
          .onSubmit((enterKey: EnterKeyType, event: SubmitEvent) => {
            // Triggered when the Enter key is pressed.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onSubmit is triggering: ' + enterKey + event.text);
            this.textStr2 = \`onSubmit is triggering: ${enterKey} ${event.text}\`;
          })
          .onTextSelectionChange((selectionStart: number, selectionEnd: number) => {
            // Triggered when the text selection position changes or the cursor position changes in the editing state.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onTextSelectionChange is triggering: ' + selectionStart + selectionEnd);
            this.textStr3 = \`onTextSelectionChange is triggering: ${selectionStart} ${selectionEnd}\`;
          })
          .onSecurityStateChange((isShowPassword: boolean) => {
            // Triggered when the password visibility changes.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onSecurityStateChange is triggering: ' + isShowPassword);
            this.passwordState = isShowPassword;
            this.textStr4 = \`onSecurityStateChange is triggering: ${isShowPassword}\`;
          })
          .onWillInsert((info: InsertValue) => {
            // Triggered when text is about to be inserted.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onWillInsert is triggering: ' + info.insertValue + info.insertOffset);
            this.textStr5 = \`onWillInsert is triggering: ${info.insertValue} ${info.insertOffset}\`;
            return true;
          })
          .onDidInsert((info: InsertValue) => {
            // Triggered when the input is complete.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onDidInsert is triggering: ' + info.insertValue + info.insertOffset);
            this.textStr6 = \`onDidInsert is triggering: ${info.insertValue} ${info.insertOffset}\`;
          })
          .onWillDelete((info: DeleteValue) => {
            // Triggered when text is about to be deleted.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onWillDelete is triggering: ' + info.deleteValue + info.deleteOffset);
            this.textStr7 = \`onWillDelete is triggering: ${info.deleteValue} ${info.deleteOffset}\`;
            return true;
          })
          .onDidDelete((info: DeleteValue) => {
            // Triggered when the deletion is complete.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onDidDelete is triggering: ' + info.deleteValue + info.deleteOffset);
            this.textStr8 = \`onDidDelete is triggering: ${info.deleteValue} ${info.deleteOffset}\`;
          })
          .onFocus(() => {
            // Bind a universal event. This callback is triggered when the text box gains focus.
            hilog.info(DOMAIN, TAG, BUNDLE + 'onFocus is triggering');
            this.textStr9 = \`onFocus is triggering\`;
          })
      }.width('100%')
    }
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/z1RxW5rNSHeXsFPv6nfnIw/en-us_image_0000002537924584.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8F7ABDC8CC2D696EBDFB2B5D1159B1D33C15A469B8FDF369FE1436B0E95509FF)

#### Text Selection Menu

When text is selected within a text box, a context menu appears with options such as **Cut**, **Copy**, **Translate**, and **Search**.

**TextInput**:

// Replace $r('app.string.show\_selected\_menu') with the actual resource file. In this example, the value in the resource file is "This is text used to show the selection menu."
TextInput({ text: $r('app.string.show\_selected\_menu') })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/aIsH8CEQRmKS8p_iGRMYNQ/en-us_image_0000002568684361.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=90ACB6DD22E7742C573F63A2D9E6DAE78E4BA2C72C565E6A26D2DEF3F32BC933)

**TextArea**:

// Replace $r('app.string.show\_selected\_menu') with the actual resource file. In this example, the value in the resource file is "This is text used to show the selection menu."
TextArea({ text: $r('app.string.show\_selected\_menu') })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/zYkbB-nkStSUYTYlL0XwiA/en-us_image_0000002568764371.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=22F81E3284F3991AACFB03C6AA10435865E307D19763B43C7FAFABD66F917A7A)

#### Disabling System Service Menu Items

Since API version 20, use [disableSystemServiceMenuItems](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-textmenucontroller#disablesystemservicemenuitems20) to disable all system service menu items in the text selection menu.

import { TextMenuController } from '@kit.ArkUI';

@Entry
@Component
struct DisableSystemServiceMenuItem {
  aboutToAppear(): void {
    // Disable all system service menu items.
    TextMenuController.disableSystemServiceMenuItems(true)
  }

  aboutToDisappear(): void {
    // Restore system service menu items when the page disappears.
    TextMenuController.disableSystemServiceMenuItems(false)
  }

  build() {
    Row() {
      Column() {
        // Replace $r('app.string.ProhibitSelectMenu\_content') with the actual resource file. In this example, the value in the resource file is "This is a TextInput. Long press to display the text selection menu."
        TextInput({ text: $r('app.string.ProhibitSelectMenu\_content') })
          .height(60)
          .fontStyle(FontStyle.Italic)
          .fontWeight(FontWeight.Bold)
          .textAlign(TextAlign.Center)
          .caretStyle({ width: '4vp' })
          .editMenuOptions({
            onCreateMenu: (menuItems: Array<TextMenuItem>) => {
              // menuItems no longer contains disabled system menu items.
              return menuItems
            },
            onMenuItemClick: (menuItem: TextMenuItem, textRange: TextRange) => {
              return false
            }
          })
      }.width('100%')
    }
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/fP1fWF3mQ5mlhL3EdVmAlg/en-us_image_0000002537764646.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1CFA53DA087A322CD98E106B0A1A147F8B2520A67CEA0137F38E13BB4EA59FC8)

Since API version 20, use [disableMenuItems](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-textmenucontroller#disablemenuitems20) to disable specified system service menu items in the text selection menu.

import { TextMenuController } from '@kit.ArkUI';

@Entry
@Component
struct DisableMenuItem {
  aboutToAppear(): void {
    // Disable search, translation, and AI writer.
    TextMenuController.disableMenuItems(\[TextMenuItemId.SEARCH, TextMenuItemId.TRANSLATE, TextMenuItemId.AI\_WRITER\])
  }

  aboutToDisappear(): void {
    // Restore system service menu items when the page disappears.
    TextMenuController.disableMenuItems(\[\])
  }

  build() {
    Row() {
      Column() {
        // Replace $r('app.string.ProhibitSelectMenu\_content') with the actual resource file. In this example, the value in the resource file is "This is a TextInput. Long press to display the text selection menu."
        TextInput({ text: $r('app.string.ProhibitSelectMenu\_content') })
          .height(60)
          .fontStyle(FontStyle.Italic)
          .fontWeight(FontWeight.Bold)
          .textAlign(TextAlign.Center)
          .caretStyle({ width: '4vp' })
          .editMenuOptions({
            onCreateMenu: (menuItems: Array<TextMenuItem>) => {
              // menuItems no longer contains search and translate items.
              return menuItems;
            },
            onMenuItemClick: (menuItem: TextMenuItem, textRange: TextRange) => {
              return false
            }
          })
      }.width('100%')
    }
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/VkSVK0HZT4iArfypnUdXKg/en-us_image_0000002537924586.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EE3DF47D2FE634990A729C9E657819BC8ACA1296B1899CBDEB3A07254622DEBD)

#### Autofill

You can specify the expected content type of a text box using the [contentType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#contenttype12) attribute.

For details about the supported types, see [ContentType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#contenttype12).

// Replace $r('app.string.Auto\_Fill\_PlaceHolder') with the actual resource file. In this example, the value in the resource file is "Enter your email address..."
TextInput({ placeholder: $r('app.string.Auto\_Fill\_PlaceHolder') })
  .width('95%')
  .height(40)
  .margin(20)
  .contentType(ContentType.EMAIL\_ADDRESS)

#### Setting Attributes

-   Setting the ellipsis position
    
    You can control where the ellipsis appears when text overflows using the [ellipsisMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#ellipsismode18) attribute.
    
    For the settings to work, the **ellipsisMode** attribute must be set to **TextOverflow.Ellipsis** together with the [textOverflow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#textoverflow12) attribute. Setting **ellipsisMode** alone does not take effect.
    
    // Replace $r('app.string.Set\_Omission\_Property\_textContent') with the actual resource file. In this example, the value in the resource file is "This is a text used to display the ellipsis mode."
    TextInput({ text: $r('app.string.Set\_Omission\_Property\_textContent') })
      .textOverflow(TextOverflow.Ellipsis)
      .ellipsisMode(EllipsisMode.END)
      .style(TextInputStyle.Inline)
      .fontSize(30)
      .margin(30)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/rTidsF6NQkKTx02EEiL7QQ/en-us_image_0000002568684363.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AF8E3B99DBDEEC4697F85DDBDCA5485146307EEE5E5E2A7930335C84465DE6B4)
    
-   Setting the text stroke
    
    Starting from API version 20, you can add an outline (stroke) to the text in a text box using the [strokeWidth](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#strokewidth20) and [strokeColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#strokecolor20) attributes.
    
    TextInput({ text: 'Text with stroke' })
      .width('100%')
      .height(60)
      .borderWidth(1)
      .fontSize(40)
      .strokeWidth(LengthMetrics.px(3.0))
      .strokeColor(Color.Red)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/mO_lBc30Sq2_lnafGCqYeg/en-us_image_0000002568764373.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BDAF64BD6B6DD113354D84957EA4A310F91906AD2BC5CDF2E0AF4E6BD93CEF9B)
    

#### Setting Text Line Spacing

Starting from API version 20, you can adjust the spacing between lines of text using the [lineSpacing](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-text#linespacing20) attribute. When [LineSpacingOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-text-common#linespacingoptions20) is not configured, line spacing is applied both above the first line and below the last line. To restrict spacing to only between lines (that is, no extra space above the first or below the last line), set the **onlyBetweenLines** property to **true**.

TextArea({
  text: 'The line spacing of this TextArea is set to 20\_px, and the spacing is effective only between the lines.'
})
  .fontSize(22)
  .lineSpacing(LengthMetrics.px(20), { onlyBetweenLines: true })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/cW8TUThISDKJWdxxugFpJw/en-us_image_0000002537764648.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6DEA409C87FB46B51726C4CD79180398E79FA19202A9CEEED0796CCC11634643)

#### Implementing Keyboard Avoidance

After the keyboard is displayed, scrollable container components activate keyboard avoidance only when switching between landscape and portrait modes. To enable keyboard avoidance for non-scrollable container components, nest them within a scrollable container component, such as [Scroll](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll), [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list), or [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid).

@Entry
@Component
struct KeyboardAvoid {
  placeHolderArr: string\[\] = \['1', '2', '3', '4', '5', '6', '7'\];

  build() {
    Scroll() {
      Column() {
        ForEach(this.placeHolderArr, (placeholder: string) => {
          TextInput({ placeholder: 'TextInput ' + placeholder })
            .margin(30)
            // ···
        })
      }
    }
    .height('100%')
    .width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/DsjdB07VQduf2Zm7HEnZPQ/en-us_image_0000002537924588.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=20BB3CFF3534872A398252950C1036F28267018C010C95D52288A7578DBAB4B8)

#### Implementing Caret Avoidance

The **OFFSET** and **RESIZE** modes of [keyBoardAvoidMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-e#keyboardavoidmode11) do not allow for secondary avoidance actions after the keyboard has been lifted. To support additional caret avoidance actions, you can use the **OFFSET\_WITH\_CARET** and **RESIZE\_CARET** options.

**RESIZE\_WITH\_CARET** is recommended for scrollable containers, and **OFFSET\_WITH\_CARET** is recommended for non-scrollable containers.

import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';
import { KeyboardAvoidMode } from '@kit.ArkUI';

// Used in UIAbility
onWindowStageCreate(windowStage: window.WindowStage): void {
  // The main window is created. Set a main page for this ability.
  hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

  windowStage.loadContent('pages/Index', (err, data) => {
    let keyboardAvoidMode = windowStage.getMainWindowSync().getUIContext().getKeyboardAvoidMode();
    windowStage.getMainWindowSync().getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.OFFSET\_WITH\_CARET);
    if (err.code) {
      hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
      return;
    }
    hilog.info(0x0000, 'testTag', 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
  });
}

@Entry
@Component
struct CursorAvoid {
  @State caretPosition: number = 600;
  areaController: TextAreaController = new TextAreaController();
  text = 'Most of us compare ourselves with anyone we think is happier — a relative, someone we know a lot,' +
    ' or someone we hardly know. As a result, what we do remember is anything that makes others happy, ' +
    'anything that makes ourselves unhappy,' +
    ' totally forgetting that there is something happy in our own life.\\
    So the best way to destroy happiness is to look at something and focus on even the smallest flaw. ' +
    'It is the smallest flaw that would make us complain. And it is the complaint that leads to us becoming unhappy.\\
    If one chooses to be happy, he will be blessed; if he chooses to be unhappy, he will be cursed. ' +
    'Happiness is just what you think will make you happy.' +
    'Most of us compare ourselves with anyone we think is happier — a relative, someone we know a lot, ' +
    'or someone we hardly know. As a result, what we do remember is anything that makes others happy, ' +
    'anything that makes ourselves unhappy, totally forgetting that there is something happy in our own life.\\
  ';

  build() {
    Scroll() {
      Column() {
        Row() {
          Button('CaretPosition++: ' + this.caretPosition).onClick(() => {
            this.caretPosition += 1;
          }).fontSize(10)
          Button('CaretPosition--: ' + this.caretPosition).onClick(() => {
            this.caretPosition -= 1;
          }).fontSize(10)
          Button('SetCaretPosition: ').onClick(() => {
            this.areaController.caretPosition(this.caretPosition);
          }).fontSize(10)
        }

        TextArea({ text: this.text, controller: this.areaController })
          .width('100%')
          .fontSize('20fp')
      }
    }.width('100%').height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/GsUriVqMTqa42yr4KrzIOA/en-us_image_0000002568684365.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=29FC93622CC3514748B2D1FB431195EDD54479A19F0574A8D9157730E2ADEB3F)

#### FAQs

## How Do I Set a Minimum Number of Lines for TextArea and Make It Expand Automatically?

**Symptom**

You want to set an initial height for a **TextArea** component that displays a minimum number of lines, and have the component expand vertically when the input text exceeds that height.

**Solution**

Set [minLines](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textarea#minlines20) (available since API version 20), or set **height** to **"auto"** and use [constraintSize](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-size#constraintsize) to calculate the height.

import { MeasureUtils } from '@kit.ArkUI';

@Entry
@Component
struct TextExample {
  private textAreaPadding = 12;
  private setMaxLines = 3;
  private resourceManager = this.getUIContext().getHostContext()?.resourceManager;
  // Configure a resource whose name is NormalQuestion\_change and value is a non-null character string in the resources\\base\\element\\string.json file.
  private changeText = this.resourceManager?.getStringByNameSync('NormalQuestion\_change') as string;
  @State fullText: string = this.changeText;
  @State originText: string = this.changeText;
  @State uiContext: UIContext = this.getUIContext();
  @State uiContextMeasure: MeasureUtils = this.uiContext.getMeasureUtils();
  textSize: SizeOptions = this.uiContextMeasure.measureTextSize({
    textContent: this.originText,
    fontSize: 18
  });

  build() {
    Column() {
      TextArea({ text: 'minLines: ' + this.fullText })
        .fontSize(18)
        .width(300)
        .minLines(3)

      Blank(50)

      TextArea({ text: 'constraintSize: ' + this.fullText })
        .fontSize(18)
        .padding({ top: this.textAreaPadding, bottom: this.textAreaPadding })
        .width(300)
        .height('auto')
        .constraintSize({
          // Calculate the minimum height required to display the specified number of lines, including padding.
          // If dynamic font scaling is involved (for example, for aging-friendly design), listen for font size changes and update the calculated height accordingly.
          minHeight: this.textAreaPadding \* 2 +
            this.setMaxLines \* this.getUIContext().px2vp(Number(this.textSize.height))
        })

      Blank(50)
      // Replace $r('app.string.NormalQuestion\_AddInput') with the actual resource file. In this example, the value in the resource file is "Add Input."
      Button($r('app.string.NormalQuestion\_AddInput'))
        .onClick(() => {
          this.fullText += this.changeText;
        })
    }
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .padding({ top: 30 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/naSljgpgSKOWhTrsLsOoTg/en-us_image_0000002568764375.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9E56AEACFECD844F3D4E7EB7440A1175354C53718C8A8E78495B37089B94C507)
