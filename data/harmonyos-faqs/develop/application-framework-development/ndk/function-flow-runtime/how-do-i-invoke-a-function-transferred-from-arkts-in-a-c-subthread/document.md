# How do I invoke a function transferred from ArkTS in a C++ subthread?

1.  In the **index.d.ts** file, declare the ArkTS API.
    
    export const nativeCallArkTS: (a: object) => number;
    
2.  Implement the **NativeCallArkTS** interface on the native side.
    
    static napi\_value NativeCallArkTS(napi\_env env, napi\_callback\_info info) 
    {     
        size\_t argc = 1; 
        // Declare parameter array 
        napi\_value args\[1\] = {nullptr}; 
     
        // Retrieve the incoming parameters and sequentially place them into the parameter array 
        napi\_get\_cb\_info(env, info, &argc, args , nullptr, nullptr); 
     
        // Create an int as a parameter for ArkTS
        napi\_value argv = nullptr;     
        napi\_create\_int32(env, 2, &argv ); 
     
        // Call the incoming callback and return its result
        napi\_value result = nullptr; 
        napi\_call\_function(env, nullptr, args\[0\], 1, &argv, &result); 
        return result; 
    }
    
3.  On the ArkTS side, use nativeModule.nativeCallArkTS() to pass the callback function.
    
    // entry/src/main/ets/pages/Index.ets
    // Introduce native capabilities through import.
    import nativeModule from 'libentry.so'
    
    @Entry
    @Component
    struct Index {
      @State message: string = 'Test Node-API nativeCallArkTS result: ';
      build() {
        Row() {
          Column() {
            // Call the nativeCallArkTS method, corresponding to the Native NativeCallArkTS, and call the ArkTS function in Native.
            Text(this.message)
              .fontSize(50)
              .fontWeight(FontWeight.Bold)
              .onClick(() => {
                this.message += nativeModule.nativeCallArkTS((a: number)=> {
                  return a \* 2;
                });
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    

**Reference**

[Implementing Native APIs](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-process#implementing-native-apis)
