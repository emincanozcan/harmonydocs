# ohpm-repo export\_pkgPermission

Since ohpm-repo 5.4.0, the package permission data can be exported.

#### Command Format

ohpm-repo export\_pkgPermission \[option\]

#### Description

Exports the **packagePermission\__xxx_.json** file that records package permissions in the current working directory.

#### Options

## \--repos

-   Default value: none

-   Type: string

Append **\--repos <_string_\>** to the **export\_pkgPermission** command to export the package permissions of the specified repositories in ohpm-repo. Multiple repositories are separated by commas (,), for example, **export\_pkgPermission --repos one,two**, which exports the package permissions of repositories **one** and **two**. If this parameter is not set, the package permissions of all repositories in ohpm-repo are exported by default.

#### Example

**Export the package permissions of all repositories in ohpm-repo**:

ohpm-repo export\_pkgPermission

The following is an output example:

PS D:\\> ohpm-repo export\_pkgPermission
...
\[2025-09-16T14:58:24.806\] \[INFO\] default - successfully exported all package permissions: saved to "D:\\packagePermission\_1758005904806.json".

// The packagePermission\_1758005904806.json file records the package permissions of all repositories in ohpm-repo.
\[
  {
    "repoName": "groupone",
    "packageName": "testone",
    "readPolicy": 1, // Visibility configuration of the package (1: readable by any user, 2: readable by authorized users only)
    "packagePermission": {
      "admin": 4, // Permissions of the user named admin for this package (1: viewer permissions, 2: maintainer permissions, 4: owner permissions)
      "user": 2,
    }
  },
  ...
  {
    "repoName": "ohpm",
    "packageName": "testtwo",
    "readPolicy": 2,
    "packagePermission": {
      "admin": 2,
      "user": 4,
    }
  }
\]

**Export the package permissions of the ohpm repository from ohpm-repo**:

ohpm-repo export\_pkgPermission --repos ohpm

The following is an output example:

PS D:\\> ohpm-repo export\_pkgPermission --repos ohpm
... 
\[2025-09-16T15:41:06.124\] \[INFO\] default - successfully exported all package permissions for the specified repository: saved to "D:\\packagePermission\_1758008466123.json".

// The packagePermission\_1758008466123.json file records the package permissions of the ohpm repository in ohpm-repo.
\[
  {
    "repoName": "ohpm",
    "packageName": "testtwo",
    "readPolicy": 2,
    "packagePermission": {
      "admin": 2,
      "user": 4,
    }
  },
  ...
\]
