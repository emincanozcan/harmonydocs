# Vulkan

#### Service Process

The following figure shows the service process of frame generation in interpolation mode using Vulkan.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/-jXQ3b95Sn-gbNzopObihA/en-us_image_0000002420181378.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4822F1B822BE933AEE987089EF01B3957A31D477B5B5857FB2C04D67074D3E3D "Click to enlarge")

1.  A user enters a game scene suitable for frame generation.
2.  The game app calls the [HMS\_FG\_CreateContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gac39606d03c25d898c656ab6973bb54f3) API to create a frame generation context instance. If the frame generation context instance fails to be created, the operations of alternately rendering and displaying predicted frames and real frames in step 6 to step 10 do not need to be performed. Instead, render and display real frames one by one.
3.  The game app calls APIs to set attributes of the frame generation context instance. For example, the game app calls [HMS\_FG\_SetAlgorithmMode\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga9262d0cde377603a6ccc1239095be917) (mandatory) to set the frame generation algorithm mode (selecting the interpolation mode), calls [HMS\_FG\_SetResolution\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga2295f5bde5b0186e0f89f7d49e3338bf) (mandatory) to set the resolutions of input and output images, calls [HMS\_FG\_SetCvvZSemantic\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga7a71df6640e6e95d5d6f67b2e24448fd) (optional) to set the homogeneous clip space Z/W range and depth function, and calls [HMS\_FG\_SetImageFormat\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gabcb428cb2187ce986cf8ac0f1c76a3ca) (optional) to set the input and output image formats for frame generation. If the color buffer is flipped 180 degrees around the Y axis relative to the depth stencil buffer, the game app needs to call [HMS\_FG\_SetDepthStencilYDirectionInverted\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga5148977465964658f817de45e28ab80a) (optional) to set the flipping status.
4.  The game app calls the [HMS\_FG\_Activate\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6871faa08ebf19d380301cf400c086a8) API to activate the frame generation context instance.
5.  The game app calls the [HMS\_FG\_CreateImage\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga7733f097ea5f4ae4d2aa53d11d7e60ff) API to create an image instance for the real frame color buffer, an image instance for the depth stencil buffer, and an image instance for the predicted frame buffer. This API is used to associate the **VkImage** and **VkImageView** image resources in the game app with the frame generation algorithm implementation.
6.  The game app calls the [HMS\_FG\_Dispatch\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga21f86a194e72e99dd54fd39080385a37) API, passing the color, depth, and camera matrix information about historical real frames, to generate a predicted frame and update the predicted frame buffer.
7.  The game app draws the predicted frame and its UI, and sends the predicted frame for display.
8.  The game app draws the previous real frame in the buffer and draws its UI.
9.  The game app sends the previous real frame for display.
10.  The game app renders the game scene to obtain a new real frame, and buffers the color, depth, and camera matrix information about the real frame for subsequent frame prediction. In interpolation mode, a real frame is sent for display only after the previous predicted frame is drawn and sent for display. Therefore, the information about the real frame is buffered here. Then, the game app repeats step 5 to this step until the user exits the game scene.
11.  The user exits the game scene suitable for frame generation.
12.  The game app calls the [HMS\_FG\_DestroyContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6be707669124e0bb6e5d61c2e24043be) API to destroy the frame generation context instance and release memory resources.

#### Development Procedure

The following describes an example of using the Vulkan graphics API for frame generation.

1.  Include the Graphics Accelerate Kit frame generation header file **frame\_generation\_vk.h**.
    
    // Include the frame generation header file **frame\_generation\_vk.h**.
    #include <graphics\_game\_sdk/frame\_generation\_vk.h>
    
2.  Compile **CMakeLists.txt**.
    
    find\_library(
        # Sets the name of the path variable.
        framegeneration-lib
        # Specifies the name of the NDK library that you want CMake to locate.
        libframegeneration.so
    )
    find\_library(
        # Sets the name of the path variable.
        vulkan-lib
        # Specifies the name of the NDK library that you want CMake to locate.
        vulkan
    )
    
    target\_link\_libraries(entry PUBLIC
        ${framegeneration-lib} ${vulkan-lib}
    )
    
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
    
