# Is the underlying running environment of ArkTS code self-developed or open-sourced (such as v8 or jscore)? Is the same running environment reused for React Native code?

1\. The system uses ArkCompiler to execute the bytecode in the application package. The bytecode is generated after the ArkTS, TS, or JS source code is compiled using the ArkCompiler toolchain.

2\. For React Native, the JS source code runs on the V8 engine provided by the system.
