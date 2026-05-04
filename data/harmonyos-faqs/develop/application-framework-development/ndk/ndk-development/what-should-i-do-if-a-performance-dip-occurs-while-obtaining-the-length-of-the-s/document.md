# What should I do if a performance dip occurs while obtaining the length of the string passed from ArkTS on the native side?

**Symptom**

The **NAPI\_AUTO\_LENGTH** macro can be used to calculate the length of the string passed from ArkTS. However, frequent use of NAPI\_AUTO\_LENGTH in the conversion of an ArkTS string into a C char\[\] array increases the memory overhead and affects the performance.

**Solution**

You can use the fifth parameter **napi\_get\_value\_string\_utf8()** to obtain the length of the string passed from ArkTS. The fifth parameter is a pointer to a variable of the size\_t type. It holds the length of the string when the function is called successful. You can allocate a char array of a proper size based on this value.

The procedure is as follows:

1.  Call **napi\_get\_value\_string\_utf8** to obtain the length of the string.
2.  Allocate memory space for the char array based on the length obtained.
    
    When allocating the memory, increase the length by 1 to allow a terminator **\\0** to be added to the end of the string.
    
3.  Call **napi\_get\_value\_string\_utf8** again to obtain the content of the string.

Sample code:

static napi\_value TestFunc(napi\_env env, napi\_callback\_info info) 
{ 
    size\_t argc = 1; 
    napi\_value args\[1\] = {nullptr}; 
    napi\_get\_cb\_info(env, info, &argc, args , nullptr, nullptr); 
     
    size\_t len = 0; 
    napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &len);    // Get string length to len 
    char\* buf = new char\[len+1\];                                   // Allocate a char array of appropriate size
    napi\_get\_value\_string\_utf8(env, args\[0\], buf, len + 1, &len);  // get string 
    // ... 
}
