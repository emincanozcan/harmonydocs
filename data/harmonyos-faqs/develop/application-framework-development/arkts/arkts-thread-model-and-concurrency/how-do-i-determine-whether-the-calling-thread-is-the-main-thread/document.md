# How do I determine whether the calling thread is the main thread?

You can use the **process** API to obtain the PID and TID. If they are the same, the calling thread is the main thread.

Refer to the code snippet below.

import { process } from '@kit.ArkTS'

function isMainThread(): boolean {
  return process.pid == process.tid;
}

On the native side, call **getpid()** to obtain the PID and **syscall** to obtain the TID.

Refer to the code snippet below.

#include <unistd.h> 
#include <thread> 
#include <sys/syscall.h> 
 
bool isMainThread() { 
  pid\_t pid = getpid(); 
  pid\_t tid = syscall(SYS\_gettid); 
  if (pid == tid) { 
    return true; 
  } else { 
    return false; 
  } 
}
