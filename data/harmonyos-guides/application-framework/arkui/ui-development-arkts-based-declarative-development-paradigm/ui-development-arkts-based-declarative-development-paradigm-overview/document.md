# UI Development (ArkTS-based Declarative Development Paradigm) Overview

Powered by the ArkTS-based declarative development paradigm, ArkUI is a simplified, high-performance UI development framework for cross-device applications. It provides the capabilities required for building the application UI, including:

-   **ArkTS**
    
    ArkTS is the preferred programming language for application development. Extending the [TypeScript](https://www.typescriptlang.org/) ecosystem, ArkTS enhances it with capabilities tailored for application development, including declarative UI description, custom components, dynamic UI element extension, state management, and rendering control. State management in ArkTS provides clear page re-render processes and pipes through decorators with different functions. It covers UI component states and application states, allowing for a comprehensive data update and UI rendering mechanism across the application. To learn more about ArkTS, see [Getting Started with ArkTS](../../../../getting-started/learning-arkts/getting-started-with-arkts/document.md).
    
-   **Layout**
    
    Layout defines how components are laid out in the UI. ArkUI offers a diverse array of layout options. Besides the basic layouts, such as linear, stack, flex, and relative, advanced layouts including list, grid, and swiper are available for more complex UI design requirements.
    
-   **Component**
    
    Components are essential elements of the UI, working together to shape the UI. They can be classified as system components provided by ArkUI and custom components defined by developers. The system components include buttons, radio buttons, progress indicators, and text. You can set the rendering effect of these components in method chaining mode. You can combine system components to create custom components. In this way, page components are divided into independent UI units to implement individual creation, development, and reuse of different units on pages, making pages more engineering-oriented.
    
-   **Page routing and component navigation**
    
    You can design the application's UI into multiple functional pages using [NavDestination](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination). These pages are managed in a stack structure, and transitions between them, such as navigating to a new page or going back to the previous one, are handled by the navigation container [Navigation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navigation), enabling functional decoupling within the application.
    
-   **Graphics**
    
    ArkUI offers diversified graphics capabilities, including capabilities to display images in various formats and custom drawing capabilities. By leveraging these capabilities, you can easily bring your custom drawing ideas into reality.
    
-   **Animation**
    
    Apart from animations embedded in components, ArkUI offers additional animation features: attribute animation, explicit animation, transition animation, and animation APIs. You can customize animation tracks by calling the provided animation APIs in addition to using the encapsulated physical models.
    
-   **Interaction event**
    
    Interaction events are important for interactions between the UI and users. ArkUI allows users to interact with your application UI, with support for various universal events and gesture events. Universal events include touch events, mouse events, key events, and focus events. Gesture events accept single gestures (tap, long press, pan, pinch, rotation, and swipe), and a combination of gestures.
    
-   **Customization**
    
    ArkUI offers comprehensive customization capabilities for UI development and personalization: custom combinations, extensions, nodes, and rendering techniques.
    

#### Highlights

-   Simplified and efficient development
    
    -   Simple code: You can describe the UI in pseudo-natural language, without caring about how the framework implements UI drawing and rendering.
    -   Data-driven UI change: This allows you to better focus on your service logic processing. When the UI changes, you do not need to write code for switching between different UIs. Instead, you only need to write the data that causes the UI change and let the framework take over the rest.
    -   Improved development experience: Just code to get the UI developed.
-   High performance
    
    -   Declarative UI frontend and backend layering: The UI backend, constructed using the C++ programming language, provides basic components, layout, animations, interaction events, component state management, and rendering pipelines for the frontend.
    -   Language compiler and runtime optimization: The productivity punch includes unified bytecode, efficient Foreign Function Interface (FFI), ahead-of-time (AOT), engine minimization, and type optimization.
-   Promising ecosystem
    
    ArkUI can gain traction with its relatively neutral and developer-friendly programming language. It can tap on the ecosystems of mainstream languages and advance along an evolutionary path with standards organizations.
    

#### Architecture

**Figure 1** Overall architecture

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/7zUimIGeQyu8Czwu05GLvw/en-us_image_0000002568684115.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B2E1F106D9C12372AFE89A52F508B9F7ABAEC970971AA42E7E60C2766586E3D7)

