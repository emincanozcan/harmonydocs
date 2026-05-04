# Custom Node Overview

Custom nodes in the ArkUI framework are node objects that provide basic capabilities of underlying entity nodes through APIs, and can be mixed and displayed with built-in components. The attachment and display of custom nodes depend on [custom placeholder nodes](../custom-placeholder-nodes/document.md). There are three types of custom nodes: [FrameNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode), [RenderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode), and [BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode). The FrameNode represents a single custom component node, the RenderNode represents a streamlined render node, and the BuilderNode provides the capability to create and update built-in components and component trees.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Joc8-68zTHmf0hlCOeyUdw/en-us_image_0000002568684541.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BE17E4BC947D35795C6ADD0595F13EB801E0604885DAACCFC99EC2EF65AACD77)

#### Basic Concepts

-   [Built-in component](../../../ui-development-arkts-based-declarative-development-paradigm-overview/document.md): component provided directly by ArkUI. Components are essential elements of the UI, working together to shape the UI.
    
-   Entity node: The system maintains a component tree internally to process the logic of component attribute settings and lifecycle. Nodes on the component tree are entity nodes. Custom nodes you obtain or create in TypeScript are essentially frontend objects that hold references to the corresponding entity nodes.
    
-   Custom node: node created using the APIs provided by ArkUI. Custom nodes include custom component nodes (FrameNode), custom render nodes (RenderNode), custom declarative nodes (BuilderNode), and [ComponentContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-componentcontent).
    

#### Constraints and Limitations

-   **Single parent per node**: When using custom node-related capabilities, it must be ensured that each node has only one parent node at any given time. If the same node serves as a child of multiple parent nodes, issues such as abnormal event response, abnormal content display, abnormal positioning, or stability problems may occur.
    
-   **Avoid mesh or ring structures**: When using custom node-related capabilities, avoid mounting the node tree into a mesh or ring structure. For example, mutual referencing between parent and child nodes can create a ring structure, while a child node with multiple parents can create a mesh structure.
    

#### Custom Placeholder Nodes

Custom placeholder nodes, acting as built-in components, provide anchors for custom nodes in the built-in component tree, thereby allowing for a mixed display of custom nodes and built-in components.

#### Custom Component Node (FrameNode)

FrameNode represents the entity node of a component, with two main capabilities:

-   Fully custom node: offers full customization, including custom measurement, layout, and rendering, with support for dynamically adding and removing nodes, setting universal attributes, and configuring event callbacks. It is suitable for scenarios where there is no built-in rendering engine and reliance on the system's layout, event, animation, rendering, and other capabilities is needed. Nodes created through the [constructor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#constructor) of FrameNode or via node creation methods of [typeNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#typenode12) (such as [createNode('Text')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#createnodetext12), [createNode('Column')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#createnodecolumn12), and [createNode('Row')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#createnoderow12)) are classified as fully custom nodes.
    
-   Built-in component proxy node: provides proxy capabilities for built-in components, enabling traversal of the node tree. By using FrameNodes within the component tree, you can navigate the entire tree and access component information or register additional event listeners. This is useful for combining seamless listening APIs to implement services such as tracking, advertising SDKs, and mid-end DFX. FrameNode objects returned through FrameNode query APIs (such as [getChild](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getchild12), [getParent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getparent12), [getNextSibling](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getnextsibling12), and [getAttachedFrameNodeById](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getattachedframenodebyid12)) are classified as built-in component proxy nodes if they are not fully custom nodes.
    

#### Custom Render Node (RenderNode)

The RenderNode, as a lightweight rendering node, only provides capabilities for setting rendering-related properties, custom drawing content, and node operations. It is suitable for custom scenarios that rely solely on the system's rendering and animation capabilities.

#### Custom Declarative Node (BuilderNode)

The BuilderNode uses a stateless UI method, the [global custom builder function](../../../basic-syntax-of-ui-paradigms/component-extension/builder-decorator-custom-builder-function/document.md#global-custom-builder-function), which is decorated by @Builder, to generate a component tree where the nodes are built-in components. It is suitable for scenarios where a specific built-in component tree needs to be created based on the system capabilities for a mixed display with other custom nodes. Compared to built-in components, the BuilderNode offers the advantage of pre-creation and enables the control over the initiation of the creation process. Because it holds the actual node objects, the BuilderNode facilitates the synchronous reuse of nodes, and by combining with placeholder nodes, it can leverage FrameNodes and RenderNodes for display positioning.

#### Setting Custom Node Cross-Language Attributes

ArkUI supports creating imperative nodes using the ArkTS language on the frontend, that is, FrameNodes. It also allows for creating imperative nodes using the C language on the native side, and both types of nodes can be used together to build pages. For this scenario, ArkUI provides cross-language attribute setting for imperative nodes, meaning nodes created with ArkTS can have their attributes set on the native side, and nodes created in C can have their attributes set in ArkTS.
