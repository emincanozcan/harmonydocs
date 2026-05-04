# How do I reference an externally compiled .so library file in a HAR or HSP?

1.  Depending on the device type, place the .so library file in the corresponding directory of the HAR or HSP: **libs/arm64-v8a** for the arm64-v8a type, **libs/armeabi-v7a** for armeabi-v7a type, and **libs/x86\_64** for the x86 emulator type.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/8tLRl7TLTBqbkDDfXt4QRQ/en-us_image_0000002194158696.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062536Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=52741644E58DE76479470803769B3A087D2A5571AFFBDBB51E3A526020C0307C "Click to enlarge")
    
2.  Link the .so library file in the **CMakeLists.txt** file in **src/main/cpp**. For example: **target\_link\_libraries (entry PUBLIC libxxx)**.