4.  Call APIs to set attributes of the context instance. Set the frame generation algorithm mode to interpolation.
    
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
    
    // Resolution of the real frame color buffer.
    FG\_Dimension2D inputColorResolution{};                                    
    inputColorResolution.width = 1280;                                        // Image width of the real frame color buffer.
    inputColorResolution.height = 720;                                        // Image height of the real frame color buffer.
    // Resolution of the real frame depth stencil buffer.
    FG\_Dimension2D inputDepthStencilResolution{};                             
    inputDepthStencilResolution.width = 1280;                                 // Image width of the real frame depth stencil buffer.
    inputDepthStencilResolution.height = 720;                                 // Image height of the real frame depth stencil buffer.
    // Resolution of the predicted frame.
    FG\_Dimension2D outputColorResolution{};                                    
    outputColorResolution.width = 1280;                                       // Image width of the predicted frame.
    outputColorResolution.height = 720;                                       // Image height of the predicted frame.
    // Input and output image resolutions.
    FG\_ResolutionInfo rInfo{};
    rInfo.inputColorResolution = inputColorResolution;
    rInfo.inputDepthStencilResolution = inputDepthStencilResolution;
    rInfo.outputColorResolution = outputColorResolution;
    errorCode = HMS\_FG\_SetResolution\_VK(m\_context, &rInfo);                   // \[Mandatory\] Set the resolutions of input and output images.
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // \[Optional\] Set the homogeneous clip space Z/W range and depth function. If this API is not called, the default value **FG\_CVV\_Z\_SEMANTIC\_ZERO\_TO\_ONE\_FORWARD\_Z** is used.
    errorCode = HMS\_FG\_SetCvvZSemantic\_VK(m\_context, FG\_CVV\_Z\_SEMANTIC\_ZERO\_TO\_ONE\_FORWARD\_Z);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // (Optional) Set the input and output image formats for frame generation.
    FG\_ImageFormat\_VK imageFormat{};
    imageFormat.inputColorFormat = VK\_FORMAT\_R8G8B8A8\_UNORM;
    imageFormat.inputDepthStencilFormat = VK\_FORMAT\_D24\_UNORM\_S8\_UINT;
    imageFormat.outputColorFormat = VK\_FORMAT\_R8G8B8A8\_UNORM;
    errorCode = HMS\_FG\_SetImageFormat\_VK(m\_context, &imageFormat);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // \[Optional\] If the color buffer is flipped 180 degrees around the Y axis relative to the depth stencil buffer, set the second parameter to **true**. If this API is not called, the default value **false** is used.
    errorCode = HMS\_FG\_SetDepthStencilYDirectionInverted\_VK(m\_context, true);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
5.  Call the [HMS\_FG\_Activate\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6871faa08ebf19d380301cf400c086a8) API to activate the frame generation context instance.
    
    // Activate the frame generation context instance.
    errorCode = HMS\_FG\_Activate\_VK(m\_context);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
6.  Call the [HMS\_FG\_CreateImage\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga7733f097ea5f4ae4d2aa53d11d7e60ff) API to create an image instance for the real frame color buffer, an image instance for the depth stencil buffer, and an image instance for the predicted frame buffer.
    
    // Variable declaration.
    VkImage inputColorImage = VK\_NULL\_HANDLE;
    VkImageView inputColorImageView = VK\_NULL\_HANDLE;
    VkImage inputDepthStencilImage = VK\_NULL\_HANDLE;
    VkImageView inputDepthStencilImageView = VK\_NULL\_HANDLE;
    VkImage outputColorImage = VK\_NULL\_HANDLE;
    VkImageView outputColorImageView = VK\_NULL\_HANDLE;
    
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
    // Create an image instance for the predicted frame buffer.
    FG\_Image\_VK\* outputColor = HMS\_FG\_CreateImage\_VK(m\_context, outputColorImage, outputColorImageView);
    if (!outputColor) {
        return false;
    }
    
