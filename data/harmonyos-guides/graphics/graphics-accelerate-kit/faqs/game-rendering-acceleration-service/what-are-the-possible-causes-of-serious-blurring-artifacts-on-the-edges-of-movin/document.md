# What Are the Possible Causes of Serious Blurring Artifacts on the Edges of Moving Objects After the Extrapolation Mode of Frame Generation Is Enabled?

For the extrapolation mode, the eighth bit (from right to left) of the stencil buffer needs to be marked to distinguish static objects (bit value: **0**) from dynamic objects (bit value: **1**), and you can set other seven bits by yourself. If the mark is incorrect or missing, serious blurring artifacts may occur on the edges of dynamic objects.

**Problem**

In the demo, a serious blurring artifact occurs, that is, the head and body of a moving character are detached.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/zVFHxiXLQf2hHxOpObYn1w/en-us_image_0000002418797293.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7BBAA7505F2BC6D348C512C6493EB95D5008BE511F31E82D9D1EFFFD071C648D "Click to enlarge")

**Cause analysis**

According to captured frames, it is found that the stencil value of the head area is **0** (binary value: 00000000) and the stencil value of the body area is **0x80** (binary value: 10000000). Both the head and body areas are target areas of a moving object and the eighth bit of their stencil values should be marked as **1**. However, the stencil value of the head area is incorrectly set to **0**, resulting in head detachment from the body.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/hgIxmfTGRQGBhEwaa1jf0Q/en-us_image_0000002385317930.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=74398B6999EC4FFFF4CE9E5349B27387FC1615489B30441BADB06F5B60D2BB01 "Click to enlarge")

**Solution**

The main cause of head-body detachment is that the head area has an incorrect stencil value **0** (corresponding to **00000000** in binary). Therefore, change the stencil value of the head area of the moving character to **0x80** (corresponding to **10000000** in binary, with the eighth bit marked as **1**). Then, the head and body areas have the same stencil value and the head-body detachment disappears, as shown in the following figure.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Z9SdNWu4RGm8jDEflxcEcg/en-us_image_0000002418797285.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=42FD358858F63DFAD34EE77F5C96F09DB8674D712BE334E3B04DF47954CCF321 "Click to enlarge")

**Sample code**

Check whether the stencil value in the dynamic object material shader is correctly set. The stencil value should be **0xxx xxxx** for static objects and **1xxx xxxx** for dynamic objects.

Shader "Standard\_with\_stencil"
{
    Properties
    {
        /\* ... \*/
        \_LightingStencilRef("Lighting Stencil Reference", Float) = 128 // Change the stencil value of the dynamic object material to **1xxx xxxx** to eliminate head-body detachment.
        \[Enum(UnityEngine.Rendering.CompareFunction)\] \_LightingStencilComp("Lighting Stencil Comparison", Float) = 8
        \_StencilReadMask("Stencil Read Mask", Float) = 255   
        \_StencilWriteMask("Stencil Write Mask", Float) = 255
    }
    SubShader
    {
        /\* ... \*/
        Pass
        {
            /\* ... \*/
            Stencil
            {
                Ref\[\_LightingStencilRef\]
                Comp\[\_LightingStencilComp\] 
                ReadMask\[\_StencilReadMask\]
                WriteMask\[\_StencilWriteMask\]
                Pass Replace
            }
        }
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/oWnB4qdQRxuIHmjlyvTsHQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3C6A3100BCFEDF530C4E4024C3436F89D6065F05D4D5B6BA687BDBE45E45B177)

The passes for setting stencil values vary according to the shaders in different pipelines.

-   Universal Render Pipeline (URP) of Tuanjie Engine
    
    Set stencil values in each pass with **DepthOnly** (that is, **Tags {"LightMode" = "DepthOnly" }**) or **DepthNormals** (that is, **Tags {"LightMode" = "DepthNormals" }**).
    

-   Built-in Render Pipeline of Tuanjie Engine
    
    Set stencil values in each pass with **ForwardBase** (that is, **Tags {"LightMode" = "ForwardBase" }**) or **ForwardAdd** (that is, **Tags {"LightMode" = "ForwardAdd" }**).
