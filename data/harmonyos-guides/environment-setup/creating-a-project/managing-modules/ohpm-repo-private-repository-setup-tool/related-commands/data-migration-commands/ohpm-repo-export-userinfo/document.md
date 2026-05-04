# ohpm-repo export\_userinfo

Exports the database data required by users.

#### Command Format

ohpm-repo export\_userinfo

#### Description

Exports the **export\_userInfo\__xxx_.zip** file that records the database data from the current working directory. The file contains the encryption component and the following ten data tables.

-   user
-   group\_member
-   public\_key
-   access\_token
-   uplink
-   uplink\_proxy
-   repo
-   repo\_permission
-   validation\_config
-   system\_security

#### Example

Run the following command:

ohpm-repo export\_userinfo

Below is an output example:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/cVh4N5wJRJGaDMuI00I58A/en-us_image_0000002500908828.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CDEFC621D79A58D59EE5DE55F671979A0C457261E3C1203A3336B79DC1FA92DF "Click to enlarge")

PS D:\\> ohpm-repo export\_userinfo
\[2025-08-09T19:14:16.721\] \[INFO\] default - initialize "file database" successfully.
\[2025-08-09T19:14:16.724\] \[INFO\] default - export the "user" table done.
\[2025-08-09T19:14:16.726\] \[INFO\] default - export the "group\_member" table done.
\[2025-08-09T19:14:16.728\] \[INFO\] default - export the "access\_token" table done.
\[2025-08-09T19:14:16.728\] \[INFO\] default - export the "public\_key" table done.
\[2025-08-09T19:14:16.730\] \[INFO\] default - export the "repo" table done.
\[2025-08-09T19:14:16.730\] \[INFO\] default - export the "repo\_permission" table done.
\[2025-08-09T19:14:16.731\] \[INFO\] default - export the "uplink" table done.
\[2025-08-09T19:14:16.732\] \[INFO\] default - export the "uplink\_proxy" table done.
\[2025-08-09T19:14:16.733\] \[INFO\] default - export the "validation\_config" table done.
\[2025-08-09T19:14:16.734\] \[INFO\] default - export the "system\_security" table done.
\[2025-08-09T19:14:16.761\] \[INFO\] default - userinfo exported completed, save the .zip file to : "D:\\export\_userInfo\_1754738056722.zip".

File structure of export\_userInfo\_1754738056722.zip

|   access\_token.json
|   group\_member.json
|   public\_key.json
|   repo.json
|   repo\_permission.json
|   system\_security.json
|   uplink.json
|   uplink\_proxy.json
|   user.json
|   validation\_config.json
\\---meta
    |   version.txt
    +---ac
    +---ce
    \\---fd
