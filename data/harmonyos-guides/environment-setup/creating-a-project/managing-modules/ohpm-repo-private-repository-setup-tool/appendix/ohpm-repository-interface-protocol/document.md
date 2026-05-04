# ohpm Repository Interface Protocol

#### Overview

The ohpm client interacts with the ohpm-repo repository through REST APIs, including:

1.  **Fetch Metadata**: obtains the metadata of a third-party library. The download address of the third-party library is also part of the metadata. A specific download operation may be implemented by ohpm-repo, or may be implemented by using a [storage plugin](../storage-plug-in-customization/document.md) via another file service. Regardless of the implementation, when the ohpm client sends a request to the download URL, it must be configured with read-only or read-write authentication if [anonymous access](../../functions/system-settings/document.md#section71112584105) is disabled on ohpm-repo. To download successfully, the ohpm client must carry the corresponding access token in the **Authorization** header field of the HTTP request. If the simplified metadata is required, include the **x-ohpm-metadata-type** header field with its value set to **"install+v1"** in the download request to retrieve it.
2.  **Login (optional)**: logs in on the client. When public and private key authentication is used, the ohpm client obtains a token from ohpm-repo through the **Login** API. This token is then included in the **Authorization** field of the HTTP header when APIs such as **publish**, **unpublish**, and **dist-tags** are called. If the access token authentication mode is used instead, the **Login** API does not need to be implemented.
3.  **Login\_pss (optional)**: functions the same as the **Login** API. Compared with the **Login** API, it has upgraded its signature algorithm, changing from the traditional RSA-SHA256 to the RSA-PSS (Probabilistic Signature Scheme) padding mode.
4.  **Publish**: publishes a third-party library to ohpm-repo. This operation requires read-write authentication.
5.  **Unpublish**: removes a third-party library (either a specific version or the entire package) from ohpm-repo. This operation requires read-write authentication.
6.  **Ping**: checks the network connectivity with ohpm-repo. No authentication is required.
7.  **DistTags**: manages tags, including adding, updating, and deleting tags. The read-write authentication is required before operation. To query all tags of a package, reuse the **Fetch Metadata** API. If [anonymous access](../../functions/system-settings/document.md#section71112584105) is disabled on ohpm-repo, authentication with a read-only or read-write access token is required. If [anonymous access](../../functions/system-settings/document.md#section71112584105) is enabled by default, no authentication is needed.
8.  **Versions**: returns a paginated list of third-party library versions, sorted by release time in ascending order. The page number and number of items per page can be set via the **pageNum** and **pageSize** options.

When the ohpm client accesses ohpm-repo, two authentication modes are supported: public and private key and access token.

-   When public and private key authentication is used, the ohpm client obtains a token from ohpm-repo through the **Login** API (for details about how to generate a token, see the definition of the **Login** API). This token is then included in the **Authorization** field of the HTTP header when APIs such as **publish**, **unpublish**, and **dist-tags** are called. The token has the read and write permissions.
-   When using access token authentication, you need to configure [AccessToken](../../functions/authentication-management/document.md#section1631316181327) on the ohpm client. Access tokens are classified into read-only access tokens and read-write access tokens by permission scope. When the ohpm client accesses ohpm-repo, the **Authorization** field in the **HTTP header** carries the corresponding access token. When **Fetch Metadata** is called with [anonymous access](../../functions/system-settings/document.md#section71112584105) disabled, the system prioritizes the read-only access token for authentication, falling back to the read-write access token if none is found. For all other APIs requiring read and write permissions, only a read-write access token is recognized. Access tokens are typically generated on the ohpm-repo management page. Alternatively, they can be issued by a [custom authentication plugin](../authentication-plug-in-customization/document.md), where a dedicated authentication service generates the token, and its API is used to perform the authentication process.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/9myJpM6tQCyXYKHC-SQC3Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=68172801578CC57BF107096890739BA02EE17197101163E43AFBCF14F0C8D00E)

Since ohpm-repo 5.4.3 Beta, the simplified metadata of third-party libraries can be obtained.

#### Fetch Metadata

Returns the metadata of a specified package.

GET <router-prefix>/:group?/:package\_name

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

group

 | 

string

 | 

No

 | 

Organization name, which starts with @, for example, **@ohos**.

 |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name (excluding the organization part).

 |

**Request example** (requesting an in-app HAR package **@test/package1**):

Request method: GET
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/@test/package1
Request header:
authorization: NjJmNjFhODI3N2ZlNDUwMzlhYmUwNjQxZjQ3ZTNhZDU=

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

authorization

 | 

string

 | 

Yes

 | 

Read-only or read-write access token. This is an optional field, but must be provided if ohpm-repo is configured to disallow anonymous access.

 |
| 

x-ohpm-metadata-type

 | 

string

 | 

No

 | 

Type of the metadata to be returned. If the value is set to **"install+v1"**, the simplified metadata is returned.

 |

**Failed response example** (requesting the in-app HAR package **@test/package1**):

{
    "code": 1018,
    "message": "package not found: @test/package1"
}

The failed response body contains two fields, as described in the following table.

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

code

 | 

number

 | 

Yes

 | 

Error code for the response failure.

 |
| 

message

 | 

string

 | 

Yes

 | 

Error message for the response failure.

 |

**Successful response example** (requesting the in-app HAR package **@test/package1**):

{
  "\_id": "@test/package1",
  "name": "@test/package1",
  "description": "Please describe the basic information.",
  "dist-tags": {
    "latest": "2.0.0"
  },
  "versions": {
    "1.0.0": {
      "name": "@test/package1",
      "version": "1.0.0",
      "description": "Please describe the basic information.",
      "main": "Index.ets",
      "author": {
        "name": "apple11",
        "url": "",
        "email": ""
      },
      "license": "Apache-2.0",
      "dependencies": {
      },
      "artifactType": "original",
      "\_nodeVersion": "20.14.0",
      "\_ohpmVersion": "ohpm-repo-5.0.3",
      "\_id": "@test/package1@1.0.0",
      "dist": {
        "integrity": "sha512-UAPn6H3lsqQvwmevJSbWWv52PA8Ii6rgutLeJnVAHkNrUX2isytQ2pkzjodHuroYb64XKcwg+E6I8tUcFxwF3A==",
        "tarball": "https://myohpmrepo.com/repos/ohpm/@test/package1/-/@test/package1-1.0.0.har"
      }
    },
    "2.0.0": {
      "name": "@test/package1",
      "version": "2.0.0",
      "description": "Please describe the basic information.",
      "main": "Index.ets",
      "author": {
        "name": "apple11",
        "url": "",
        "email": ""
      },
      "license": "Apache-2.0",
      "dependencies": {
      },
      "artifactType": "original",
      "\_nodeVersion": "20.14.0",
      "\_ohpmVersion": "ohpm-repo-5.0.3-rc.2",
      "\_id": "@test/package1@2.0.0",
      "dist": {
        "integrity": "sha512-6C47XiyVfUAljbS2d08LWEJE2dZHPFi6SNYEsR0REQVKUwlNKf6hNI8wKaI0dHCmDPhQPymOdGeTF+2E3fZWgQ==",
        "tarball": "https://10.70.95.74:8077/ohpm/@test/package1/-/@test/package1-2.0.0.har"
      }
    }
  },
  "\_rev": "2",
  "time": {
    "1.0.0": "2024-06-26T14:48:17.302+08:00",
    "created": "2024-06-26T14:48:17.302+08:00",
    "modified": "2024-06-26T14:48:27.785+08:00",
    "2.0.0": "2024-06-26T14:48:27.785+08:00"
  }
}

To retrieve the simplified metadata, include the request header field **x-ohpm-metadata-type** with its value set to **"install+v1"**. The top-level response object retains only the following four fields: **name**, **packageType**, **versions**, and **dist-tags**. Within each object in the **versions** array, only these eight fields are preserved: **name**, **version**, **dependencies**, **dynamicDependencies**, **dist**, **packageType**, **debug**, and **\_ohpmVersion**.

{
  "name": "@test/package1",
  "dist-tags": {
    "latest": "2.0.0"
  },
  "versions": {
    "1.0.0": {
      "name": "@test/package1",
      "version": "1.0.0",
      "dependencies": {
      },
      "\_ohpmVersion": "ohpm-repo-5.0.3",
      "dist": {
        "integrity": "sha512-UAPn6H3lsqQvwmevJSbWWv52PA8Ii6rgutLeJnVAHkNrUX2isytQ2pkzjodHuroYb64XKcwg+E6I8tUcFxwF3A==",
        "tarball": "https://myohpmrepo.com/repos/ohpm/@test/package1/-/@test/package1-1.0.0.har"
      }
    },
    "2.0.0": {
      "name": "@test/package1",
      "version": "2.0.0",
      "dependencies": {
      },
      "\_ohpmVersion": "ohpm-repo-5.0.3-rc.2",
      "dist": {
        "integrity": "sha512-6C47XiyVfUAljbS2d08LWEJE2dZHPFi6SNYEsR0REQVKUwlNKf6hNI8wKaI0dHCmDPhQPymOdGeTF+2E3fZWgQ==",
        "tarball": "https://10.70.95.74:8077/ohpm/@test/package1/-/@test/package1-2.0.0.har"
      }
    }
  }
}

## Metadata Response Data Description

The response data contains eight first-level fields, which are described as follows:

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

\_id

 | 

string

 | 

Package name, which is used as the primary key ID of the database.

 |
| 

\_rev

 | 

number

 | 

Package versions.

 |
| 

name

 | 

string

 | 

Package name.

 |
| 

description

 | 

string

 | 

Package description.

 |
| 

dist-tags

 | 

json

 | 

All tags of the package.

 |
| 

versions

 | 

json

 | 

All version data of the package.

 |
| 

packageType

 | 

string

 | 

Package type. For details, see the description.

 |
| 

time

 | 

json

 | 

Package release time.

 |

1.  **name**: package name, which can contain the organization name, for example, **@myscop/myhsplib**.
2.  **dist-tags**: the mapping between package tags and package versions. Each package has a **latest** tag to maintain the latest version.
3.  **packageType** (optional): the type of the package. The **packageType** field exists in the metadata only when the requested package is an HSP package, and the value must be **InterfaceHar**.
4.  **time**: release time of all versions of the maintenance package. **created** indicates the release time of the first version of the package, and **modified** indicates the release time of the last version of the package.

The **versions** field in the first-level fields contains all version data of the package, which is described as follows.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

\_id

 | 

string

 | 

**_Package name_@_Package version_**, for example, **@myscope/myhsplib@1.0.0**.

 |
| 

\_nodeVersion

 | 

string

 | 

Node.js version for publishing.

 |
| 

\_ohpmVersion

 | 

string

 | 

Version of the ohpm client for publishing.

 |
| 

name

 | 

string

 | 

Package name.

 |
| 

version

 | 

string

 | 

Package version.

 |
| 

description

 | 

string

 | 

Package description.

 |
| 

author

 | 

json

 | 

Package author information.

 |
| 

repository

 | 

string

 | 

Source code repository address of the package.

 |
| 

license

 | 

string

 | 

Project open-source license of the package. For details, see the description below.

 |
| 

packageType

 | 

string

 | 

Package type. For details, see the description.

 |
| 

dependencies

 | 

json

 | 

Package runtime dependency.

 |
| 

devDependencies

 | 

json

 | 

Package development dependency.

 |
| 

dynamicDependencies

 | 

json

 | 

Package dynamic dependency (only for HSP packages).

 |
| 

types

 | 

string

 | 

Package type declaration file.

 |
| 

main

 | 

string

 | 

Entry file of the package.

 |
| 

dist

 | 

json

 | 

SSRI value and download address of the maintenance package. For details, see the description.

 |
| 

hspType

 | 

string

 | 

HSP Package type. For details, see the description.

 |
| 

compatibleSdkVersion

 | 

string

 | 

SDK version.

 |
| 

compatibleSdkType

 | 

string

 | 

SDK type.

 |
| 

nativeComponents

 | 

array

 | 

Native .so dependencies.

 |
| 

size

 | 

num

 | 

Package size.

 |
| 

fileNum

 | 

num

 | 

Number of package files.

 |
| 

userName

 | 

string

 | 

User name for obtaining metadata.

 |
| 

userRole

 | 

string

 | 

User role for obtaining metadata.

 |

1.  **author**: describes the author of the package. Specifically:
    -   **name** (mandatory): author name.
    -   **url** (optional): home page address of the author.
    -   **email** (optional): email address of the author.
2.  **license**: open-source license of the current project. It follows the [SPDX license](https://spdx.org/licenses/) specification. If the license is GPL, it is recommended that **repository** be specified.
3.  **packageType**: describes the type of the package. The **packageType** field exists in the metadata only when the requested package is an HSP package, and the value must be **InterfaceHar**.
4.  **hspType**: type of the HSP package. When **packageType** is set to **InterfaceHar**, the **hspType** field must exist. Currently, only in-app HSP(bundle\_app) is supported.
5.  **types**: specifies the file name of the package type definition. If you use ArkTS to define a new type and provide it to other developers, you have to specify the declaration file, which is usually a **.d.ts** or **.d.ets** file. If the package is an HSP package, the file must exist.
6.  **main**: specifies the entry file to be loaded. If **types** does not exist, **main** must exist.
7.  **dist**: SSRI value and download address of the maintenance package. The specific fields are as follows:
    -   **integrity**: indicates the [SSRI](https://w3c.github.io/webappsec/specs/subresourceintegrity/) value of the .har file, which is used for integrity check.
    -   **tarball**: URL for downloading the .har file.
    -   **integrity\_hsp**: when **hspType** of the package is **bundle\_app**, the .hsp file exists. This field is the SSRI value of the .hsp file.
    -   **resolved\_hsp**: URL for downloading the .hsp file.

#### Login

Log in to the client and obtain the token required for uploading packages, removing packages, and editing tags.

POST <router-prefix>/login

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

ohpm-repo repository address

 | 

string

 | 

Yes

 | 

Domain name or IP address of the ohpm-repo repository that is set up.

 |
| 

repo\_name

 | 

string

 | 

Yes

 | 

Name of the repository to be accessed.

 |

**Request example**:

Request method: POST
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/login
Request header:
command: login;
Request body (JSON format):
{
  "publishId": "95115BAFDE",
  "timestamp": 1702088629606,
  "nonce": "e3b3d53f91d0488f9838c86e306ca9f5",
  "signature": "qXYUnUK8Quy95a...",
  "version": "v1"
}

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |

The request body contains the following five fields:

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

version

 | 

string

 | 

(Mandatory) Protocol version.

 |
| 

publishId

 | 

string

 | 

(Mandatory) Publish ID.

 |
| 

timestamp

 | 

number

 | 

(Mandatory) Publish timestamp.

 |
| 

nonce

 | 

string

 | 

(Mandatory) Random number.

 |
| 

signature

 | 

string

 | 

(Mandatory) Signature value. For details, see the description.

 |

1\. **publishId**: publish ID generated by ohpm-repo. The publish ID is bound to a user. The publish ID of each user is unique and is configured by **publish\_id** in the **.ohpmrc** file on the client.

2\. **timestamp**: timestamp, in milliseconds.

3\. **nonce**: **uuidv4** random number that is dynamically generated when the client logs in.

4\. **signature**: When a user logs in to the client, the signature is generated by combining the protocol version, publish ID, publish timestamp, and random number in the **v{_version_}-{_publishId_}-{_timestamp_}-{_nonce_}** format using a private key and the RSA-SHA-256 algorithm.

**Successful response example**:

{
  "success": true,
  "token": "7100c3f38dddf3cf8234...."
}

The successful response body contains two fields, as described in the following table.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

success

 | 

boolean

 | 

Whether the response is successful. The value is **true**.

 |
| 

token

 | 

string

 | 

Token returned after the successful authentication.

 |

**Failed response example**:

{
    "success": false,
    "error": "The timestamp is expired"
}

The failed response body contains two fields, as described in the following table.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

success

 | 

boolean

 | 

Whether the response is successful. The value is **false**.

 |
| 

error

 | 

string

 | 

Returned error cause of the authentication failure.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/j7y6u4LRRrCamIXviCJBxw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4172C4E9A19A17A712F1133285A1A4CC79EC7BA85ABD3ABC421F7B963FF1673E)

token: authentication information generated by ohpm-repo when public and private key authentication is used. You can upload and remove packages and edit tags only after the authentication information is checked to be valid.

#### Publish

## Uploading a HAR/HSP Package to ohpm-repo

PUT <router-prefix>/:package\_name

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/tPE4LxrvSb62hRnkAuHQnQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2C4FEED64797746C0D58F2B31BD3953A10118E8BA34D2572E216E88E4AB510F5)

If the package name contains an organization name, the value of **_package\_name_** is the URL-encoded package name. For example, if the package name is **@myscope/mypkg**, the value of **_package\_name_** is **@myscope%2fmypkg**.

Request example (for example, uploading an in-app HSP **@myscope/myhsppkg**):

Request method: PUT
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/@myscope%2fmypkg
Request header:
command: publish
Authorization:<token>
**Request body** (metadata of the package, generated by the ohpm client):
{
  "\_id": "@myscope/myhsppkg",
  "name": "@myscope/myhsppkg",
  "packageType": "InterfaceHar",
  "description": "Please describe the basic information.",
  "dist-tags": {
    "latest": "1.0.4"
  },
  "versions": {
    "1.0.4": {
      "name": "@myscope/myhsppkg",
      "version": "1.0.4",
      "description": "Please describe the basic information.",
      "author": {
        "name": "fsq",
        "url": "",
        "email": ""
      },
      "license": "Apache-2.0",
      "packageType": "InterfaceHar",
      "dependencies": {
        "pkga": "1.0.0",
        "pkgb": "1.0.0"
      },
      "types": "Index.d.ets",
      "\_nodeVersion": "16.20.1",
      "\_ohpmVersion": "1.4.0",
      "\_id": "@myscope/myhsppkg@1.0.4",
      "dist": {
        "integrity": "sha512-0bHCBS2JtlyX7Gq5q6tbO2eRRbj0RO2cAAagC/K6/zmDZHPGrnIScDkD3Yjip8I/YWq7VbY7HYlHXtcLApILVg==",
        "tarball": "https://localhost:8081/repos/ohpm/@myscope/myhsppkg/-/@myscope/myhsppkg-1.0.4.har",
        "integrity\_hsp": "sha512-3B7KlJFEHuQ9X+Zxl+oRVIL8CCczaPu2nEGQvXrULrViXuY80Ld2CnkQEVFfd/eZK6DNAFTS1wBhqOTLYtOqow=="
      }
    }
  },
  "\_attachments": {
    "@test/ohpmhsplib-1.0.4.har": {
      "content\_type": "application/octet-stream",
      "data": "H4sIAAAAAAAACu1ZUU...",
      "length": 858
    },
    "@test/ohpmhsplib-1.0.4.hsp": {
      "content\_type": "application/octet-stream",
      "data": "UEsDBAoAAAgAAAAAIU5v...",
      "length": 29185
    }
  },
  "hspType": "bundle\_app"
}

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |
| 

Authorization

 | 

string

 | 

(Mandatory) Authentication information, which is the value of **AccessToken** or the token for calling the **Login** API.

 |

The request body data contains eight first-level fields, which are described as follows.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

\_id

 | 

string

 | 

Package name, which is used as the primary key ID of the database.

 |
| 

name

 | 

string

 | 

Package name.

 |
| 

description

 | 

string

 | 

Package description.

 |
| 

dist-tags

 | 

json

 | 

All tags of the package.

 |
| 

versions

 | 

json

 | 

All version data of the package.

 |
| 

packageType

 | 

string

 | 

Package type. For details, see the description.

 |
| 

\_attachments

 | 

json

 | 

Data of the package to be published.

 |
| 

hspType

 | 

json

 | 

Type of the HSP.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/-L2nIxRTTVyEu3yFAGy0cw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=75D53EBFCD94A8752A46C6A470818452DDAD558CDD86199C123DF684D3734783)

1.  If the package to be uploaded is an in-app HSP package, the package is in .tgz format and contains .har and .hsp files. The **\_attachments** part of the metadata contains the two files.
2.  When the package to be uploaded is a HAR package, the package format must be .har.
3.  When an HSP package is uploaded, the submitted metadata contains the **packageType** field and the value is **InterfaceHar**.
4.  If the uploaded package is an in-app HSP package, the **integrity\_hsp** field exists in the **dist** field of **version** in the submitted metadata, indicating the SSRI value of the HSP.

**Successful response body example**:

{
    "code": 200,
    "message": "success",
}

**Failed response body example**:

{
    "success": false,
    "error": "<error message>",
 }

## Streaming Uploading a HAR/HSP to ohpm-repo

The ohpm client (5.0.1 and later versions) and ohpm-repo (5.0.1 and later versions) support streaming upload. When the size of the uploaded third-party package exceeds the threshold (5 MB by default, which can be customized in **.ohpmrc**), ohpm preferentially calls the streaming upload API to upload the package.

POST <router-prefix>/stream/:package\_name

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name. If the package name contains an organization name, the value of **_package\_name_** is the URL-encoded package name. For example, if the package name is **@myscope/mypkg**, the value of **_package\_name_** is **@myscope%2fmypkg**.

 |

**Request example** (uploading an in-app HSP **@myscope/myhsppkg**):

Request method: POST
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/stream/@myscope%2fmypkg
Request header:
command: publish
Authorization:<token>
Request body: in the formData format and consisting of the following parts:
(1) metadata=<file.json>: package metadata
(2) pkg\_stream=<@hsp.tgz;application/octet-stream>: file stream data of the package to be uploaded

The metadata of the request body package in the request example is as follows:

{
  "\_id": "@myscope/myhsppkg",
  "name": "@myscope/myhsppkg",
  "packageType": "InterfaceHar",
  "description": "Please describe the basic information.",
  "dist-tags": {
    "latest": "1.0.4"
  },
  "versions": {
    "1.0.4": {
      "name": "@myscope/myhsppkg",
      "version": "1.0.4",
      "description": "Please describe the basic information.",
      "author": {
        "name": "fsq",
        "url": "",
        "email": ""
      },
      "license": "Apache-2.0",
      "packageType": "InterfaceHar",
      "dependencies": {
        "pkga": "1.0.0",
        "pkgb": "1.0.0"
      },
      "types": "Index.d.ets",
      "\_nodeVersion": "16.20.1",
      "\_ohpmVersion": "1.4.0",
      "\_id": "@myscope/myhsppkg@1.0.4",
      "dist": {
        "integrity": "sha512-0bHCBS2JtlyX7Gq5q6tbO2eRRbj0RO2cAAagC/K6/zmDZHPGrnIScDkD3Yjip8I/YWq7VbY7HYlHXtcLApILVg==",
        "tarball": "https://localhost:8081/repos/ohpm/@myscope/myhsppkg/-/@myscope/myhsppkg-1.0.4.har",
        "integrity\_hsp": "sha512-3B7KlJFEHuQ9X+Zxl+oRVIL8CCczaPu2nEGQvXrULrViXuY80Ld2CnkQEVFfd/eZK6DNAFTS1wBhqOTLYtOqow=="
      }
    }
  },
  "hspType": "bundle\_app"
   "pkg": "D:\\\\basicData\\\\har\\\\package.tgz",
   "isTgz": true
}

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |
| 

authorization

 | 

string

 | 

(Mandatory) Authentication information, which is the value of **AccessToken** or the token for calling the **Login** API.

 |

The request body metadata contains nine first-level fields, which are described as follows.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

\_id

 | 

string

 | 

Package name, which is used as the primary key ID of the database.

 |
| 

name

 | 

string

 | 

Package name.

 |
| 

description

 | 

string

 | 

Package description.

 |
| 

dist-tags

 | 

json

 | 

All tags of the package.

 |
| 

versions

 | 

json

 | 

All version data of the package.

 |
| 

packageType

 | 

string

 | 

Package type. For details, see the description.

 |
| 

hspType

 | 

json

 | 

Type of the HSP.

 |
| 

pkg

 | 

string

 | 

Path of the uploaded package.

 |
| 

isTgz

 | 

boolean

 | 

Whether the package is a TGZ package.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/rZFHkKV7ShiqBwAPc_0Y8w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1A74E5F9A0169337D78AC3AAE6A746F28C1707665CD8AC222EE51A68D07FCCAB)

1.  If the package to be uploaded is an in-app HSP package, the package is in .tgz format and contains .har and .hsp files.
2.  When the package to be uploaded is a HAR package, the package format must be .har.
3.  When an HSP package is uploaded, the submitted metadata contains the **packageType** field and the value is **InterfaceHar**.
4.  If the uploaded package is an in-app HSP package, the **integrity\_hsp** field exists in the **dist** field of **version** in the submitted metadata, indicating the SSRI value of the HSP.

**Successful response body example**:

{
    "code": 200,
    "message": "success"
}

**Failed response body example**:

{
    "success": false,
    "error": "<error message>"
 }

#### Unpublish

Removes a HAR/HSP package (a version or the entire package) from ohpm-repo.

DELETE <router-prefix>/:package\_name

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/H3-rciFoRWWQBx76PeHP5w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D06850FBFB23287EED2B4230004B1F72F1BA776FF9A1CFE697306348BF9FE674)

