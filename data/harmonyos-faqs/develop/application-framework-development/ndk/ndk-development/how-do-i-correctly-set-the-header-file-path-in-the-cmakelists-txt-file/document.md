# How do I correctly set the header file path in the CMakeLists.txt file?

Refer to the following examples:

Example 1:

Directory structure:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/ZcE1sHd-SxqgrZISkK07gw/en-us_image_0000002199836868.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062546Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F12B540245DC03329812C817E33EC6E668A3080AFC58C7E47A7231264FE7FEAE)

Set the header file path in the **CMakeLists.txt** file.

include\_directories(${NATIVERENDER\_ROOT\_PATH}/include)

Include the header file in the **napi\_init.cpp** file.

#include 'test.h'

Example 2:

Directory structure:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/ajfqyg9hSm6dDRDtSoAm_A/en-us_image_0000002234797125.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062546Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=170EF505E94A90D41B087A0EAE56C4A8249A2BD98F85E286BDB2D31010768AC4)

Set the header file path in the **CMakeLists.txt** file.

include\_directories(${NATIVERENDER\_ROOT\_PATH})

Include the header file in the **napi\_init.cpp** file.

#include 'include/test/test.h'

Example 3:

Directory structure:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/UQc-zKC5S7mv5_RO1gD0jg/en-us_image_0000002234956969.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062546Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F6AED2BCD54CE8E1E3B6B265D68441B482F48918F0F140FEB5EA05444B839DF4)

Set the header file path in the **CMakeLists.txt** file.

include\_directories(${NATIVERENDER\_ROOT\_PATH}/include)

Include the header file in the **napi\_init.cpp** file.

#include 'test/test.h'

Example 4:

Directory structure:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/uPHewdZHQ5S7s-auijAZSQ/en-us_image_0000002199996680.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062546Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F130BD8B1E10EE0BCA107E784DC1B411D42900DDCFE991F4A593064EC96F1889)

Set the header file path in the **CMakeLists.txt** file.

include\_directories(${NATIVERENDER\_ROOT\_PATH}/include/test)

Include the header file in the **napi\_init.cpp** file.

#include 'test.h'
