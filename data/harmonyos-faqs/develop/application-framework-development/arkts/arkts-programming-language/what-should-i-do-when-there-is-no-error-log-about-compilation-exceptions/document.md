# What should I do when there is no error log about compilation exceptions?

**Symptom**

The error message "Failed to execute es2abc" is displayed, but no specific error log is provided. As a result, the problem is difficult to locate and analyze.

**Background**

A large amount of deeply nested code is used, such as hundreds of layers of if-else statements, type conversions, and nested parentheses. During compilation, recursive calls exceed the stack capacity limit, leading to a crash of es2abc without any related error logs.

**Locating**

On Windows, you can open the Event Viewer, choose **Windows Logs** > **Application**, and look for the corresponding timestamp. If you find the crash log for es2abc.exe and the exception code is 0xc00000fd, it indicates that the crash is caused by a stack overflow.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/mk33ugx9Szy7EhpnCwlICQ/en-us_image_0000002229604157.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062543Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B63F5F58C838DD8B2CC5F4795CDD070544EE1AE78ED54CBCE7C7FF66736D999E)

On macOS, access Console, navigate to **Crash Reports**, find **es2abc**, and double-click it to view the crash log.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/q6p5LU1SROmyLhkQahc3lQ/en-us_image_0000002194318388.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062543Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9AB747799907B9E304BCEE17A25F68EB37E92756C6CED6FFA112DF99199BCB38)If the following information is displayed, the call stack repeatedly calls the same function. It indicates that excessive recursion has led to a stack overflow.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/ToCKYqmWSr-6DqsV_tloCQ/en-us_image_0000002194158780.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062543Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=60D541AD516E457278F665676687702941B66BBF41120F7B6556C205DA28C789)

**Solution**

Check the code to identify any instances of extensive nested structures, like hundreds of layers of if-else statements, type conversions, and nested parentheses, and then proceed to break them down or enhance their efficiency.

Defective code example

An example of deeply nested code is as follows:

**if** (condition) {
     **if** (condition) {
         **if** (condition) {
             **if** (condition) {
                 **if** (condition) {
                     **if** (condition) {
                         ...
                     }
                 }
             }
         }
     }
 } 
\[
     \[
         \[
             \[
                 \[
                     \[
                         \[
                             \[
                                 ... 
                            \]
                         \]
                     \]
                 \]
             \]
         \]
     \]
 \] 

!!!!!!!!!! 
!!!!!!!!!! 
... 
!!!!!a 

**var** a = 1
a **as** Int **as** Int **as** Int **as** Int **as** Int ...
