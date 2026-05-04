# Vulkan

#### Service Process

The following figure shows the service process of frame generation using Vulkan, where the system sends predicted frames for display.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/1L9VSPcMT--AGeWIFuPAvg/en-us_image_0000002456713289.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=013A4A638A20DCBE2138A0DC5FFDE43E38F3164F7F7223032C7FAC9B057082C7)

1.  A user enters a game scene suitable for frame generation.
2.  The game app calls the [HMS\_FG\_CreateContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gac39606d03c25d898c656ab6973bb54f3) API to create a frame generation context instance. If the frame generation context instance fails to be created, the operation of providing current frame information in step 6 does not need to be performed. Instead, just render and display real frames one by one.
3.  The game app calls APIs to set attributes of the frame generation context instance. For example, the game app calls [HMS\_FG\_SetAlgorithmMode\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga9262d0cde377603a6ccc1239095be917) (mandatory) to set the frame generation algorithm mode (selecting the interpolation mode) and calls other related APIs as required.
4.  The game app calls [HMS\_FG\_SetIntegrationMode\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section1557174711191) (optional) to set the integration information [FG\_IntegrationInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_f_g___intergration_info) (selecting the system display mode). When the system display mode is selected, the game app can also call [HMS\_FG\_SetUiPredictionEnabled\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section9619114861914) (optional) to enable the UI prediction function and call [HMS\_FG\_SetTargetFps\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section655214195204) (optional) to set the target frame rate for frame generation. If the UI prediction function is disabled, a predicted frame will reuse the UI of the previous frame for display.
5.  The game app calls the [HMS\_FG\_Activate\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6871faa08ebf19d380301cf400c086a8) API to activate the frame generation context instance.
6.  The game app renders a real frame and then calls the [HMS\_FG\_Dispatch\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga21f86a194e72e99dd54fd39080385a37) API, passing the color, depth, and camera matrix information about the real frame, to generate a predicted frame.
7.  The game app completes UI drawing and sends the real frame for display.
8.  The user exits the game scene suitable for frame generation.
9.  The game app calls the [HMS\_FG\_DestroyContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6be707669124e0bb6e5d61c2e24043be) API to destroy the frame generation context instance and release memory resources.

#### Development Procedure

The following describes an example of using the Vulkan graphics API for frame generation, where the system sends predicted frames for display.

1.  Configure the metadata. Declare metadata in the **module.json5** file of the app to support the system display mode.
    
    {
        "module": {
             // Other configuration items.
             // ...
            "metadata": \[
                {
                    "name": "GraphicsAccelerateKit\_FusionAware",
                    "value": "Vulkan"
                }
            \]
        }
    }
    
2.  Include the Graphics Accelerate Kit frame generation header file **frame\_generation\_vk.h**.
    
    // Include the frame generation header file **frame\_generation\_vk.h**.
    #include <graphics\_game\_sdk/frame\_generation\_vk.h>
    
3.  Call the [HMS\_FG\_CreateContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gac39606d03c25d898c656ab6973bb54f3) API to create a frame generation context instance. If **nullptr** is returned, it indicates that the frame generation context instance fails to be created or the current device does not support the frame generation function.
    
    // Variable declaration.
    VkInstance vkInstance = VK\_NULL\_HANDLE;
    VkPhysicalDevice vkPhysicalDevice = VK\_NULL\_HANDLE;
    VkDevice vkDevice = VK\_NULL\_HANDLE;
    
    // Create a frame generation context instance.
    FG\_ContextDescription\_VK contextDescription{};
    contextDescription.vkInstance = vkInstance;
    contextDescription.vkPhysicalDevice = vkPhysicalDevice;
    contextDescription.vkDevice = vkDevice;
    contextDescription.framesInFlight = 1;
    contextDescription.fnVulkanLoaderFunction = vkGetInstanceProcAddr;
    FG\_Context\_VK\* m\_context = HMS\_FG\_CreateContext\_VK(&contextDescription);
    if (m\_context == nullptr) {
        return false;
    }
    
