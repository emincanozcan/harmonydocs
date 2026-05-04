# Vulkan

#### Service Process

The following describes the service process of vertex marking for frame generation using Vulkan.

-   Principle of motion estimation in enhanced mode
    
    In the development phase, you need to use the Vulkan API provided by the system's graphics driver library to add a start mark command and an end mark command before and after the draw calls to be marked. In the running phase, the vertex data processed by all marked draw calls is cached based on the Transform Feedback feature of Vulkan, and high-precision motion vectors are obtained after operations including vertex matching, motion estimation, and screen space projection. A predicted frame will finally be drawn. The following figure shows the process in the running phase.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/obZIKKKCTyORda2JYyqRYw/en-us_image_0000002390684214.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C180D79D30EA2532C27F12E6BA979FCEEC0B57EAD63340AEFF74F6C82157C5C0 "Click to enlarge")
    
-   Vertex marking principle
    
    A higher-precision motion vector map can be obtained for a marked object in the motion estimation phase, but at the expense of performance. It is essential to strike a balance between precision and performance. **You are advised to mark only moving objects in an image** because they only have a few vertices but their motion prediction is the most difficult. In this way, you can achieve an obvious image quality improvement without significantly compromising performance.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/9wxD58JuTUKNSGStcXXiZA/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9B5C1C6F0254CBD51D39BDB5BFF0A206293AB1B845D7A9187183C6CAB09C99CB)
    
    **Please mark draw calls in the passes that contribute to a depth map.** For example, for a deferred pipeline, you are advised to mark draw calls in the gbuffer pass; for a forward pipeline with a pre-depth, you are advised to mark draw calls in the pre-depth pass; for a forward pipeline without a pre-depth, you are advised to mark draw calls in the base pass (also called forward pass). Do not mark draw calls for dynamic objects in the shadowmap pass.
    

#### Development Procedure

The following describes an example of using the Vulkan graphics API for frame generation.

1.  Configure the metadata. Set **GraphicsAccelerateKit\_VBMV** to **true** to support vertex marking.
    
    {
        "module": {
    	// Other configuration items.
    	// ...
            "metadata": \[
                {
                    "name": "GraphicsAccelerateKit\_VBMV",
                    "value": "true"
                }
            \]
        }
    }
    
2.  Include a header file.
    
    // Include the frame generation header file **frame\_generation\_vk.h**.
    #include <graphics\_game\_sdk/frame\_generation\_vk.h>
    
3.  Create a query pool. Use **vkCmdBeginQuery** and **vkCmdEndQuery** to mark draw calls.
    
    // Define the variables.
    VkQueryPool queryPool;
    VkQueryPoolCreateInfo createInfo{};
    VkCommandBuffer cmd\_buffer{};
    VkDevice device;
    VkQueryType VK\_QUERY\_TYPE\_HISS\_MOTION\_VECTOR\_DRAW\_TRACKING\_HUAWEI = static\_cast<VkQueryType>(1000000000);
    
    // Create a query pool. Set **queryCount** to **1**. After **queryType** configuration, the query pool is used only for vertex marking and cannot be used for managing queries.
    createInfo.sType = VK\_STRUCTURE\_TYPE\_QUERY\_POOL\_CREATE\_INFO;
    createInfo.queryType = VK\_QUERY\_TYPE\_HISS\_MOTION\_VECTOR\_DRAW\_TRACKING\_HUAWEI;
    createInfo.queryCount = 1;
    vkCreateQueryPool(device, &createInfo, nullptr, &queryPool);
    
    // Render frames cyclically.
    void DrawDynamicObject()
    {
        // Start to record vertex data before drawing a dynamic object.
        vkCmdBeginQuery(cmd\_buffer, queryPool, 0, 0);
        // Draw the dynamic object.
        vkCmdDraw(cmd\_buffer, 3, 1, 0, 0);
        // Stop recording vertex data after drawing the dynamic object.
        vkCmdEndQuery(cmd\_buffer, queryPool, 0);         
    }
