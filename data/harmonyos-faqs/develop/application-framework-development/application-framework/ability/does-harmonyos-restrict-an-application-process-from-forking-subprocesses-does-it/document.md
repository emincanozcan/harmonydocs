# Does HarmonyOS restrict an application process from forking subprocesses? Does it allow executable files in applications to run (fork+exec) and read their own processes in ptrace mode? Will this method be restricted in the future?

**Solution**

The system restricts ordinary application from directly forking processes. On mobile devices, ordinary applications are not allowed to directly create processes. If process creation is necessary, in HarmonyOS, you must declare the necessity in the configuration file and upload the necessity description for every process when submitting your application for review. If your application uses fork to create multiple processes, it needs to be declared and reviewed in HarmonyOS. Once approved, **fork** can be used on mobile phones. However, **fork+exec** cannot be used.