1.  If the package name contains an organization name, the value of **_package\_name_** is the URL-encoded package name. For example, if the package name is **@myscope/myhsppkg**, the value of **_package\_name_** is **@myscope%2fmyhsppkg**.
2.  If a version is specified, add **<_version_\>** to the request body, for example, **{"version":"1.0.0"}**.
3.  If no version is specified, all versions of the package will be removed.

Request example:

Request method: DELETE
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/@myscope%2fmyhsppkg
Request header:
command: unpublish
Authorization:<token>
Request body:
{"version":"1.0.0"}

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |
| 

Authorization

 | 

string

 | 

(Mandatory) Authentication information, which is the value of **AccessToken** or the token for calling the **Login** API.

 |

**Successful response body example**:

{
    "code": 200,
    "message": "success"
}

**Failed response body example**:

{
    "success": false,
    "error": "<error message>"
 }

#### Ping

Check the network connectivity with ohpm-repo.

GET <router-prefix>/-/ping

Request example:

Request method: GET
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/-/ping

Successful response example:

{
    "code": 200,
    "message": "success"
}

Failed response body example:

{
    "success": false,
    "error": "<error message>"
 }

#### DistTags

## Adding a Tag

Adds a tag to the package.

POST <router-prefix>/-/package/:package\_name/dist-tags/:tag

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name.

 |