4.  Call APIs to set attributes of the context instance. Set the frame generation algorithm mode to interpolation and select the system display mode.
    
    // Initialize the error code of frame generation API calls.
    FG\_ErrorCode errorCode = FG\_SUCCESS;
    
    // Frame generation algorithm mode.
    FG\_AlgorithmModeInfo aInfo{};
    aInfo.predictionMode = FG\_PREDICTION\_MODE\_INTERPOLATION;                  // Interpolation mode.
    aInfo.meMode = FG\_ME\_MODE\_BASIC;                                          // Basic motion estimation mode.
    errorCode = HMS\_FG\_SetAlgorithmMode\_VK(m\_context, &aInfo);                // \[Mandatory\] Set the frame generation algorithm mode.
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // Call other related APIs for configuration.
    // ...
    
    // Integration information for predicted frame generation.
    FG\_IntegrationInfo integrationInfo {};
    integrationInfo.presentMode = FG\_PRESENT\_BY\_SYSTEM;                       // Mode for sending predicted frames for display.
    integrationInfo.textureCachedByGame = false;                              // Indicates whether the game buffers the input color texture and depth texture. If yes, the system will not create additional copies for prediction. The default value is **false**.
    integrationInfo.needFlipInputColor = false;                               // Indicates whether the color texture needs to be flipped. The default value is **false**.
    integrationInfo.needFlipOutputColor = false;                              // Indicates whether a predicted frame needs to be flipped. The default value is **false**.
    // Set the integration information for predicted frame generation.
    errorCode = HMS\_FG\_SetIntegrationMode\_VK(m\_context, &integrationInfo);
    if (errorCode != FG\_SUCCESS) {
    	return false;
    }
    
    // \[Optional\] Set whether to enable the UI prediction function. This function takes effect only for the system display mode. It is invalid for the game display mode. If this API is not called, the default value **false** is used and a predicted frame will reuse the UI of the previous frame for display.
    errorCode = HMS\_FG\_SetUiPredictionEnabled\_VK(m\_context, false);
    if (errorCode != FG\_SUCCESS) {
    	return false;
    }
    
    // \[Optional\] Set the target frame rate for frame generation. The setting takes effect only for the system display mode and after the game is released. It is invalid for the game display mode. If this API is not called, the frame rate is not limited by default but depends on the game rendering frame rate.
    errorCode = HMS\_FG\_SetTargetFps\_VK(m\_context, 60);
    if (errorCode != FG\_SUCCESS) {
    	return false;
    }
    
5.  Call the [HMS\_FG\_Activate\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6871faa08ebf19d380301cf400c086a8) API to activate the frame generation context instance.
    
    // Activate the frame generation context instance.
    errorCode = HMS\_FG\_Activate\_VK(m\_context);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
6.  Call the [HMS\_FG\_CreateImage\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga7733f097ea5f4ae4d2aa53d11d7e60ff) API to create an image instance for the real frame color buffer and an image instance for the depth stencil buffer.
    
    // Variable declaration.
    VkImage inputColorImage = VK\_NULL\_HANDLE;
    VkImageView inputColorImageView = VK\_NULL\_HANDLE;
    VkImage inputDepthStencilImage = VK\_NULL\_HANDLE;
    VkImageView inputDepthStencilImageView = VK\_NULL\_HANDLE;
    
    // Create an image instance for the real frame color buffer.
    FG\_Image\_VK\* inputColor = HMS\_FG\_CreateImage\_VK(m\_context, inputColorImage, inputColorImageView);
    if (!inputColor) {
        return false;
    }
    // Create an image instance for the real frame depth stencil buffer.
    FG\_Image\_VK\* inputDepthStencil = HMS\_FG\_CreateImage\_VK(m\_context, inputDepthStencilImage, inputDepthStencilImageView);
    if (!inputDepthStencil) {
        return false;
    }
    
