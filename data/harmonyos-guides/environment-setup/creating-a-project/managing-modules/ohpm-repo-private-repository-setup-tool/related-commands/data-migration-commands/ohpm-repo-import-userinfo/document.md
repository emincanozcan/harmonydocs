# ohpm-repo import\_userinfo

Imports the user database data.

#### Prerequisites

The [export\_userinfo](../ohpm-repo-export-userinfo/document.md) command has been successfully executed.

#### Command Format

ohpm-repo import\_userinfo <zip\_file> \[options\]

#### Description

Imports the user database data to ohpm-repo based on the provided .zip file.

#### Parameters

## <zip\_file>

-   Type: string
-   Mandatory parameter

You must append the **<_zip\_file_\>** parameter to the **import\_userinfo** command to specify the .zip file exported by running the [export\_userinfo](../ohpm-repo-export-userinfo/document.md) command.

#### Options

## clean-db

-   Default value: false
-   Type: Boolean

You can append the **\--clean-db** parameter to the **import\_userinfo** command to clear the database data before importing data.

#### Example

Run the following command:

ohpm-repo import\_userinfo <zip\_file> --clean-db

Below is an output example:

PS D:\\> ohpm-repo import\_userinfo D:\\export\_userInfo\_1754738056722.zip --clean-db
\[2025-08-09T19:19:31.623\] \[INFO\] default - verifying the validity of the meta crypto component.
\[2025-08-09T19:19:31.633\] \[INFO\] default - the meta crypto component is verified successfully.
\[2025-08-09T19:19:31.639\] \[INFO\] default - initialize "file database" successfully.
\[2025-08-09T19:19:31.660\] \[INFO\] default - all database data has been cleaned.
\[2025-08-09T19:19:31.660\] \[INFO\] default - importing data in the 'user.json' file.
...
\[2025-08-09T19:19:31.673\] \[INFO\] default - importing data in the 'system\_security.json' file.
\[2025-08-09T19:19:31.674\] \[INFO\] default - data import finished.