| 

tag

 | 

string

 | 

Yes

 | 

Tag name.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/qwuChzzwTT-ukX2tYvrBeg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=98E575F57905DB03A6E880979F66CA9F7C3F050A20F33C3ABFF0D1B82FB2C47E)

If the package name contains an organization name, the value of **_package\_name_** is the URL-encoded package name. For example, if the package name is **@myscope/mypkg**, the value of **_package\_name_** is **@myscope%2fmypkg**.

Request example (adding the tag **test** to package **@myscope/myhsppkg@1.0.0**):

Request method: POST
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/-/package/@myscope%2fmypkg/dist-tags/test
Request header:
command: dist-tags
Authorization:<token>
Request body:
{"version":"1.0.0"}

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |
| 

Authorization

 | 

string

 | 

(Mandatory) Authentication information, which is the value of **AccessToken** or the token for calling the **Login** API.

 |

Successful response example:

{
    "code": 200,
    "message": "success"
}

Failed response body example:

{
    "success": false,
    "error": "<error message>"
 }

## Updating a Tag

Changes the version number corresponding to the package tag.

PUT <router-prefix>/-/package/:package\_name/dist-tags/:tag

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name.

 |
| 

tag

 | 

string

 | 

Yes

 | 

Tag name.

 |

Request example (changing the tag **test** of package **@myscope/myhsppkg** to version **2.0.0**):

