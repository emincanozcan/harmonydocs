# Input Devices and Events

Different input devices generate distinct types of basic events, which are triggered only when users interact with specific hardware or tools. These events can be categorized based on the source device and the tool used to initiate the interaction.

-   Input device (source type): hardware that produces low-level input events, such as a touchscreen, mouse, touchpad, keyboard, or joystick.
-   Input tool (source tool): physical tool used to interact with the input device. For example, a finger or stylus can generate touch events on a touchscreen.

In many cases, the input device and tool may be the same. For example, the mouse and keyboard serve as both the device and the tool.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/HpoA3ugUTz6aqrRFLH7oBQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C711B3250B31E02A9EC0FFE7C1F4355A666349C3FE3AB60B2DEDDA5B40F29E08)

For most interaction scenarios, it is recommended that you use the gesture system rather than handling raw input events directly. Gestures abstract away device-specific differences and provide a unified interaction model.

[Touchscreen input events](handling-touchscreen-input-events/document.md): covers touch interactions from touchscreen devices.

[Mouse input events](handling-mouse-input-events/document.md): explains mouse-generated events and usage patterns.

[Touchpad input events](handling-touchpad-input-events/document.md): explains touchpad-generated events and usage patterns.

[Keyboard input events](handling-keyboard-input-events/document.md): explains keyboard-generated events and usage patterns.

[Crown input events](handling-crown-events/document.md): explains crown-generated events and usage patterns.

-   **[Handling Touchscreen Input Events](handling-touchscreen-input-events/document.md)**  
    
-   **[Handling Mouse Input Events](handling-mouse-input-events/document.md)**  
    
-   **[Handling Touchpad Input Events](handling-touchpad-input-events/document.md)**  
    
-   **[Handling Keyboard Input Events](handling-keyboard-input-events/document.md)**  
    
-   **[Handling Crown Events](handling-crown-events/document.md)**
