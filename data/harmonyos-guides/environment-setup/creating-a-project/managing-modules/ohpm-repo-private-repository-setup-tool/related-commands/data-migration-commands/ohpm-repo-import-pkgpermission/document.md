# ohpm-repo import\_pkgPermission

Since ohpm-repo 5.4.0, package permission data can be imported.

#### Prerequisites

The [export\_userinfo](../ohpm-repo-export-userinfo/document.md), [import\_userinfo](../ohpm-repo-import-userinfo/document.md), [batch\_download](../ohpm-repo-batch-download/document.md), [batch\_publish](../ohpm-repo-batch-publish/document.md), and [export\_pkgPermission](../ohpm-repo-export-pkgpermission/document.md) commands have been successfully executed. Ensure that the package files, users, and organizations specified for each package exist.

#### Command Format

ohpm-repo import\_pkgPermission <pkg\_permission\_list> \[options\]

#### Description

Imports package permission data to ohpm-repo using the provided .json file containing the package permission data.

#### Parameters

## <pkg\_permission\_list>

-   Type: string
-   Mandatory parameter

Append **_<pkg\_permission\_list>_** to the **import\_pkgPermission** command to specify the .json file exported by running the [export\_pkgPermission](../ohpm-repo-export-pkgpermission/document.md) command.

#### Options

## \--mode

-   Type: string
-   Mandatory parameter

Specifies the import mode of package permissions. It is configured after the **import\_pkgPermission** command using the format **\--mode <mode>**. The mode can be **merge-origin**, **merge-target**, or **override**.

**merge-origin**: Preserves the visibility configuration of the source data and merges the package permissions from the source data and the ohpm-repo (favoring the ohpm-repo permissions in case of conflict), taking the union of the permissions.

| 
Source Visibility

 | 

ohpm-repo Visibility

 | 

Final Visibility

 | 

Final Package Permissions

 |
| :-- | :-- | :-- | :-- |
| 

Readable by authorized users only

 | 

Readable by authorized users only

 | 

Readable by authorized users only

 | 

Union of owner, maintainer, and viewer permissions for both the source data and ohpm-repo

 |
| 

Readable by any user

 |
| 

Readable by any user

 | 

Readable by authorized users only

 | 

Readable by any user

 | 

Union of owner and maintainer permissions for both the source data and ohpm-repo

 |
| 

Readable by any user

 |

**merge-target**: Preserves the visibility configuration of ohpm-repo and merges the package permissions from the source data and the ohpm-repo (favoring the ohpm-repo permissions in case of conflict), taking the union of the permissions.

| 
Source Visibility

 | 

ohpm-repo Visibility

 | 

Final Visibility

 | 

Final Package Permissions

 |
| :-- | :-- | :-- | :-- |
| 

Readable by authorized users only

 | 

Readable by authorized users only

 | 

Readable by authorized users only

 | 

Union of owner, maintainer, and viewer permissions for both the source data and ohpm-repo

 |
| 

Readable by any user

 |
| 

Readable by authorized users only

 | 

Readable by any user

 | 

Readable by any user

 | 

Union of owner and maintainer permissions for both the source data and ohpm-repo

 |
| 

Readable by any user

 |

**override**: Deletes all package permission data of the corresponding package in ohpm-repo, and replaces with the source data.

| 
Source Visibility

 | 

ohpm-repo Visibility

 | 

Final Visibility

 | 

Final Package Permissions

 |
| :-- | :-- | :-- | :-- |
| 

Readable by authorized users only

 | 

Readable by authorized users only

 | 

Readable by authorized users only

 | 

Owner, maintainer, and viewer permissions for the source data

 |
| 

Readable by any user

 |
| 

Readable by any user

 | 

Readable by authorized users only

 | 

Readable by any user

 | 

Owner and maintainer permissions for the source data

 |
| 

Readable by any user

 |

\--target-repo

-   Default value: none
-   Type: string

If the .json file exported using the [export\_pkgPermission](../ohpm-repo-export-pkgpermission/document.md) command contains only the package permission data of one repository, you can configure **\--target-repo <string>** after the **import\_pkgPermission** command to specify the name of the repository to be imported.

#### Example

Importing package permissions in **merge-origin** mode

ohpm-repo import\_pkgPermission <pkg\_permission\_list> --mode merge-origin

Below is an output example:

PS D:\\> ohpm-repo import\_pkgPermission D:\\packagePermission\_1758008466123.json --mode merge-origin
...
\[2025-09-17T14:44:38.451\] \[INFO\] default - > start importing package permissions to the "ohpm" repository.
\[2025-09-17T14:44:38.459\] \[INFO\] default - import package permissions completed.