Request method: PUT
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/-/package/@myscope%2fmypkg/dist-tags/test
Request header:
command: dist-tags
Authorization:<token>
Request body:
{"version":"2.0.0"}

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |
| 

Authorization

 | 

string

 | 

(Mandatory) Authentication information, which is the value of **AccessToken** or the token for calling the **Login** API.

 |

**Successful response example**:

{
    "code": 200,
    "message": "success"
}

**Failed response body example**:

{
    "success": false,
    "error": "<error message>"
 }

## Deleting a Tag

Deletes the tag of the package.

DELETE <router-prefix>/-/package/:package\_name/dist-tags/:tag

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name.

 |
| 

tag

 | 

string

 | 

Yes

 | 

Tag name.

 |

**Request example** (deleting the tag **test** of the package **@myscope/myhsppkg**):

Request method: DELETE
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/-/package/@myscope%2fmypkg/dist-tags/test
Request header:
command: dist-tags
Authorization:<token>

The request header contains the following fields.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

command

 | 

string

 | 

(Optional) Name of the command.

 |
| 

Authorization

 | 

string

 | 

(Mandatory) Authentication information, which is the value of **AccessToken** or the token for calling the **Login** API.

 |

**Successful response example**:

{
    "code": 200,
    "message": "success"
}

**Failed response body example**:

