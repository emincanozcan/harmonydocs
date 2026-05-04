# What Can I Do if the Rendering Effect of Other Passes Becomes Abnormal After the Buffer Resolution Is Adapted by the ABR Capability?

**Problem**

Take the URP of Tuanjie Engine as an example. When resolution adjustment is performed on the buffer bound to **DrawOpaqueObjects**, the shadow effect of Screen Space Ambient Occlusion (SSAO) becomes abnormal.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/mZTDFZvbTniGcpDAUhNc-w/en-us_image_0000002385317982.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DB2B7D7183CE5A0558BD905B6FBB68236D541A694431E431400F17B02305FAA1 "Click to enlarge")

**Cause analysis**

In the URP, SSAO is a "preprocessing" operation in the rendering pipeline, and its output image will function as the input for **DrawOpaqueObjects**. When the ABR capability performs adaptive resolution adjustment on the buffer bound to **DrawOpaqueObjects**, the image output by SSAO uses the original resolution while the buffer bound to **DrawOpaqueObjects** uses a lower resolution. This resolution inconsistency leads to an abnormal shadow effect.

**Solution**

1.  **For game engines supporting only the render thread**

To solve this problem, use either of the following solutions:

-   **Solution 1**: Adjust the rendering pipeline by using SSAO as a "postprocessing" operation. Then, SSAO will not be affected by the resolution of the buffer bound to **DrawOpaqueObjects**.
    
    Select **After Opaque** in the URP asset.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/QwBBr0SUQD2l6zTHIsCGFw/en-us_image_0000002385158082.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A8531FA3707A790E03879E5D201F02D500AAB591A78E88B19DC0A67011F9949A "Click to enlarge")
    

-   **Solution 2**: Obtain the real-time ABR buffer resolution factor and adjust related rendering data accordingly.
    
    The shader of SSAO will perform calculation based on the **scaledScreenParams** parameter, which is related to the rendering resolution. After the ABR capability is integrated, the **scaledScreenParams** parameter needs to be adjusted based on the real-time ABR buffer resolution factor.
    
    For Tuanjie Engine, set the **scaledScreenParams** parameter in the **SetPerCameraShaderVariables** function of **ScriptableRenderer.cs** based on the buffer resolution factor.
    
    void SetPerCameraShaderVariables(CommandBuffer cmd, ref CameraData cameraData, bool isTargetFlipped)
    {
        Camera camera = cameraData.camera;
        float scaledCameraWidth = (float)cameraData.cameraTargetDescriptor.width;
        float scaledCameraHeight = (float)cameraData.cameraTargetDescriptor.height;
        // **scale** indicates the ABR buffer resolution factor obtained through the **HMS\_ABR\_GetScale** API.
        scaledCameraWidth \*= scale;
        scaledCameraHeight \*= scale;
        cmd.SetGlobalVector(ShaderPropertyId.scaledScreenParams, new Vector4(scaledCameraWidth, scaledCameraHeight, 1.0f + 1.0f / scaledCameraWidth, 1.0f + 1.0f / scaledCameraHeight));
    }
    

2.  **For game engines supporting both the render thread and Render Hardware Interface (RHI) thread**

For game engines that support both the render thread and RHI thread (the RHI thread is executed after the render thread), the ABR buffer resolution factor obtained by the render thread through the [HMS\_ABR\_GetScale](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#ga936129328fea3a5f77b2aae4935f67c6) API does not help fix the problem.

In this case, the render thread calls the [HMS\_ABR\_GetNextScale](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section157311245143415) API after buffer rendering to obtain the ABR buffer resolution factor of the next frame and adjusts related rendering data synchronously based on the obtained buffer resolution factor.

// Call the API after buffer rendering.
float scale = 1.0f;
errorCode = HMS\_ABR\_GetNextScale(context\_, &scale);
if (errorCode != ABR\_SUCCESS) {
    GOLOGE("HMS\_ABR\_GetNextScale execution failed, error code: %d.", errorCode);
}

// Adjust the rendering data synchronously based on the buffer resolution factor.
void SetViewUniformParameters()
{
    ViewUniformParameters.BufferSize.X = (int)(ViewUniformParameters.BufferSize.X \* scale);
    ViewUniformParameters.BufferSize.Y = (int)(ViewUniformParameters.BufferSize.Y \* scale);
    ViewUniformParameters.BufferInvSize.X /= scale;
    ViewUniformParameters.BufferInvSize.Y /= scale;
}
