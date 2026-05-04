# ohpm-repo remove\_instance

Removes the local host instance.

#### Prerequisites

-   The [start](../ohpm-repo-start/document.md) or [restart](../ohpm-repo-restart/document.md) command has been successfully executed, and the ohpm-repo service has been successfully started.
-   The type of the data storage module **db** must be **mysql**, and the type of the file storage module **store** must be **sftp** or **custom**.

#### Command Format

ohpm-repo remove\_instance

#### Description

Stops the current ohpm-repo service and removes the instance information of the local host from MySQL and SFTP. This command requires that the data storage module **db** must use MySQL and the file storage module **store** must use SFTP or a custom implementation.

#### Example

Run the following command:

ohpm-repo remove\_instance

Below is an output example:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/jFEGPc9ZSnq3yLk5zddNag/en-us_image_0000002501068646.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=37D8167C804F7301927ADBF0D8BB2CD21F8C92DC10FB31B65572BA7B9B29D1D7 "Click to enlarge")
