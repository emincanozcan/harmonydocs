# Are napi\_env and napi\_value instances shared across Worker threads?

**Question**

Are instances such as **napi\_env** and **napi\_value** shared among Worker threads? If these objects are statically held on the native side and both the main thread and Worker thread access them, would a conflict occur?

**Answer**

Instances such as **napi\_env** and **napi\_value** are not shared among Worker threads. If these objects are statically held in C++ and both the main thread and Worker thread access them, a conflict occurs. To avoid this problem, you are advised to use independent **napi\_env** and **napi\_value** instances in each Worker, instead of statically holding them in C++ code.