7.  Render and display the real frames and predicted frames alternately during game running. During real frame rendering, buffer their color, depth, and camera matrix information. During predicted frame rendering, call the [HMS\_FG\_Dispatch\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga21f86a194e72e99dd54fd39080385a37) API, passing the attributes of the previous real frame and specifying the predicted frame buffer index, to generate a predicted frame and update the memory of the predicted frame buffer.
    
    // Count the number of frames.
    uint32\_t frameNum = 0;
    
    // Frame loop.
    while (true) {
        frameNum += 1;
        if ((frameNum & 1) != 0) { // Predicted frame rendering phase.    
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
    
            // Set the synchronization status of the predicted frame buffer before the predicted frame is generated.
            FG\_ImageSync\_VK outputColorInitImageSync{};
            outputColorInitImageSync.stages = VK\_PIPELINE\_STAGE\_ALL\_GRAPHICS\_BIT;
            outputColorInitImageSync.layout = VK\_IMAGE\_LAYOUT\_COLOR\_ATTACHMENT\_OPTIMAL;
            outputColorInitImageSync.accessMask = VK\_ACCESS\_SHADER\_WRITE\_BIT;
    
            // Set the synchronization status of the predicted frame buffer after the predicted frame is generated.
            FG\_ImageSync\_VK outputColorFinalImageSync{};
            outputColorFinalImageSync.stages = VK\_PIPELINE\_STAGE\_TRANSFER\_BIT;
            outputColorFinalImageSync.layout = VK\_IMAGE\_LAYOUT\_TRANSFER\_SRC\_OPTIMAL;
            outputColorFinalImageSync.accessMask = VK\_ACCESS\_TRANSFER\_READ\_BIT;
    
            // Create an image attribute instance for the predicted frame buffer.
            FG\_ImageInfo\_VK outputColorImageInfo{};
            outputColorImageInfo.image = outputColor;
            outputColorImageInfo.initialSync = outputColorInitImageSync;
            outputColorImageInfo.finalSync = outputColorFinalImageSync;
    
            // Struct for setting frame generation attributes.
            FG\_DispatchDescription\_VK dispatchDescription{};
            // Pass the attribute information about the real frame color buffer.
            dispatchDescription.inputColorInfo = inputColorImageInfo;
            // Pass the attribute information about the real frame depth stencil buffer.
            dispatchDescription.inputDepthStencilInfo = depthImageInfo;
            // Pass the attribute information about the predicted frame buffer.
            dispatchDescription.outputColorInfo = outputColorImageInfo;
    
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
            // Pass the sequence number of the current frame.
            dispatchDescription.frameIdx = 0;
    
            // Generate a predicted frame and update the memory of the predicted frame buffer.
            errorCode = HMS\_FG\_Dispatch\_VK(m\_context, &dispatchDescription);
            if (errorCode != FG\_SUCCESS) {
                return false;
            }
            switch (errorCode) {
                case FG\_SUCCESS: { // A predicted frame is successfully generated.
                    // Draw the predicted frame.
                    // ...
    
                    // Draw the UI.
                    // ...
    
                    // Send the predicted frame for display.
                    // ...
                    break;
                }
                case FG\_COLLECTING\_PREVIOUS\_FRAMES:
                    // If the number of input real frames does not reach the fixed threshold, no predicted frame will be generated. This error code is returned when the number of input real frames is less than 3 in interpolation mode, and you do not need to perform predicted frame display.
                    break;
                default:
                    // Failed to generate a predicted frame.
                    return false;
            }
        } else { // Real frame rendering phase.            
            // Draw the previous real frame in the buffer.
            // ...
    
                    // Draw the UI.
            // ...
            
            // Render the game scene to obtain the current real frame. Buffer its color, depth, and camera matrix information for generating the next predicted frame.
            // ...
           
            // Send the previous real frame in the buffer for display.
            // ...
        }
    }
    
8.  Call the [HMS\_FG\_DestroyContext\_VK](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6be707669124e0bb6e5d61c2e24043be) API to destroy the frame generation context instance and release memory resources.
    
    // Destroy the frame generation context instance and release memory resources.
    errorCode = HMS\_FG\_DestroyContext\_VK(&m\_context);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
