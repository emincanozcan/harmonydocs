# What should I do if "Property xxx does not exist on type 'typeof BuildProfile' is reported during compilation?

**Scenario 1:**

The custom parameter **BuildProfile** is used without exception occurring at compile time, but the build fails and "Property xxx does not exist on type 'typeof BuildProfile'" is reported.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/FBzsFibOQqqUnd8DtCWJag/en-us_image_0000002194158752.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062618Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C60509527781B1D6A2AC0E547D50A1109E1CA367BFBA3EE5D00097C6D28CB04D "Click to enlarge")

**Solution**

Check whether the key values of the custom parameters configured in **targets** > **buildProfileFields** in the **build-profile.json5** file of the current module are the same. If they are different, change them to the same.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/tF1HkpXYTjiDxGApW9lLBA/en-us_image_0000002229604129.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062618Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A043F2A0677D25A0EE80AD3295342FFBFA0B9D3354D729750E96FAF92F7C4DA6)

**Scenario 2:**

The external API provided by the local HSP module uses a custom parameter **buildProfileFields** which is not defined in the HAP, causing the compilation failure, with the message "Property '_XX_' does not exist on type 'typeof BuildProfile'".

**Solution**

You can use either of the following methods to solve this problem:

1\. Configure the same custom parameter **BuildProfileFields** in the HAP as in the HSP.

2\. Configure the same custom parameter **buildProfileFields** in the project-level **build-profile.json5** file. In this way, the custom parameter in the HSP takes effect globally.

**Scenario 3:**

The used custom parameter **BuildProfile** is marked in red by the compiler, causing the build failure, with the message "Property xxx does not exist on type 'ypeof BuildProfile'".

**Solution**

Ensure that the custom parameter is added to **buildProfileFields** in the **build-profile.json5** file of the current module.
