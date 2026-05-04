# Why can't I store the data of all applications in the same directory or database, given that the sandbox mechanism used in HarmonyOS isolates application data and allows access only from its own application?

-   Storing all the application data in the same directory or database poses security risks if the data of an application in the directory or database is stolen by an attacker.
-   It may also threaten user privacy because the attacker can easily access all of the user's data.
-   Moreover, accesses to the application data in the same directory may cause data contention and affect system performance.