{
    "success": false,
    "error": "<error message>"
 }

#### Versions

Displays the version list of third-party libraries. Query results are sorted by release time in ascending order and presented in paginated lists.

GET <router-prefix>/:group?/:package\_name/versions?pageNum=1&pageSize=10

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

group

 | 

string

 | 

No

 | 

Organization name, which starts with @, for example, **@ohos**.

 |
| 

package\_name

 | 

string

 | 

Yes

 | 

Package name (excluding the organization part).

 |
| 

pageNum

 | 

number

 | 

No

 | 

Page number. The value ranges from 1 to 10000.

 |
| 

pageSize

 | 

number

 | 

No

 | 

Number of versions displayed on a page. The value ranges from 1 to 500.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/lsIiJntAQau3cg7uhqz1Iw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6DF91663C5E4CE32476D2E3257ABB89B65CCDD8E3DA1A2787BFE7B6FD6864404)

If the package name contains an organization name, the value of **_package\_name_** is the URL-encoded package name. For example, if the package name is **@myscope/mypkg**, the value of **_package\_name_** is **@myscope%2fmypkg**.

Request example (viewing versions in the **@myscope/myhsppkg** package):

Request method: GET
// http://myohpmrepo.com: ohpm-repo repository address. Replace it with the domain name or IP address of the ohpm-repo repository you have set up.
// repos: fixed field.
// ohpm: name of the repository to be accessed. Replace it with the actual repository name.
Request URL: http://myohpmrepo.com/repos/ohpm/@myscope%2fmypkg/versions?pageNum=1&pageSize=10
Request header:
authorization: NjJmNjFhODI3N2ZlNDUwMzlhYmUwNjQxZjQ3ZTNhZDU=

