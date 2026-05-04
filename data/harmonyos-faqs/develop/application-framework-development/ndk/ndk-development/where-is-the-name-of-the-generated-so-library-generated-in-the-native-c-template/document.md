# Where is the name of the generated .so library generated in the native C++ template defined, and which parameters must match the module name?

The case of the module name to import must be the same as that registered. For example, if the module name is **entry**, the .so file name must be **libentry.so**, and the **nm\_modname** field in **napi\_module** must be entry. When importing the module in ArkTS, use **import xxx from 'libentry.so'**.
