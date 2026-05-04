# Custom Extension Capability Overview

The ArkUI framework offers a range of custom extension capabilities that enable the enhancement and customization of UI components in a way that is decoupled from the UI. With these capabilities, known as modifiers, you can quickly adjust the appearance and behavior of UI components without changing the underlying implementation of UI components. The available modifiers include [AttributeModifier](../attribute-modifier-attributemodifier/document.md), [GestureModifier](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-gesture-modifier#gesturemodifier-1), and [ContentModifier](../content-modifier-contentmodifier/document.md). Among them, [AttributeModifier](../attribute-modifier-attributemodifier/document.md) and [AttributeUpdater](../attribute-updater-attributeupdater/document.md) specifically enable attribute configuration through custom classes. This expands the implementation methods for attribute settings and supports combination with the standard component attribute setting methods. For example, you can use custom extensions to handle specific logic or complex interactions, while using the standard component setting method to manage simple static attributes.

#### AttributeModifier

**AttributeModifier** allows dynamic attribute modification through **Modifier** objects, overcoming the limited use cases of the [@Styles](../../../basic-syntax-of-ui-paradigms/component-extension/styles-decorator-defining-reusable-component-styles/document.md) and [@Extend](../../../basic-syntax-of-ui-paradigms/component-extension/extend-decorator-defining-extended-component-styles/document.md) decorators in declarative syntax. When compared to @Styles and @Extend, **AttributeModifier** provides superior capabilities and flexibility. As it continues to evolve to encompass a full spectrum of attribute and event settings, **AttributeModifier** is the preferred choice for implementation.

#### AttributeUpdater

As a special type of **AttributeModifier**, **AttributeUpdater** not only inherits all the functionality of **AttributeModifier** but also extends its capabilities by allowing access to the attribute object. By using the attribute object, you can update specific attributes without relying on state variables. With **AttributeUpdater**, you can implement custom update strategies, further improving the performance of attribute updates.

#### ContentModifier

**ContentModifier** provides the capability to customize the content area of a component. This is useful when you need to tailor the content area of a component, for example, displaying a star icon inside a **CheckBox** component.
