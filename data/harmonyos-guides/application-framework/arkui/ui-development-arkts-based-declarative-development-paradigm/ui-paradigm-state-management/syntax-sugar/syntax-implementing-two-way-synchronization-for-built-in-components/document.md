# $$ Syntax: Implementing Two-Way Synchronization for Built-in Components

The **$$** operator provides a TypeScript variable by-reference to a built-in component so that the variable's value and the component's internal state are kept in sync.

The specific meaning of "internal state" varies by component. For example, for the [TextInput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput) component, it refers to the **text** parameter.

#### Usage Rules

-   Currently, **$$** supports variables of basic types. When such variables are decorated with state management V1 decorators such as [@State](../../state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md), [@Link](../../state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md), [@Prop](../../state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), and [@Provide](../../state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), or state management V2 decorators such as [@Local](../../state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md), changes in variable values will trigger UI updates.
    
-   Components supported by **$$** are listed below.
    
    | Component | Parameter/Attribute | Initial API Version |
    | :-- | :-- | :-- |
    | [Checkbox](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-checkbox) | select | 10 |
    | [CheckboxGroup](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-checkboxgroup) | selectAll | 10 |
    | [DatePicker](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-datepicker) | selected | 10 |
    | [TimePicker](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-timepicker) | selected | 10 |
    | [MenuItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-menuitem) | selected | 10 |
    | [Panel](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-panel) | mode | 10 |
    | [Radio](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-radio) | checked | 10 |
    | [Rating](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-rating) | rating | 10 |
    | [Search](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-search) | value | 10 |
    | [SideBarContainer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-sidebarcontainer) | showSideBar | 10 |
    | [Slider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-slider) | value | 10 |
    | [Stepper](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-stepper) | index | 10 |
    | [Swiper](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-swiper) | index | 10 |
    | [Tabs](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs) | index | 10 |
    | [TextArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textarea) | text | 10 |
    | [TextInput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput) | text | 10 |
    | [TextPicker](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textpicker) | selected, value | 10 |
    | [Toggle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-toggle) | isOn | 10 |
    | [AlphabetIndexer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-alphabet-indexer) | selected | 10 |
    | [Select](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-select) | selected, value | 10 |
    | [BindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet) | isShow | 10 |
    | [BindContentCover](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-modal-transition#bindcontentcover) | isShow | 10 |
    | [Refresh](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-refresh) | refreshing | 8 |
    | [GridItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-griditem) | selected | 10 |
    | [ListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-listitem) | selected | 10 |
    

#### Example

This example demonstrates two-way data binding using the **$$** operator with the **text** parameter of the [TextInput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput) component.

// xxx.ets
@Entry
@Component
struct TextInputExample {
  @State text: string = '';
  controller: TextInputController = new TextInputController();

  build() {
    Column({ space: 20 }) {
      Text(this.text)
      TextInput({ text: $$this.text, placeholder: 'input your word...', controller: this.controller })
        .placeholderColor(Color.Grey)
        .placeholderFont({ size: 14, weight: 400 })
        .caretColor(Color.Blue)
        .width(300)
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/4AzOnelMQTqDKjzA-jPQyw/en-us_image_0000002568684185.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061908Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ABA75A0C25F97709EF84AA022A36DF94340F219254CE5F10806833EE0840E66D)
