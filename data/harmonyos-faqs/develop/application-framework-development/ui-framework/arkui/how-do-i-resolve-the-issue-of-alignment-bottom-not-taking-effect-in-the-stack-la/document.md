# How do I resolve the issue of Alignment.Bottom not taking effect in the Stack layout?

**Symptom**

In the **build()** function, **Stack** is used as a container, with the **alignContent** parameter set to **Alignment.Bottom**, and the **align** attribute set to **Alignment.Center**. However, the **Alignment.Bottom** settings do not take effect.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/b4t3FmKCSk-v8c7ZXlIsmw/en-us_image_0000002229604149.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062551Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DC91B3EAAC932B5387597B5878BAB1220C795D6FF0161B1DA79030F08FA6F05A "Click to enlarge")

**Solution**

By default, the Stack layout uses a single alignment policy. When both **alignContent** and **align** are set, whichever is set last takes effect.
