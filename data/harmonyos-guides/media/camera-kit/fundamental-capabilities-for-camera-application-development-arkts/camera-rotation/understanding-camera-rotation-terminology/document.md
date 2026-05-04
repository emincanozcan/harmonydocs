# Understanding Camera Rotation Terminology

In the process of adjusting camera rotation angles, several key terms are involved, including the device's natural orientation, camera lens installation angle, and screen display angle. Understanding these terms is essential for you to learn how the camera framework operates.

#### Device's Natural Orientation

**The natural orientation of a device** is its default positioning during use. For example, for a mobile phone, the natural orientation is portrait, with the charging port facing downwards.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/glXm6X4xREyioIZFmB_a2g/en-us_image_0000002200121830.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4EF665B67A5BF21534E71007E0E6626381F1B0411944C9C98A94102831CD4421 "Click to enlarge")

#### Screen Display Direction

**The screen display direction** is how the device should be oriented for correct viewing from the user's point of view.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/erHVv7yrRR2DBmX3AIQvOw/en-us_image_0000002235081941.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB0359B50CB06A6AA29F947A4F5D804DD236A28DAF53FCD57E7129033296C8CA "Click to enlarge")

#### Screen Rotation Angle

**The screen rotation angle** is the clockwise angle measured from the device's natural orientation to its current direction.

As shown in the figure, the included angle is the screen rotation angle, which can be obtained from [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/nIsq6datT4mYaktOJIR2Jg/en-us_image_0000002235202089.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2CBC93FF366CC059CC0E6C4310F5294FD66134F3B01613BE1F91B10320AFEC09 "Click to enlarge")

#### Camera Lens Installation Angle

**The camera lens installation angle** refers to the clockwise angle from the image capture direction of the camera to the device's natural orientation.

For example, on mobile phones, a rear camera sensor is installed horizontally, and the direction of an image captured by a rear camera in portrait mode is shown in the figure.

To align with the device's natural orientation, the image must rotate 90 degrees clockwise, meaning that **the lens installation angle of the rear camera is 90 degrees**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/R4X7KvDnQXSulr_hACI5vA/en-us_image_0000002235202093.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=28EE32F72610A4EC9C92E58CB3B72D7A51CB1D429DC6C8A663D2F009E96B2278 "Click to enlarge")

Conversely, the front camera, facing the user, **has a lens installation angle of 270 degrees** in portrait mode, as its output direction is the reverse of the rear camera's output.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/h8orDGAPTVOZxUPf1ds4tw/en-us_image_0000002200121822.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC18D78BAF07006AC66E053F4A92E11D02A9568DF9E231D8F64847153C6AB6C1 "Click to enlarge")

#### Preview Rotation Angle

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/44MEEzohQJq0UAncqgmofg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=86A5690EC14D5C25EBCE82D8E0AEC341DCDD0541F3CB8F6F7992CDA9176596C9)