The request header contains the following field.

| 
Attribute

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

authorization

 | 

string

 | 

Read-only or read-write access token. This is an optional field, but must be provided if ohpm-repo is configured to disallow anonymous access.

 |

**Failed response example** (requesting the in-app HAR package **@test/package1**):

{
    "code": 1018,
    "message": "package not found: @test/package1"
}

The failed response body contains two fields, as described in the following table.

| 
Attribute

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

code

 | 

number

 | 

Yes

 | 

Error code for the response failure.

 |
| 

message

 | 

string

 | 

Yes

 | 

Error message for the response failure.

 |

**Successful response example**:

{
    "code": 200,
    "body": {
        "total": 2,
        "pageNum": 1,
        "pageSize": 10,
        "rows": \["1.0.1","1.0.2"\],
        "pages": 1
    } 
}

**Failed response body example**:

{
    "code": 404,
    "error": "<error message>"
 }

#### Repository Response Codes

| 
Response code

 | 

Scope

 | 

Description

 |
| :-- | :-- | :-- |
| 

200

 | 

All interfaces of the repository

 | 

Successful.

 |
| 

400

 | 

All interfaces of the repository

 | 

Verification failure of parameter input by client, login failure.

 |
| 

401

 | 

[Publish](#section556429135411), [Unpublish](#section1569495619572), and [DistTags](#section193711821155513)

 | 

Authentication failure.

 |
| 

404

 | 

Accessing the interface that does not exist in the repository

 | 

The interface does not exist.

 |
| 

500

 | 

All interfaces of the repository

 | 

Internal service error.

 |
| 

598

 | 

[Publish](#section556429135411)

 | 

When the response status code returned by the repository upload interface is **598**, ohpm 5.0.1 or later attempts to upload the file again.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/_4yltdThRWKG6TL2jmJtNw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2FAF6E8EFD342A9A42B62BC7E2BA4BD6712C1F1AF948096B2CA4CB9663B4C483)

The [streaming upload API](#section08863329310) is supported in ohpm 5.0.1 and later versions. When ohpm calls this API, if the returned response status code is **404**, the ohpm client calls the [upload API](#section444511511524) again to upload data. To ensure compatibility with the ohpm client, ensure that the response status code **404** is returned when an interface that does not exist in the repository is accessed.
