# OpenGL ES

#### Service Process

The following figure shows the service process of frame generation in extrapolation mode using OpenGL ES.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/DsYiaRE8S9qFp7nQI1j7Wg/en-us_image_0000002456683693.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F13E8D8788FB94146ED0087F05F69EA258A3D2446EBD6BC410DA85775DBE795E)

1.  A user enters a game scene suitable for frame generation.
2.  The game app calls the [HMS\_FG\_CreateContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga58e6b601cc4a7e8f0208d4f10f16c7e5) API to create a frame generation context instance. If the frame generation context instance fails to be created, the operations of alternately rendering and displaying real frames and predicted frames in step 5 to step 8 do not need to be performed. Instead, render and display real frames one by one.
3.  The game app calls APIs to set attributes of the frame generation context instance. For example, the game app calls [HMS\_FG\_SetAlgorithmMode\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga79cc36ec768553a6560d1c553ef83c3b) (mandatory) to set the frame generation algorithm mode (selecting the extrapolation mode), calls [HMS\_FG\_SetResolution\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gae46fcee6c715a6fda24df727465d42b1) (mandatory) to set the resolutions of input and output images, calls [HMS\_FG\_SetCvvZSemantic\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga6247264302a139024a92cf89da565b52) (optional) to set the homogeneous clip space Z/W range and depth function, and calls [HMS\_FG\_SetImageFormat\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gaafa490d4377cc5babbc0ac0f4f7b78a7) (optional) to set the image format of the color buffer of real frames. If the color buffer is flipped 180 degrees around the Y axis relative to the depth stencil buffer, the game app needs to call [HMS\_FG\_SetDepthStencilYDirectionInverted\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gaa6e340d0b1f1bc4dcd6abf378aa933df) (optional) to set the flipping status.
4.  The game app calls the [HMS\_FG\_Activate\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gaa5f1d5b98694100aa3e3dbb4c99ac23a) API to activate the frame generation context instance.
5.  The game app renders the game scene to obtain a real frame, and buffers the color, depth, and camera matrix information about the real frame for subsequent frame prediction.
6.  The game app draws the UI and sends the real frame for display.
7.  The game app calls the [HMS\_FG\_Dispatch\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gab135a0f59582d168d461ef115423cfb4) API, passing the color, depth, and camera matrix information about historical real frames, to generate a predicted frame and update the predicted frame buffer. When the translation component of the camera view projection matrix is very large (for example, over 100,000), the frame prediction performance is compromised and image flickering may occur. In this case, you can call [HMS\_FG\_SetExtendedCameraInfo\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section1450921818712) to configure the extended camera attribute information before calling [HMS\_FG\_Dispatch\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gab135a0f59582d168d461ef115423cfb4) to improve the frame prediction accuracy.
8.  The game app draws the predicted frame and its UI, and sends the predicted frame for display. Then, the game app repeats step 5 to this step until the user exits the game scene.
9.  The user exits the game scene suitable for frame generation.
10.  The game app calls the [HMS\_FG\_DestroyContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga8c61d12e9e4c8f7e95bed76006ee3335) API to destroy the frame generation context instance and release memory resources.

#### Development Procedure

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/IC9j4nRfR5SOUEsEx9Q9uA/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2EDB7D519F584AFBB2354CD525EE7ADE3C1290B69D9DA76D9CBEA2C43D6FF9E)

For the extrapolation mode, the eighth bit (from right to left) of the stencil buffer needs to be marked to distinguish static objects from dynamic objects. The stencil value of the area occupied by a static object must be marked as **0xxx xxxx**, while the stencil value of the area occupied by a dynamic object must be marked as **1xxx xxxx**. You can customize the remaining seven bits of the stencil buffer. If the mark is incorrect or missing, the frame prediction effect may be inaccurate. For example, blurring artifacts may occur on the edges of a moving object.

The following describes an example of using the OpenGL ES graphics API for frame generation.

1.  Include the Graphics Accelerate Kit frame generation header file **frame\_generation\_gles.h**.
    
    // Include the frame generation header file **frame\_generation\_gles.h**.
    #include <graphics\_game\_sdk/frame\_generation\_gles.h>
    
2.  Compile **CMakeLists.txt**.
    
    find\_library(
        # Sets the name of the path variable.
        framegeneration-lib
        # Specifies the name of the NDK library that you want CMake to locate.
        libframegeneration.so
    )
    
    target\_link\_libraries(entry PUBLIC
        ${framegeneration-lib}
    )
    
3.  Call the [HMS\_FG\_CreateContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga58e6b601cc4a7e8f0208d4f10f16c7e5) API to create a frame generation context instance. If **nullptr** is returned, it indicates that the frame generation context instance fails to be created or the current device does not support the frame generation function.
    
    // Create a frame generation context instance.
    FG\_Context\_GLES\* context\_ = HMS\_FG\_CreateContext\_GLES();
    if (context\_ == nullptr) {
        return false;
    }
    
