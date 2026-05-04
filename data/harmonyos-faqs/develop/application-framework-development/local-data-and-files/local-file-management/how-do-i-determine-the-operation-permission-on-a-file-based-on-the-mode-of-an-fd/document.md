# How do I determine the operation permission on a file based on the mode of an FD?

**Question**

Why is the mode passed in **fs.open** is different from the mode obtained by **fs.stat**?

In some cases, before calling an API that requires an FD as the input parameter, I need to check the permission on the file based on the mode corresponding to the FD. For example, before calling the API used to write data, I need to call **fs.stat** to obtain the mode so as to determine whether the file is writeable.

**Answer**

The mode obtained by **fs.stat** specifies the permission on the file. For example, the octal value of 432 is 660, which is the default permission for the sandbox directory. The mode passed in **fs.open** is the permission assigned to the file to be opened. The system does not provide an API for obtaining the value of this mode, because it is a known value.

(1) You can pass in the mode in **fs.open**, but the value obtained is already known by the user.

(2) The mode obtained by **fs.stat** is the permission on the file, not the operation permission that the application has for the file.