You are advised to call the [API to obtain the preview rotation angle](../adjusting-camera-rotation-angles-arkts/document.md#section1819315424275) during development.

During preview, the image rotation angle is related to the screen rotation angle. The system uses the original image direction as the baseline and rotates the image based on the camera lens installation angle and the screen display compensation angle.

Formula: Image rotation angle = Camera lens installation angle + screen display compensation angle, with the latter being equivalent to the screen rotation angle.

The following uses a mobile phone as an example to describe how the camera processes an image in preview mode. The calculated angle is configured on the system side for direct display scenarios. For details about self-drawing scenarios, see [Preview Rotation Angle in Self-Drawing Scenarios](#section1926813511727).

| 
Device and Lens Direction

 | 

Processing Diagram

 |
| :-- | :-- |
| 

**Device conditions:**

The mobile phone is in portrait mode, with the charging port facing downwards.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Screen rotation angle = 0°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 0
-   **Image preview rotation angle = 90° + 0° = 90°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/t-O2tGfCSLe9P9wMTOogJw/en-us_image_0000002200281630.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D611EDC44A39221AC974885BB4338E7B42BCCEB568392F2C1B56E6DE7EE2C177 "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing leftward.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Screen rotation angle = 90°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 1
-   **Image preview rotation angle = 90° + 90° = 180°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/cFoqq7QCQ6W0vOKntrhmtw/en-us_image_0000002200121826.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1CD855227EF9443A20CA84CA63121FCAD6928FC90EAF12294757AC616F789AC5 "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in portrait mode, with the charging port facing upwards.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Screen rotation angle = 180°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 2
-   **Image preview rotation angle = 90° + 180° = 270°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/w1gmtZIZTZexRKxMQlNTEg/en-us_image_0000002235202097.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0DDAFEF8341EACA4203B53652D87EEFEBD2A1C3BDBAA95F4870DABB8D90B1EE7 "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing rightward.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Screen rotation angle = 270°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 3
-   **Image preview rotation angle = 90° + 270° = 0°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/DOk-o9VPSyWQcjaTYadS3Q/en-us_image_0000002200281634.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A0A6E880998FE1681E251D4917C1EA05D4249B3D4D2AA38FE45451C30528319D "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in portrait mode, with the charging port facing downwards.

A front camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the front camera = 270°
-   Mirrored output from the front camera
-   Screen rotation angle = 0°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 0
-   **Image preview rotation angle = 270° + 0° = 270°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/7wo2z7IBQwqYwy_pv0c8GA/en-us_image_0000002200281638.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=651B731CC91B8CD0AFF5449DE54A978BF87A429D83FACD965512B366FE8A190D "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing leftward.

A front camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the front camera = 270°
-   Mirrored output from the front camera
-   Screen rotation angle = 90°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 1
-   **Image preview rotation angle = 270° + 90° = 0°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/lUfj1vWLT12nKTqvTBnPVw/en-us_image_0000002235081937.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E25086979053528CDED7282C12903F14F296BF08C3E6E7F8124AD1E63DFC8387 "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in portrait mode, with the charging port facing upwards.

A front camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the front camera = 270°
-   Mirrored output from the front camera

-   Screen rotation angle = 180°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 2
-   **Image preview rotation angle = 270° + 180° = 90°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/U-DB47QOS9qcUAR13AQtzQ/en-us_image_0000002235202101.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3745BC69189B70BC182202FD11C4DE8760EE715EF846725DC2E9D0A150E69EBB "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing rightward.

A front camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the front camera = 270°
-   Mirrored output from the front camera

-   Screen rotation angle = 270°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 3
-   **Image preview rotation angle = 270° + 270° = 180°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/PhGgWSSCTZySmB5DG4_Agw/en-us_image_0000002235081933.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2CD4885901DD5B587AA8A625FD6C3948908DF59AB94449268F8EBD32F8C683A3 "Click to enlarge")

 |

#### Preview Rotation Angle in Self-Drawing Scenarios

In self-drawing scenarios, applications obtain images and then use graphics processing libraries like libyuv or OpenGL for secondary processing. This generates new image data, which is subsequently sent to a display device for rendering.

A typical implementation involves using a callback stream created by ImageReceiver, where the application layer functions as the consumer to handle operations such as image rotation, thereby meeting the preview angle requirements in self-drawing scenarios. The preview angles in self-drawing scenarios are slightly different from those described in [Preview Rotation Angle](#section11826104333019).

The primary differences are seen in scenarios involving the use of a front camera for previewing.

-   In self-drawing scenarios, the image can be rotated first based on the camera's installation angle, then mirrored, and finally rotated again to match the screen angle, as illustrated in [Preview Rotation Angle](#section11826104333019). However, this approach involves multiple steps and is therefore not recommended.
-   You can also adopt a method of rotating first and then mirroring. This approach requires consideration of both horizontal and vertical mirroring. The figure below shows the specific processing steps. For details about the code implementation, see [Normalization of Preview Angles in Self-Drawing Scenarios](../adjusting-camera-rotation-angles-arkts/document.md#section339313511321).

| 
Device and Lens Direction

 | 

Processing Diagram

 |
| :-- | :-- |
| 

**Device conditions:**

The mobile phone is in portrait mode, with the charging port facing downwards.

A front camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the front camera = 270°
-   Mirrored output from the front camera
-   Screen rotation angle = 0°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 0
-   **Image preview rotation angle = 270° + 0° = 270°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Aobehc1uTSCoxYFI8hrOJw/en-us_image_0000002205145706.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BCADF1CB1AB78811EF33FF76D5A91A765ACA0CFBB0DF234F255574AD5B68629A "Click to enlarge")

 |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing leftward.

A front camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the front camera = 270°
-   Mirrored output from the front camera
-   Screen rotation angle = 90°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 1
-   **Image preview rotation angle = 270° + 90° = 0°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/o0kcH2l8TtqvfMCMntU2sQ/en-us_image_0000002240071945.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D633B2AF3E666620C2329A6F9CE43ACB248C4C45F78488D454300201686D7B1B "Click to enlarge")

 |

#### Photo or Video Capture Angle

During photo capture or video recording, the image rotation angle is related to the gravity direction of the device (specified by the device rotation angle).

-   When the rear camera is used for capture, the formula is as follows: Image rotation angle = [Camera lens installation angle](#section1283585910517) + Gravity direction.
-   When the front camera is used for capture, the formula is as follows: Image rotation angle = [Camera lens installation angle](#section1283585910517) - Gravity direction.

| 
Device and Lens Direction

 | 

Processing Diagram

 |
| :-- | :-- |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing leftward.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Device rotation angle = 90°
-   **Image preview rotation angle = 90° + 90° = 180°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/T201dl5HSpqYY4oC6tOVYg/en-us_image_0000002295390465.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F23BFD58CDC9DBEA5F6B7AF06C411009D86D4E86075835C7BE47F8D57DE6F7C3 "Click to enlarge")

 |

The application needs to listen for the [SensorId.GRAVITY](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-sensor#gravity9-1) event to obtain the gravity sensor data in the x, y, and z directions, and calculate the device rotation angle. For details, see [Calculating the Device Rotation Angle](../adjusting-camera-rotation-angles-arkts/document.md#section2034473052817).
