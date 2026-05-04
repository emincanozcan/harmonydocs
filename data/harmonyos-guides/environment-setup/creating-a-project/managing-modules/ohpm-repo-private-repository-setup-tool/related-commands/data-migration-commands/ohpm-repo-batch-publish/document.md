# ohpm-repo batch\_publish

Uploads package files in batches.

#### Prerequisites

The [batch\_download command](../ohpm-repo-batch-download/document.md), [export\_userinfo command](../ohpm-repo-export-userinfo/document.md), and [import\_userinfo command](../ohpm-repo-import-userinfo/document.md) have been successfully executed. Ensure that the package file, user, and organization specified for each package exist.

#### Command Format

ohpm-repo batch\_publish <zip\_file>

#### Description

Uploads the packages to the corresponding repository in ohpm-repo in batches based on the provided .zip file.

#### Parameters

## <zip\_file>

-   Type: string
-   Mandatory parameter

The **_<zip\_file>_** parameter must be configured after the **batch\_publish** command to specify the .zip file exported by running the [batch\_download command](../ohpm-repo-batch-download/document.md).

#### Options

## \--force

-   Default value: **false**
-   Type: Boolean

Configure **\--force** after the **batch\_publish** command to select an administrator as the organization owner to automatically create an organization if the organization of a package does not exist in ohpm-repo during batch upload.

\--target-repo

-   Default value: none
-   Type: string

Since version 5.3.0, ohpm-repo supports configuration of multiple repositories. If the .zip file exported using the [batch\_download](../ohpm-repo-batch-download/document.md) command contains only one repository directory, you can append **\--target-repo <_string_\>** to the **batch\_publish** command to specify the name of the repository to which packages are uploaded. If no repository name is configured, the packages will be uploaded by default to the repository whose name matches the directory name in the .zip file exported using the [batch\_download](../ohpm-repo-batch-download/document.md) command. Otherwise, an error is reported.

#### Example

Run the following command:

ohpm-repo batch\_publish <zip\_file> --force

Below is an output example:

PS D:\\> ohpm-repo batch\_publish D:\\batch\_download\_1754735610304.zip --force
...
\[2025-08-09T19:12:01.497\] \[INFO\] default - all 6 package(s) are successfully published
\[2025-08-09T19:12:01.497\] \[WARN\] default - You are using "filedb" to store data. If you have already started a repository service, please run \`ohpm-repo restart\` to restart the service.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/4_He9_twTf-T8Zcx3jY0-Q/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5C7272EF294C813439D0F04CE6C08B80577973F4898283D8C5E72C9771B9885E)

If the data storage type of the ohpm-repo instance is **filedb**, run the **ohpm-repo restart** command to restart the ohpm-repo service so that data in the cache of the ohpm-repo instance can be refreshed. This operation will affect users who are using the ohpm-repo service. Notify them in advance.