-   **Declarative UI frontend**
    
    Provides basic language specifications of the UI development paradigm, built-in UI components, layout, and animations, and multiple state management mechanisms, with a wide array of APIs for you to call as required.
    
-   **Language runtime**
    
    Provides the parsing capability for the UI paradigm syntax and allows for cross-language API calls for a high-performance operating environment of the TS language.
    
-   **Declarative UI backend engine**
    
    Provides UI rendering pipelines that are compatible with different development paradigms, multiple basic components, layout calculation, animations, and interaction events, with state management and drawing capabilities.
    
-   **Render engine**
    
    Provides efficient drawing capabilities, which enable rendering instructions collected by the rendering pipeline to be drawn to the screen.
    
-   **Platform adaptation layer**
    
    Provides abstract APIs to connect to different systems, such as system rendering pipelines and lifecycle scheduling.
    

#### Development Process

The table below lists the main tasks involved in UI development with ArkUI.

| Task | Description | Guide |
| :-- | :-- | :-- |
| Get started with ArkTS | Learn the basic syntax, state management, and rendering control scenarios of ArkTS. | 
\- [Basic Syntax Overview](../basic-syntax-of-ui-paradigms/basic-syntax-overview/document.md)

\- [State Management](../ui-paradigm-state-management/state-management-overview/document.md)

\- [Rendering Control](../ui-paradigm-rendering-control/rendering-control-overview/document.md)

 |
| Set component navigation and page routing | Set up navigation between components and implement page routing. | 

\- [Component Navigation (Recommended)](../setting-component-navigation-and-page-routing/component-navigation-recommended/document.md)

\- [Page Routing](../setting-component-navigation-and-page-routing/page-routing-ohos-router-not-recommended/document.md)

 |
| Lay out components | Implement your UI using common layout techniques. | \- [Layout Overview](../component-layouts/layout-overview/document.md) |
| Use lists and grids | Work with list and grid components. | \- [List and Grid Overview](../lists-and-grids/list-and-grid-overview/document.md) |
| Use text | Integrate and manage text components such as text boxes, rich text, and styled strings. | 

\- [Text Display](../using-text/text-display-text-span/document.md)

\- [Text Input](../using-text/text-input-textinput-textarea-search/document.md)

\- [Rich Text](../using-text/rich-text-editing-richeditor/document.md)

\- [Symbol Glyph](../using-text/symbol-glyph-symbolglyph-symbolspan/document.md)

\- [Styled String](../using-text/styled-string-styledstring-mutablestyledstring/document.md)

 |
| Display media | Show media content using media display components. | 

\- [Image Display (Image)](../media-display/image-display-image/document.md)

\- [Video Playback (Video)](../media-display/video-playback-video/document.md)

\- [Creating a Swiper (Swiper)](../media-display/creating-a-swiper-swiper/document.md)

\- [Creating an Arc Carousel Component (ArcSwiper)](../media-display/creating-an-arc-carousel-component-arcswiper-recommended-for-circular-screens/document.md)

 |
| Implement forms and selection | Add user input and selection mechanisms using form components. | \- [Form and Selection Component Overview](../form-selection/form-and-selection-component-overview/document.md) |
| Add components | Use the **XComponent** component for custom rendering and **Progress** indicators. | 

\- [Custom Rendering (XComponent)](../adding-a-component/custom-rendering-xcomponent/document.md)

\- [Progress Indicator (Progress)](../adding-a-component/progress-indicator-progress/document.md)

 |
| Use popup windows | Learn when and how to use popup windows. | 

\- [Dialog Box Overview](../using-popup-windows/dialog-boxes-dialog/dialog-box-overview/document.md)

\- [Menu Overview](../using-popup-windows/using-menus/menu-overview/document.md)

\- [Popup Overview](../using-popup-windows/using-popups/popup-overview/document.md)