4.  Call APIs to set attributes of the context instance. Set the frame generation algorithm mode to extrapolation.
    
    // Initialize the error code of frame generation API calls.
    FG\_ErrorCode errorCode = FG\_SUCCESS;
    
    // Frame generation algorithm mode.
    FG\_AlgorithmModeInfo aInfo{};
    aInfo.predictionMode = FG\_PREDICTION\_MODE\_EXTRAPOLATION;                  // Extrapolation mode.
    aInfo.meMode = FG\_ME\_MODE\_BASIC;                                          // Basic motion estimation mode.
    errorCode = HMS\_FG\_SetAlgorithmMode\_GLES(context\_, &aInfo);               // \[Mandatory\] Set the frame generation algorithm mode.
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
    errorCode = HMS\_FG\_SetResolution\_GLES(context\_, &rInfo);                  // \[Mandatory\] Set the resolutions of input and output images.
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // \[Optional\] Set the homogeneous clip space Z/W range and depth function. If this API is not called, the default value **FG\_CVV\_Z\_SEMANTIC\_MINUS\_ONE\_TO\_ONE\_FORWARD\_Z** is used.
    errorCode = HMS\_FG\_SetCvvZSemantic\_GLES(context\_, FG\_CVV\_Z\_SEMANTIC\_MINUS\_ONE\_TO\_ONE\_FORWARD\_Z);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // \[Optional\] Set the image format of the real frame color buffer. If this API is not called, the default value **FG\_FORMAT\_R8G8B8A8\_UNORM** is used.
    errorCode = HMS\_FG\_SetImageFormat\_GLES(context\_, FG\_FORMAT\_R8G8B8A8\_UNORM);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
    // \[Optional\] If the color buffer is flipped 180 degrees around the Y axis relative to the depth stencil buffer, set the second parameter to **true**. If this API is not called, the default value **false** is used.
    errorCode = HMS\_FG\_SetDepthStencilYDirectionInverted\_GLES(context\_, true);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
5.  Call the [HMS\_FG\_Activate\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gaa5f1d5b98694100aa3e3dbb4c99ac23a) API to activate the frame generation context instance.
    
    // Activate the frame generation context instance.
    errorCode = HMS\_FG\_Activate\_GLES(context\_);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
    
6.  Render and display the real frames and predicted frames alternately during game running. During real frame rendering, buffer their color, depth, and camera matrix information. During predicted frame rendering, call the [HMS\_FG\_Dispatch\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#gab135a0f59582d168d461ef115423cfb4) API, passing the attributes of the previous real frame and specifying the predicted frame buffer index, to generate a predicted frame and update the memory of the predicted frame buffer.
    
    // Count the number of frames.
    uint32\_t frameNum = 0;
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
    uint32\_t outputColor = 0;
    FG\_Mat4x4 preViewProj;
    FG\_Mat4x4 preInvViewProj;
    
    // Frame loop.
    while (true) {
        frameNum += 1;
        if ((frameNum & 1) != 0) { // Real frame rendering phase.
            // Render the game scene to obtain the current real frame. Buffer its color, depth, and camera matrix information for generating the next predicted frame.
            // ...
    
            // Draw real frames.
            // ...
    
            // Draw the UI.
            // ...
    
            // Send the real frames for display.
            // ...    
        } else { // Predicted frame rendering phase.           
            // Pass the color buffer index of the previous real frame.
            dispatchDescriptionData\_.inputColor = inputColor;
            // Pass the depth stencil buffer index of the previous real frame.
            dispatchDescriptionData\_.inputDepthStencil = inputDepthStencil;
            // Pass the predicted frame buffer index.
            dispatchDescriptionData\_.outputColor = outputColor;
            // Pass the view projection matrix of the previous real frame.
            dispatchDescriptionData\_.viewProj = preViewProj;
            // Pass the inverse view projection matrix of the previous real frame.
            dispatchDescriptionData\_.invViewProj = preInvViewProj;
            
            // Generate a predicted frame and update the memory of the predicted frame buffer.
            errorCode = HMS\_FG\_Dispatch\_GLES(context\_, &dispatchDescriptionData\_);
    
            switch (errorCode) {
                case FG\_SUCCESS: {
                    // Draw the predicted frame.
                    // ...
    
            // Draw the UI.
                    // ...
    
                    // Send the predicted frame for display.
                    // ...
                    break;
                }
                case FG\_COLLECTING\_PREVIOUS\_FRAMES:
                    // If the number of input real frames does not reach the fixed threshold, no predicted frame will be generated. This error code is returned when the number of input real frames is less than 3 in basic extrapolation mode or less than 2 in enhanced extrapolation mode. In this case, you do not need to perform predicted frame display.
                    break;
                default:
                    // Failed to generate a predicted frame.
                    return false;
            }
        }
    }
    
7.  Call the [HMS\_FG\_DestroyContext\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga8c61d12e9e4c8f7e95bed76006ee3335) API to destroy the frame generation context instance and release memory resources.
    
    // Destroy the frame generation context instance and release memory resources.
    errorCode = HMS\_FG\_DestroyContext\_GLES(&context\_);
    if (errorCode != FG\_SUCCESS) {
        return false;
    }
