# OpenGL ES

#### Service Process

The following figure shows the service process of frame generation using OpenGL ES, where the system sends predicted frames for display.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/n5f08yFVTViGdVynHoltoA/en-us_image_0000002423154598.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=69EABF9CF66091451A2AB87CFC6531ED45642BAA788C17DCDBC75530B6C34ADE)

1.  A user enters a game scene suitable for frame generation.
2.  The game app calls the [HMS\_FG\_CreateContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga58e6b601cc4a7e8f0208d4f10f16c7e5) API to create a frame generation context instance. If the frame generation context instance fails to be created, the operation of providing current frame information in step 6 does not need to be performed. Instead, just render and display real frames one by one.
3.  The game app calls APIs to set attributes of the frame generation context instance. For example, the game app calls [HMS\_FG\_SetAlgorithmMode\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga79cc36ec768553a6560d1c553ef83c3b) (mandatory) to set the frame generation algorithm mode (selecting the interpolation mode) and calls other related APIs as required.
4.  The game app calls [HMS\_FG\_SetIntegrationMode\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section291123211916) (mandatory) to set the integration information [FG\_IntegrationInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_f_g___intergration_info) (selecting the system display mode). When the system display mode is selected, the game app can also call [HMS\_FG\_SetUiPredictionEnabled\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section41231648141914) (optional) to enable the UI prediction function and call [HMS\_FG\_SetTargetFps\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section19112185207) (optional) to set the target frame rate for frame generation. If the UI prediction function is disabled, a predicted frame will reuse the UI of the previous frame for display.
5.  The game app calls the [HMS\_FG\_Activate\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gaa5f1d5b98694100aa3e3dbb4c99ac23a) API to activate the frame generation context instance.
6.  The game app renders a real frame and then calls the [HMS\_FG\_Dispatch\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gab135a0f59582d168d461ef115423cfb4) API, passing the color, depth, and camera matrix information about the real frame, to generate a predicted frame.
7.  The game app completes UI drawing and sends the real frame for display.
8.  The user exits the game scene suitable for frame generation.
9.  The game app calls the [HMS\_FG\_DestroyContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga8c61d12e9e4c8f7e95bed76006ee3335) API to destroy the frame generation context instance and release memory resources.

#### Development Procedure

The following describes an example of using the OpenGL ES graphics API for frame generation, where the system sends predicted frames for display.

1.  Configure the metadata. Declare metadata in the **module.json5** file of the app to support the system display mode.
    
    {
        "module": {
    	// Other configuration items.
    	// ...
            "metadata": \[
                {
                    "name": "GraphicsAccelerateKit\_FusionAware",
                    "value": "GLES"
                }
            \]
        }
    }
    
2.  Include the Graphics Accelerate Kit frame generation header file **frame\_generation\_gles.h**.
    
    // Include the frame generation header file **frame\_generation\_gles.h**.
    #include <graphics\_game\_sdk/frame\_generation\_gles.h>
    
3.  Call the [HMS\_FG\_CreateContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga58e6b601cc4a7e8f0208d4f10f16c7e5) API to create a frame generation context instance. If **nullptr** is returned, it indicates that the frame generation context instance fails to be created or the current device does not support the frame generation function.
    
    // Create a frame generation context instance.
    FG\_Context\_GLES\* context\_ = HMS\_FG\_CreateContext\_GLES();
    if (context\_ == nullptr) {
        return false;
    }
    