\- [Modal Page Overview](../using-popup-windows/binding-modal-pages/modal-page-overview/document.md)

\- [Toast](../using-popup-windows/using-toasts-toast/document.md)

\- [OverlayManager](../using-popup-windows/managing-overlays-overlaymanager/document.md)

 |
| Use graphics | Understand how to display images, draw custom geometry, and make custom graphics on the canvas. | 

\- [Geometric Shape Drawing Overview](../geometric-shapes/geometric-shape-drawing-overview/document.md)

\- [Drawing Custom Graphics Using the Canvas](../using-customization-capabilities/custom-drawing/drawing-custom-graphics-using-the-canvas-canvas/document.md)

 |
| Implement interactions | Implement interactions using basic mechanisms, input device events, and gesture response. | 

\- [Interaction Mechanism Overview](../implementing-interaction-responses/interaction-mechanism-overview/document.md)

\- [Input Devices and Events](../implementing-interaction-responses/input-devices-and-events/document.md)

\- [Adding Gesture Response](../implementing-interaction-responses/implementing-gesture-responses/document.md)

 |
| Use animations | Apply animations to components and pages for various visual effects. | 

\- [Property Animation](../using-animation/property-animation/property-animation-overview/document.md)

\- [Transition Animation](../using-animation/transition-animation/transition-animation-overview/document.md)

\- [Particle Animation](../using-animation/particle-animation/document.md)

\- [Component Animation](../using-animation/component-animation/document.md)

\- [Traditional Curve](../using-animation/animation-curve/traditional-curve/document.md)

\- [Animation Smoothing](../using-animation/animation-smoothing/document.md)

\- [Blur Effect](../using-animation/animation-effects/blur-effect/document.md)

\- [Frame Animation](../using-animation/frame-animation-ohos-animator/document.md)

 |
| Use customization capabilities | Learn the basic concepts of customization capabilities and how to apply them. | 

\- [Custom Composition](../using-customization-capabilities/custom-composition/document.md)

\- [Custom Node](../using-customization-capabilities/custom-nodes/custom-node-overview/document.md)

\- [Custom Extension](../using-customization-capabilities/modifier/custom-extension-capability-overview/document.md)

 |
| Implement UI internationalization | Implement an internationalized application UI, including resource configuration and support for right-to-left (RTL) layouts. | \- [Implementing UI Internationalization](../implementing-ui-internationalization/document.md) |
| Implement accessibility and aging-friendly support | Implement accessibility features and aging-friendly adaptations. | 

\- [Accessibility supported](../implementing-accessibility-and-aging-friendly-design/supporting-accessibility/document.md)

[Supporting Aging-Friendly Design](../implementing-accessibility-and-aging-friendly-design/supporting-aging-friendly-designsupporting-aging-friendly-design/document.md)

 |
| Set the theme | Explore application-level and page-level theme setting capabilities. | 

\- [Implementing Dark and Light Mode Adaptation](../setting-the-theme/implementing-dark-and-light-mode-adaptation/document.md)

\- [Configuring In-Application Theme Skinning](../setting-the-theme/configuring-in-application-theme-skinning/document.md)

 |
| Utilize UI contextual capabilities | Use **UIContext** APIs to access instance-bound objects and launch atomic services in full-screen mode. | 

\- [Using the UI Context API for UI Operations](../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md)

\- [Atomic Service Full Screen Launch Component](../ui-scene-based-capabilities/using-embedded-components/atomic-service-full-screen-launch-component-fullscreenlaunchcomponent/document.md)

 |

#### General Rules

-   **Default Unit**
    
    The default unit for input parameters representing length is vp, which means that input parameters of number type, as well as the number units in [Length](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#length) and [Dimension](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#dimension10) types, are in vp.
    
-   **Abnormal Value Processing**
    
    If the input parameter is **undefined**, **null**, or an invalid value, the following processing rules apply:
    
    (1) If a default value is specified for the parameter, it is used.
    
    (2) If no default value is specified for the parameter, the property or API associated with that parameter is ineffective.
