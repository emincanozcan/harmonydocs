# Basic Syntax Overview

With a basic understanding of the ArkTS language, let's examine its structural composition through a practical example.

The following demonstration shows a text element that changes from **Hello World** to **Hello ArkUI** when a button is clicked.

**Figure 1** Example

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/2a25Sx76T52n94RDH0tLNQ/en-us_image_0000002568764125.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0FE7C7C08245AB90281D22BA66855F5546BCD9C75083EDB76B7C79F1E70CAB6)

In this example, the basic composition of ArkTS is as follows.

**Figure 2** Basic composition of ArkTS

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/xtSXHuVTSmyNX9fnSfEXmg/en-us_image_0000002537764400.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2CBB2F0BDB691FF75607503AB4EDA61D3ACA22BA5CAB93EA7F2E8FAD54CFA62)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ihM6XiqsT8CaCWPtxyyOWA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=93B68F90D194DF3043A08E517784C28AFA3F7D82F66C5A1DF08DE30FF80B7F69)

Custom variables must not share names with universal attributes or events.

-   Decorator: design pattern used to decorate classes, structs, methods, and variables to assign special meanings to them. In the preceding figure, the [@Component](../custom-components/creating-a-custom-component/document.md#component) decorator marks a custom component, the [@Entry](../custom-components/creating-a-custom-component/document.md#entry) decorator indicates that the custom component is an entry component, and the [@State](../../ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md) decorator indicates the state variables in the component, whose changes trigger UI re-renders.
    
-   [UI description](../declarative-ui-description/document.md): declarative description of the UI structure, such as the code block of **build()**.
    
-   [Custom component](../custom-components/creating-a-custom-component/document.md): reusable UI unit that can be used with other components, such as the **struct Hello** decorated by @Component.
    
-   Built-in component: default basic or container component preset in ArkTS, which can be directly invoked, such as **Column**, **Text**, **Divider**, and **Button** components in the sample code.
    
-   [Attribute method](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-component-general-attributes): chainable method for configuring a component attribute, such as **fontSize()**, **width()**, **height()**, and **backgroundColor()**.
    
-   [Event method](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-component-general-events): chainable method for defining interaction logic, for example, **onClick()** for the **Button** component.
    

ArkTS introduces several advanced syntax features designed to improve developer productivity and code maintainability.

-   [@Builder](../component-extension/builder-decorator-custom-builder-function/document.md)/[@BuilderParam](../component-extension/builderparam-decorator-referencing-the-builder-function/document.md): specialized mechanism for encapsulating UI descriptions, enabling fine-grained reuse of UI descriptions.
    
-   [@Extend](../component-extension/extend-decorator-defining-extended-component-styles/document.md)/[@Styles](../component-extension/styles-decorator-defining-reusable-component-styles/document.md): decorator that extends built-in components and encapsulates attribute styles to combine built-in components more flexibly.
    
-   [stateStyles](../component-extension/statestyles-applying-polymorphic-styles/document.md): feature that implements polymorphic styles that dynamically adapt to a component's internal state.
