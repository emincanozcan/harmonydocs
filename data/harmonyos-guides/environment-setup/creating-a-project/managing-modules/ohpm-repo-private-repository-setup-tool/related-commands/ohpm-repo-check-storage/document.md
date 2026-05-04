# ohpm-repo check\_storage

Checks the integrity of the packages stored in SFTP.

#### Prerequisites

-   The [start](../ohpm-repo-start/document.md) or [restart](../ohpm-repo-restart/document.md) command has been successfully executed, and the ohpm-repo service has been successfully started.
-   The type of the data storage module **db** must be **mysql**, and the type of the file storage module **store** must be **sftp**.

#### Command Format

ohpm-repo check\_storage <target> \[options\]

#### Description

Checks whether the packages stored in SFTP exist and are complete based on the metadata. This command requires that the data storage module **db** must use MySQL and the file storage module **store** must use SFTP.

#### Parameters

## <target>

-   Type: string
-   Mandatory parameter
-   Format: \[<@scope>/\]<pkg>\[<@version>\] or @all
-   Note: **<_@scope_\>** and **<_@version_\>** are optional. **<_pkg_\>** indicates the package name.

You must append the **<_target_\>** parameter to the **check\_storage** command to specify the package to be checked or use **@all** to check all packages.

#### Options

## failed

-   Default value: none
-   Type: none

You can append the **\--failed** option to the **check\_storage** command to check only the packages that are not processed in the download error log and meet the _<target>_ condition.

#### Example

Run the following command to check the integrity of the **@ohos/basic-ftp** package:

ohpm-repo check\_storage @ohos/basic-ftp

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/4mK9_GzCQW-NnRNpr3fchg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BF4701D9E1513A6E1E72A04C046F61AA30C44E6D708002734EEECCF60CC4B977)

Check the integrity of the **@ohos/basic-ftp** package in all SFTP storage directories.

Below is an output example:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/-gwlglNaSB-J3gMbayS5sA/en-us_image_0000002500908854.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C8F7FB601018CCB71B9B0CF82F1AB642C9C469815AE0221BCFC673B6B0E1E0AF "Click to enlarge")