4.  Call APIs to set attributes of the context instance. Set the frame generation algorithm mode to interpolation and select the system display mode.
    
    // Initialize the error code of frame generation API calls.
    FG\_ErrorCode errorCode = FG\_SUCCESS;
    
    // Frame generation algorithm mode.
    FG\_AlgorithmModeInfo aInfo{};
    aInfo.predictionMode = FG\_PREDICTION\_MODE\_INTERPOLATION;                  // Interpolation mode.
    aInfo.meMode = FG\_ME\_MODE\_BASIC;                                          // Basic motion estimation mode.
    errorCode = HMS\_FG\_SetAlgorithmMode\_GLES(context\_, &aInfo);               // \[Mandatory\] Set the frame generation algorithm mode.
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // Integration information for predicted frame generation.
    FG\_IntegrationInfo integrationInfo {};
    integrationInfo.presentMode = FG\_PRESENT\_BY\_SYSTEM;                       // Mode for sending predicted frames for display.
    integrationInfo.textureCachedByGame = false;                              // Indicates whether the game buffers the input color texture and depth texture. If yes, the system will not create additional copies for prediction. The default value is **false**.
    integrationInfo.needFlipInputColor = false;                               // Indicates whether the color texture needs to be flipped. The default value is **false**.
    integrationInfo.needFlipOutputColor = false;                              // Indicates whether a predicted frame needs to be flipped. The default value is **false**.
    // \[Optional\] Set the integration information for predicted frame generation.
    errorCode = HMS\_FG\_SetIntegrationMode\_GLES(context\_, &integrationInfo);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // Call other related APIs for configuration.
    // ...
    
    // \[Optional\] Set whether to enable the UI prediction function. This function takes effect only for the system display mode. It is invalid for the game display mode. If this API is not called, the default value **false** is used and a predicted frame will reuse the UI of the previous frame for display.
    errorCode = HMS\_FG\_SetUiPredictionEnabled\_GLES(context\_, false);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // \[Optional\] Set the target frame rate for frame generation. The setting takes effect only for the system display mode and after the game is released. It is invalid for the game display mode. If this API is not called, the frame rate is not limited by default but depends on the game rendering frame rate.
    errorCode = HMS\_FG\_SetTargetFps\_GLES(context\_, 60);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
5.  Call the [HMS\_FG\_Activate\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gaa5f1d5b98694100aa3e3dbb4c99ac23a) API to activate the frame generation context instance.
    
    // Activate the frame generation context instance.
    errorCode = HMS\_FG\_Activate\_GLES(context\_);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
6.  During game running, buffer the color, depth, and camera matrix information for real frame rendering. During predicted frame rendering, call the [HMS\_FG\_Dispatch\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gab135a0f59582d168d461ef115423cfb4) API, passing the attributes of the real frame, to generate a predicted frame. The game sends the current real frame for display, while the system sends the predicted frame for display between the current real frame and the previous real frame.
    
    // Struct for setting frame generation attributes.
    FG\_DispatchDescription\_GLES dispatchDescriptionData\_ {
        .inputColor = 0U, 
        .inputDepthStencil = 0U, 
        .viewProj{}, 
        .invViewProj{}, 
        .outputColor = 0U
    };
    
    // Variable declaration.
    uint32\_t inputColor = 0;
    uint32\_t inputDepthStencil = 0;
    FG\_Mat4x4 preViewProj;
    FG\_Mat4x4 preInvViewProj;
    
    // Frame loop.
    while (true) {
        // Real frame rendering phase.            
        // Draw the real frame.
        // ...
    
        // Draw the UI.
        // ...
    
        // Render the game scene to obtain the current real frame. Buffer its color, depth, and camera matrix information for generating the next predicted frame.
        // ...
    
        // Predicted frame rendering phase.    
        // Pass the color buffer index of the previous real frame.
        dispatchDescriptionData\_.inputColor = inputColor;
        // Pass the depth stencil buffer index of the previous real frame.
        dispatchDescriptionData\_.inputDepthStencil = inputDepthStencil;
        // Pass the view projection matrix of the previous real frame.
        dispatchDescriptionData\_.viewProj = preViewProj;
        // Pass the inverse view projection matrix of the previous real frame.
        dispatchDescriptionData\_.invViewProj= preInvViewProj;
    
        // \[Optional\] When the translation component of the view projection matrix is very large, the extended camera attribute information can be provided for more accurate frame generation.
        FG\_PerFrameExtendedCameraInfo info;
        errorCode = HMS\_FG\_SetExtendedCameraInfo\_GLES(context\_, &info);
    
        // Generate a predicted frame and update the memory of the predicted frame buffer.
        errorCode = HMS\_FG\_Dispatch\_GLES(context\_, &dispatchDescriptionData\_);
        switch (errorCode) {
            case FG\_SUCCESS:
                // A predicted frame is successfully generated.
                break;
            case FG\_COLLECTING\_PREVIOUS\_FRAMES:
                // If the number of input real frames does not reach the fixed threshold, no predicted frame will be generated. This error code is returned when the number of input real frames is less than 2 in basic interpolation mode, and you do not need to perform predicted frame display.
                break;
            default:
                // Failed to generate a predicted frame.
                break;
        }
    
        // Send the real frame for display.
        // ...
    }
    
7.  Call the [HMS\_FG\_DestroyContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga8c61d12e9e4c8f7e95bed76006ee3335) API to destroy the frame generation context instance and release memory resources.
    
    // Destroy the frame generation context instance and release memory resources.
    errorCode = HMS\_FG\_DestroyContext\_GLES(&context\_);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
