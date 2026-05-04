# OpenGL ES

#### Service Process

The following describes the service process of vertex marking for frame generation using OpenGL ES.

-   Principle of motion estimation in enhanced mode
    
    In the development phase, you need to use the OpenGL ES API provided by the system's graphics driver library to add a start mark command and an end mark command before and after the draw calls to be marked. In the running phase, the vertex data processed by all marked draw calls is cached based on the Transform Feedback feature of OpenGL ES, and high-precision motion vectors are obtained after operations including vertex matching, motion estimation, and screen space projection. A predicted frame will finally be drawn. The following figure shows the process in the running phase.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/h52Y2oSkR6a5Y1EfF1XFBQ/en-us_image_0000002424044257.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B5DAC57F1D619222936A2A0F8D9340372DC7D37450D1079F01337DDA10C71028 "Click to enlarge")
    
-   Vertex marking principle
    
    A higher-precision motion vector map can be obtained for a marked object in the motion estimation phase, but at the expense of performance. It is essential to strike a balance between precision and performance. **You are advised to mark only moving objects in an image** because they only have a few vertices but their motion prediction is the most difficult. In this way, you can achieve an obvious image quality improvement without significantly compromising performance.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/xkg9Mm1AT5mbE6d3jYka8Q/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1065CF8B0A208D98462F9711B705F4C360143A1843BCDB25533D573699EE4B40)
    
    **Please mark draw calls in the passes that contribute to a depth map.** For example, for a deferred pipeline, you are advised to mark draw calls in the gbuffer pass; for a forward pipeline with a pre-depth, you are advised to mark draw calls in the pre-depth pass; for a forward pipeline without a pre-depth, you are advised to mark draw calls in the base pass (also called forward pass). Do not mark draw calls for dynamic objects in the shadowmap pass.
    

#### Development Procedure

The following describes an example of using the OpenGL ES graphics API for frame generation.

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
    
2.  Define **glHint** extension macros and mark object vertices that require higher-precision motion vectors.
    
    // Include a header file.
    #include <GLES3/gl32.h>
    // Define the extension macros of **glHint**.
    #define GL\_DRAWCALL\_HINT 0x8193
    #define GL\_START 0x8194
    #define GL\_END 0x8195
    
    // Declare the number of vertices of a dynamic object.
    GLsizei vertices;
    
    // Render frames cyclically.
    void UpdateAndRenderOpaqueScene()
    {
        /\* Do something prepare ... \*/
        glHint(GL\_DRAWCALL\_HINT, GL\_START);       // Start to record vertex data before drawing the dynamic object.
        glDrawArrays(GL\_TRIANGLES, 0, vertices);  // Draw vertices of the dynamic object.
        glHint(GL\_DRAWCALL\_HINT, GL\_END);         // Stop recording vertex data after drawing the dynamic object.
        /\* Do something post process... \*/
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/t-YZ3yw1TieE56I6OCI8sQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6D567D237379D803CB4B726F5D522AE8952879AF0BD9B0B31A9840204FEF4DCE)
    
    **GL\_DRAWCALL\_HINT**, **GL\_START**, and **GL\_END** are extension macros unique to HarmonyOS 5.0.x or later. They are only defined and implemented by HarmonyOS on phones and tablets equipped with Maleoon 910 GPU or later. Marking does not work for other chip platforms but does not affect normal app running.
