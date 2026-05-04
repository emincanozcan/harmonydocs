# Overview of Inter-Thread Communication Objects

In multithreaded concurrency scenarios, such as creating background threads via TaskPool or Worker, data interaction between different threads is necessary. Due to memory isolation between threads, inter-thread communication objects must implement value copying or memory sharing through serialization.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/xsFsiuVSRkOuke6th51TVw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061923Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E5600982FB4E0FFCB40ECF9D05AFF88901A6859CC0AF8E5BE2967A885CA289EE)

-   A maximum of 16 MB data can be serialized at a time.
-   Serialization does not support complex types decorated with decorators such as [@State](../../../../../arkui/ui-development-arkts-based-declarative-development-paradigm/ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md), [@Prop](../../../../../arkui/ui-development-arkts-based-declarative-development-paradigm/ui-paradigm-state-management/state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), and [@Link](../../../../../arkui/ui-development-arkts-based-declarative-development-paradigm/ui-paradigm-state-management/state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md).

Currently, ArkTS supports the following types of objects for inter-thread communication:

-   [Regular objects](../regular-object/document.md): ArkTS supports direct passing of basic data types and custom objects (which must comply with serialization specifications).
-   [ArrayBuffer objects](../arraybuffer-object/document.md): used for efficient transmission of binary data, suitable for large segments of contiguous memory data (such as image or audio raw data).
-   [SharedArrayBuffer objects](../sharedarraybuffer-object/document.md): ArkTS supports shared memory across multiple threads, allowing direct access to the same memory area between threads, enhancing data transfer efficiency.
-   [Transferable objects (NativeBinding objects)](../transferable-object-nativebinding-object/document.md): ArkTS supports transferring object ownership across threads (such as file descriptors and graphics resources), after which the original thread no longer has access rights.
-   [Sendable objects](../sendable-object/overview-of-sendable-objects/document.md): Objects that comply with the ArkTS language specification and can be shared, must be marked with the [@Sendable decorator](../sendable-object/overview-of-sendable-objects/document.md#sendable-decorator) and meet Sendable constraints. For details, see [Usage Rules and Constraints for Sendable](../sendable-object/usage-rules-and-constraints-for-sendable/document.md).
