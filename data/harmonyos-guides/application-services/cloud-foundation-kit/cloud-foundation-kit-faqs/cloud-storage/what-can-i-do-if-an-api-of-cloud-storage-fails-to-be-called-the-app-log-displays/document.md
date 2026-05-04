# What Can I Do If an API of Cloud Storage Fails to Be Called, the App Log Displays ""state":65", and the Upload Process Log Displays "404 Not Found"?

**Problem**

When a cloud storage instance is initialized using a specified instance, an API (for example, **uploadFile**) of Cloud Storage fails to be called, and the following error messages are displayed:

-   The app log displays ""state":65".
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/1hZ-dsCFQd2tdLqG3uG3yQ/en-us_image_0000002474214461.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062102Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=96F36EA3D6D0DBCE72C1D2C07C4183F60F8A388FC2102D0928FF45DC6F350336)
    
-   The upload process log displays "404 Not Found". (You can set the **No filters** mode and search with keyword **C01C50**.)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/0N44JwY2SuWFaQaSy53Ucw/en-us_image_0000002440774624.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062102Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C469A147621832D8F955ADA65C73A00E08B9FA00BAB6D0CCB9A1A524EED7BACE "Click to enlarge")
    

**Solution**

This issue occurs because the specified storage instance does not exist on the cloud or the passed storage instance name is incorrect.

Ensure that the storage instance exists on the cloud and the passed storage instance name is the same as that on the cloud.
