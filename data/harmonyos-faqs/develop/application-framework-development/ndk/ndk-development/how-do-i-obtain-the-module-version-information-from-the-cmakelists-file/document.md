# How do I obtain the module version information from the CMakeLists file?

**Question**

The version of a HAR module is set to **1.0.0** in **oh-package.json5**. The module contains C++ code, and the content of a file varies according to the version. Therefore, the file used in the build varies with the version. The **CMAKE\_VERSION** variable can be used to obtain the CMake version information, but cannot obtain the HAR version information. How do I obtain the version in the **oh-package.json5** file of the HAR module in **CMakeLists** to match the .cpp file?

**Answer**

You can convert the JSON string and compare it with the version number.

cmake\_minimum\_required(VERSION 3.4.1)
project(CmakeModuleInfo)

set(JSON\_FILE\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR}/../../../oh-package.json5)
file(READ ${JSON\_FILE\_PATH} JSON\_STRING)
message("json string:${JSON\_STRING}")
if("${JSON\_STRING}" MATCHES "1.0.0")
set(SRC\_LIST napi\_init.cpp)
else()
set(SRC\_LIST hello.cpp)
endif()
message("src\_file:${SRC\_LIST}")

set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
include\_directories(${NATIVERENDER\_ROOT\_PATH}
                    ${NATIVERENDER\_ROOT\_PATH}/include)

add\_library(entry SHARED ${SRC\_LIST})
target\_link\_libraries(entry PUBLIC libace\_napi.z.so)
