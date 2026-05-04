# What should I do if fs.open fails to read the application sandbox path?

**Symptom**

After the path of an audio clip in the demo is obtained, it is converted into a URI and passed to another application for use. When the sandbox path of the application file obtained through the context is passed to **fs.open**, an error is reported.

**Solution**

During file sharing, obtain the UID and GID of the current application, and use **fs.chown** to modify the file owner, that is, change the UID and GID to those of the application.
