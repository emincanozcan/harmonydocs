# Component Extension Overview

ArkUI provides a streamlined code solution through the @Builder decorator. This decorator not only simplifies UI development through modular encapsulation, but also extends to include @BuilderParam decorator, @LocalBuilder decorator, and wrapBuilder, forming a comprehensive system for reusable UI structures.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/WTauKNA8QVK339DlSncn0A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BE3CDE19E3E716DAB1A9F3EB0E2EDE363253D55E2DC04B9BF81DA63D7E1705FB)

The @Builder decorator serves as the foundation for @BuilderParam, @LocalBuilder, and wrapBuilder.

#### @Builder Decorator

The [@Builder decorator](../builder-decorator-custom-builder-function/document.md) is specifically designed for creating modular, reusable UI structures. It prohibits the definition of state variables and invocation of component lifecycle methods within its scope, supporting only data interaction with callers through parameters.

#### @LocalBuilder Decorator

When using @Builder for inter-component data transfer, note that component hierarchy relationships may conflict with state management parent-child relationships. To address this specific issue, the framework provides the [@LocalBuilder decorator](../localbuilder-decorator-maintaining-component-relationships/document.md).

#### @BuilderParam Decorator

When multiple scenarios share the same @Builder function but require scenario-specific extensions (similar to slot placeholder mechanisms), the [@BuilderParam decorator](../builderparam-decorator-referencing-the-builder-function/document.md) can be used to receive and encapsulate @Builder functions.

#### wrapBuilder

When pages contain multiple global @Builder functions with different UI structures, you may face significant maintenance challenges. The framework provides the [wrapBuilder](../wrapbuilder-encapsulating-global-builder/document.md) mechanism to simplify code maintenance in such scenarios.
