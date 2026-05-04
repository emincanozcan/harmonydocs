# How do I use the char pointer to construct an ArrayBuffer on the native side?

Use **napi\_create\_arraybuffer**.

#include "CharToArrBuffer.h" 
napi\_value CharToArrBuffer::TestCharBuf(napi\_env env, napi\_callback\_info info) { 
    napi\_value result = nullptr; 
    char \*buf = nullptr; 
    // Create an Array buffer 
    napi\_create\_arraybuffer(env, 100, reinterpret\_cast<void \*\*>(&buf), &result); 
    // Assign an ArrayBuffer 
    for (int i = 0; i < 100; i++) { 
        buf\[i\] = i + 2; 
    } 
    return result; 
}