7.  During game running, buffer the color, depth, and camera matrix information for real frame rendering. During predicted frame rendering, call the [HMS\_FG\_Dispatch\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga21f86a194e72e99dd54fd39080385a37) API, passing the attributes of the real frame and specifying the predicted frame buffer index, to generate a predicted frame. The game sends the current real frame for display, while the system sends the predicted frame for display between the current real frame and the previous real frame.
    
    // Frame loop.
    while (true) {
        // Real frame rendering phase.
        // Render the game scene to obtain the current real frame. Buffer its color, depth, and camera matrix information for generating the next predicted frame.
        // ...
    
        // Draw the real frame.
        // ...
    
        // Draw the UI.
        // ...
    
        // Predicted frame rendering phase.           
        // Set the synchronization status of the real frame color buffer before the predicted frame is generated.
        FG\_ImageSync\_VK inputColorInitImageSync{};
        inputColorInitImageSync.stages = VK\_PIPELINE\_STAGE\_COLOR\_ATTACHMENT\_OUTPUT\_BIT;
        inputColorInitImageSync.layout = VK\_IMAGE\_LAYOUT\_COLOR\_ATTACHMENT\_OPTIMAL;
        inputColorInitImageSync.accessMask = VK\_ACCESS\_COLOR\_ATTACHMENT\_WRITE\_BIT;
    
        // Set the synchronization status of the real frame color buffer after the predicted frame is generated.
        FG\_ImageSync\_VK inputColorFinalImageSync{};
        inputColorFinalImageSync.stages = VK\_PIPELINE\_STAGE\_TRANSFER\_BIT;
        inputColorFinalImageSync.layout = VK\_IMAGE\_LAYOUT\_TRANSFER\_SRC\_OPTIMAL;
        inputColorFinalImageSync.accessMask = VK\_ACCESS\_TRANSFER\_READ\_BIT;
    
        // Create an image attribute instance for the real frame color buffer.
        FG\_ImageInfo\_VK inputColorImageInfo{};
        inputColorImageInfo.image = inputColor;
        inputColorImageInfo.initialSync = inputColorInitImageSync;
        inputColorImageInfo.finalSync = inputColorFinalImageSync;
    
        // Set the synchronization status of the depth stencil buffer before the predicted frame is generated.
        FG\_ImageSync\_VK depthInitImageSync{};
        depthInitImageSync.stages = VK\_PIPELINE\_STAGE\_LATE\_FRAGMENT\_TESTS\_BIT;
        depthInitImageSync.layout = VK\_IMAGE\_LAYOUT\_DEPTH\_STENCIL\_ATTACHMENT\_OPTIMAL;
        depthInitImageSync.accessMask = VK\_ACCESS\_DEPTH\_STENCIL\_ATTACHMENT\_WRITE\_BIT;
    
        // Set the synchronization status of the depth stencil buffer after the predicted frame is generated.
        FG\_ImageSync\_VK depthFinalImageSync{};
        depthFinalImageSync.stages = VK\_PIPELINE\_STAGE\_LATE\_FRAGMENT\_TESTS\_BIT;
        depthFinalImageSync.layout = VK\_IMAGE\_LAYOUT\_DEPTH\_STENCIL\_ATTACHMENT\_OPTIMAL;
        depthFinalImageSync.accessMask = VK\_ACCESS\_DEPTH\_STENCIL\_ATTACHMENT\_READ\_BIT;
    
        // Create an image attribute instance for the real frame depth stencil buffer.
        FG\_ImageInfo\_VK depthImageInfo{};
        depthImageInfo.image = inputDepthStencil;
        depthImageInfo.initialSync = depthInitImageSync;
        depthImageInfo.finalSync = depthFinalImageSync;
    
        // Struct for setting frame generation attributes.
        FG\_DispatchDescription\_VK dispatchDescription{};
        // Pass the attribute information about the real frame color buffer.
        dispatchDescription.inputColorInfo = inputColorImageInfo;
        // Pass the attribute information about the real frame depth stencil buffer.
        dispatchDescription.inputDepthStencilInfo = depthImageInfo;
    
        // Variable declaration.
        FG\_Mat4x4 preViewProj;
        FG\_Mat4x4 preInvViewProj;
        VkCommandBuffer vkCommandBuffer = VK\_NULL\_HANDLE;
    
        // Pass the view projection matrix of the previous real frame.
        dispatchDescription.viewProj = preViewProj;
        // Pass the inverse view projection matrix of the previous real frame.
        dispatchDescription.invViewProj = preInvViewProj;
        // Pass the handle of a command buffer used to record frame drawing commands.
        dispatchDescription.vkCommandBuffer = vkCommandBuffer;
    
        // Generate a predicted frame.
        errorCode = HMS\_FG\_Dispatch\_VK(m\_context, &dispatchDescription);
        if (errorCode != FG\_SUCCESS) {
            return false;
        }
    
        switch (errorCode) {
            case FG\_SUCCESS: {
                // The prediction is successful.
                break;
            }
            case FG\_COLLECTING\_PREVIOUS\_FRAMES:
                // If the number of input real frames does not reach the fixed threshold, no predicted frame will be generated. This error code is returned when the number of input real frames is less than 3 in extrapolation mode, and you do not need to perform predicted frame display.
                break;
            default:
                // Failed to generate a predicted frame.
                break;
        }
    
        // Send the real frame for display.
        // ...    
    }
    
8.  Call the [HMS\_FG\_DestroyContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6be707669124e0bb6e5d61c2e24043be) API to destroy the frame generation context instance and release memory resources.
    
    // Destroy the frame generation context instance and release memory resources.
    errorCode = HMS\_FG\_DestroyContext\_VK(&m\_context);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
