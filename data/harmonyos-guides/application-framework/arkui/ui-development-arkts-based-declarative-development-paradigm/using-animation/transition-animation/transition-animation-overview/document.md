# Transition Animation Overview

Transition animations are used to apply animation effects to components that are about to appear or disappear. Components that are always displayed should use the property animation (arkts-attribute-animation-overview.md). Transition animations aim to simplify the management of disappearing components. If you use property animations to implement component transitions, you need to manually delete the component nodes in the animation completion callback. In addition, the nodes that have been deleted before the animation ends may appear again. Therefore, you need to add the logic for checking the node status in the callback.

There are several types of transition animations:

-   [Enter/Exit transition](../enter-exit-transition/document.md): used on appearing and disappearing components. It is a basic type of transition.
    
-   [Modal transition](../modal-transition/document.md): achieved by a modal – a view that appears on top of the current view while the current view remains. The dialog box is a typical type of modal.
    
-   [Shared element transition](../shared-element-transition/document.md): achieved by animating the size and position between styles of the same or similar elements during page switching.
    
-   [Rotation transition animation](../rotation-transition-animation/document.md): designed to create seamless visual transitions when the screen display orientation changes. There are two approaches to choose from: [rotation transition animation with layout switching](../rotation-transition-animation/document.md#rotation-transition-animation-with-layout-switching) and [rotation transition animation with opacity changing](../rotation-transition-animation/document.md#rotation-transition-animation-with-opacity-changing).
    
-   [Page transition animation](../page-transition-animation-not-recommended/document.md): achieved by customizing the page transition effects through the **pageTransition** API. To achieve a better transition effect, you are advised to use the [navigation transition](../../../setting-component-navigation-and-page-routing/component-navigation-recommended/document.md) and [modal transition](../modal-transition/document.md).
    
-   [Navigation transition](../../../setting-component-navigation-and-page-routing/component-navigation-recommended/document.md): The route transition mode of the page corresponds to the animation effect when one page disappears and another page appears. For example, the level-1 menu of the setting application is switched to the level-2 page.
