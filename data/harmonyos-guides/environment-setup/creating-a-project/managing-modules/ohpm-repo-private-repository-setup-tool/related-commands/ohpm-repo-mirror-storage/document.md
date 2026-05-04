# ohpm-repo mirror\_storage

Synchronizes packages to SFTP storage.

#### Prerequisites

-   The [start](../ohpm-repo-start/document.md) or [restart](../ohpm-repo-restart/document.md) command has been successfully executed, and the ohpm-repo service has been successfully started.
-   The type of the data storage module **db** must be **mysql**, and the type of the file storage module **store** must be **sftp**.

#### Command Format

ohpm-repo mirror\_storage <source\_sftp> <target\_sftp> <target> \[options\]

#### Description

This command requires that the type of the file storage plugin module be **sftp**. It synchronizes the packages that meet the **<_target_\>** condition from the source SFTP directory to the target SFTP directory.

#### Parameters

## <source\_sftp>

-   Type: string
-   Mandatory parameter

You must append the **<_source\_sftp_\>** parameter to the **mirror\_storage** command to specify the name of the source SFTP directory.

## <target\_sftp>

-   Type: string
-   Mandatory parameter

You must append the **<_target\_sftp_\>** parameter to the **mirror\_storage** command to specify the name of the target SFTP directory.

## <target>

-   Type: string
-   Mandatory parameter
-   Format: \[<@scope>/\]<pkg>\[<@version>\] or @all
-   Note: **<_@scope_\>** and **<_@version_\>** are optional. Set **<_pkg_\>** to the package name.

You must append the **<_target_\>** parameter to the **mirror\_storage** command to specify a package or use **@all** to specify all packages.

#### Options

## failed

-   Default value: none
-   Type: none

You can append the **\--failed** option to the **mirror\_storage** command. In this case, only the packages that are not processed in the download error log and meet the **<_target_\>** condition are synchronized. If the synchronization is successful, the corresponding error log is set to **handled**.

#### Example

Run the following command to synchronize the **repo\_sftp2\_mirror\_gxy07056@2.0.0** package:

ohpm-repo mirror\_storage test\_one\_sftp test\_two\_sftp repo\_sftp2\_mirror\_gxy07056@2.0.0

Note: Synchronize the **repo\_sftp2\_mirror\_gxy07056@2.0.0** package from the SFTP directory **test\_one\_sftp** to **test\_two\_sftp**.

Below is an output example:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/qAYRG4oVQ1mbKrJR_9Tr3w/en-us_image_0000002515498266.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2D3758CDD3AC716549D2B524CE4B029B7845E6B38EB006D04318479F66E5A326)
