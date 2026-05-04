# Improving User Experience of Screen Reader

Screen Reader helps visually impaired people use mobile devices to obtain information on the screen or UI through voice output. Since visually impaired users cannot directly perceive and understand the UI through vision, they tend to perform operations on the device by touching the screen or using gestures, and understand the UI information and potential interaction functions through screen reading. Therefore, enabling users to quickly and accurately perceive UI content and perform correct interaction is the key to accessibility capability development. The process is as follows: A visually impaired user makes a UI object gain focus through a gesture, the system reads the content and function of the object, and the user double-touches the screen to touch or select the object.

Comply with the following principles during development:

1.  Ensure that visually impaired users can be quickly guided to all valid UI objects on the screen in a logical sequence by using gestures.
2.  Ensure that the users receive appropriate voice reading feedback about the currently focused UI object. The reading content should clearly and concisely notify the users of the content, functions, and available operations of the UI object.

You can set accessibility attributes and events for components during development.

Available accessibility attributes:

-   **accessibilityLevel(value: string)**: determines whether the current node can be identified by the accessibility service.
-   **accessibilityGroup(value: boolean)**: sets an accessibility group. If the value is **true**, the component and all its child components can be selected as a whole. (By default, ArkUI traverses all child nodes in pre-order, combines the text of the nodes, and assigns the text to the **text** attribute of the current node.)
-   **accessibilityText(value: string\[text: Resource\])**: sets the accessibility text. The priority of the accessibility text is higher than that of the normal text. Multi-language support is required.
-   **accessibilityDescription(value: string\[description: Resource\])**: sets an accessibility reminder. The reporting priority of the accessibility reminder is higher than that of the default beginner reminder. Multi-language support is required.
-   **accessibilityVirtualNode(builder: CustomBuilder)**: sets an accessibility virtual child node.

Available accessibility events:

-   **requestFocusForAccessibility**: If the component with the current focus disappears or is hidden, the focus needs to be set to a new position.
-   **announceForAccessibility**: After the important content on the UI changes dynamically, the changed content needs to be read aloud in real time.

-   **[Screen Reading Scenarios with Content Specified](screen-reading-scenarios-with-content-specified/document.md)**  
    
-   **[Scenarios Where the Screen Reading Focus Is Disabled](scenarios-where-the-screen-reading-focus-is-disabled/document.md)**  
    
-   **[Multi-dimensional Nesting Scenarios](multi-dimensional-nesting-scenarios/document.md)**  
    
-   **[Multi-Component Scenarios](multi-component-scenarios/document.md)**  
    
-   **[Button-annotated Scenarios](button-annotated-scenarios/document.md)**  
    
-   **[Screen Reading Scenarios of Illustrations/Videos/Animations](screen-reading-scenarios-of-illustrations-videos-animations/document.md)**  
    
-   **[Scenarios Involving Dynamically Changed Content](scenarios-involving-dynamically-changed-content/document.md)**  
    
-   **[Scenarios Involving Component Status Changes](scenarios-involving-component-status-changes/document.md)**  
    
-   **[Operating Error Scenarios](operating-error-scenarios/document.md)**  
    
-   **[Multilingual Scenarios](multilingual-scenarios/document.md)**  
    
-   **[Scenarios Involving Component Relocation](scenarios-involving-component-relocation/document.md)**  
    
-   **[Scenarios Where a New Focus Position Is Set](scenarios-where-a-new-focus-position-is-set/document.md)**
