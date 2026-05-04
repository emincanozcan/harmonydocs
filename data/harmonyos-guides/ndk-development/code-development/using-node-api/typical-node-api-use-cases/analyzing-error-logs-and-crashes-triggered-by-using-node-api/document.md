# Analyzing Error Logs and Crashes Triggered by Using Node-API

The maintenance and debugging measures mentioned in this topic rely on the Ark runtime multi-thread check. Therefore, you are advised to enable this feature before debugging. For details about how to enable Ark runtime multi-thread check, see [Analyzing CPP Crash](../../../../../coding-and-debugging/analyzing-logs-and-faults/fault-analysis/arkcompiler-runtime-detection/document.md).

Unless otherwise specified, the maintenance and debugging measures used in this topic will interrupt the process once the Ark runtime multi-thread check is enabled.

#### Inconsistent napi\_env Between the Data Being Used and the Data Being Created

## Logs

The inconsistency in **napi\_env** occurs in the following scenarios:

1.  The **napi\_env** of the called Node-API is inconsistent with that used to create the Node-API struct.
    
    **Log**
    
    param env not equal to its owner.
    
2.  The **napi\_env** of the called Node-API is consistent with that used to create the Node-API struct, but the original **napi\_env** has been destroyed.
    
    **Log**
    
    1.  For the methods other than thread-safe functions, the log information is as follows:
        
        owner env has been destroyed, owner id: <owner id> , current env id: <current id>.
        
    2.  For thread-safe functions, the log information is as follows:
        
        current tsfn was created by dead env, owner id: <owner id>, current env id: <current id>
        

The following APIs may trigger this error:

1.  napi\_get\_reference\_value
2.  napi\_delete\_reference\*
3.  napi\_queue\_async\_work
4.  napi\_queue\_async\_work\_with\_qos
5.  napi\_cancel\_async\_work
6.  napi\_call\_threadsafe\_function\*
7.  napi\_release\_threadsafe\_function\*

The APIs with an asterisk (\*) can only trigger the log information in the second scenario. The APIs without an asterisk (\*) can trigger the log information in both scenarios.

## Example

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/OBxhEiThTb2RPG3pQutznw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062132Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E4AB3DD0F0E870000BC4EE8842E45C51184C97CE093CF94D93480B06DBD8C8AB)

The following code is intended only to create exception scenarios and trigger DFX error logs. Do not apply it to your code before you fully understand its purpose.

**Utility Class**

Define a utility class to construct the two exception scenarios.

#define CHECK(cond)                                                 \\
    do {                                                            \\
        if (!(cond)) {                                                 \\
            OH\_LOG\_FATAL(LOG\_APP, "Failed to check \`" #cond "\`");   \\
            std::abort();                                           \\
        }                                                           \\
    } while(0)
#define CHECK\_EQ(lhs, rhs) CHECK(lhs == rhs)
#define CHECK\_NE(lhs, rhs) CHECK(lhs != rhs)
#define CHECK\_NOT\_NULL(val) CHECK(val != nullptr)

#define STRICT\_NAPI\_CALL(call)                                      \\
    do {                                                            \\
        napi\_status ret = (call);                                   \\
        if (ret != napi\_ok) {                                       \\
            OH\_LOG\_FATAL(LOG\_APP, "Failed to execute \`" #call "\`, " \\
                "return code is: %{public}d", ret);                 \\
            std::abort();                                           \\
        }                                                           \\
    } while(0)

class CallbackInfo {
public:
    CallbackInfo(napi\_env env, napi\_callback\_info info)
        : env\_(env)
    {
        napi\_get\_cb\_info(env, info, &argc\_, nullptr, &thisVar\_, &data\_);
        if (argc\_ > 0) {
            argv\_ = new napi\_value\[argc\_\];
            CHECK\_NOT\_NULL(argv\_);
            memset(argv\_, 0, sizeof(argv\_));
            napi\_get\_cb\_info(env, info, &argc\_, argv\_, nullptr, nullptr);
        }
    }
    ~CallbackInfo()
    {
        if (argc\_ > 0) {
            delete\[\] argv\_;
            argv\_ = nullptr;
        }
    }

    inline size\_t GetArgc() const { return argc\_; }
    inline napi\_value\* GetArgs() const { return argv\_; }

    inline napi\_value GetArg(size\_t index) const
    {
        if (index >= argc\_) {
            napi\_value undefined = nullptr;
            napi\_get\_undefined(env\_, &undefined);
            return undefined;
        }
        return argv\_\[index\];
    }
    inline napi\_value operator\[\](size\_t index) const
    {
        return GetArg(index);
    }

private:
    napi\_env env\_ { nullptr };
    size\_t argc\_ { 0 };
    napi\_value\* argv\_ { nullptr };
    napi\_value thisVar\_ { nullptr };
    void\* data\_ { nullptr };
};

// Construct napi\_env with the same address (or different addresses) to trigger different DFX information.
class EngineProxy {
public:
    EngineProxy()
    {
        STRICT\_NAPI\_CALL(napi\_create\_ark\_runtime(&env\_));
        // 5: makes easier reuse of the napi\_env address.
        for (int i = 0; i < 5; i++) {
            RecreateOnce();
        }
    }

    ~EngineProxy()
    {
        STRICT\_NAPI\_CALL(napi\_destroy\_ark\_runtime(&env\_));
    }

    inline bool RecreateSame()
    {
        return Recreate(true);
    }

    inline bool RecreateDiff()
    {
        return Recreate(false);
    }

    inline operator napi\_env() const
    {
        return env\_;
    }

    // Re-create napi\_env until the address is the same as (or different from) the original napi\_env.
    bool Recreate(bool requireSame)
    {
        const char\* recreateTypeTag = requireSame ? "same" : "different";
        napi\_env old = env\_;
        for (int i = 0; i < MAX\_RETRY\_TIMES; i++) {
            if (RecreateOnce(old) == requireSame) {
                OH\_LOG\_INFO(LOG\_APP, "Succeed to recreate env with %{public}s pointer "
                    "address after retried %{public}d times.", recreateTypeTag, i);
                return true;
            }
        }
        OH\_LOG\_ERROR(LOG\_APP, "Failed to recreate env with %{public}s pointer "
            "address after retried %{public}d times.", recreateTypeTag, MAX\_RETRY\_TIMES);
        return false;
    }

private:
    // Re-create napi\_env and return whether the new address is the same as the original address.
    bool RecreateOnce(napi\_env old = nullptr)
    {
        STRICT\_NAPI\_CALL(napi\_destroy\_ark\_runtime(&env\_));
        STRICT\_NAPI\_CALL(napi\_create\_ark\_runtime(&env\_));
        return env\_ == old;
    }

    napi\_env env\_ {nullptr};
    
    constexpr static int MAX\_RETRY\_TIMES = 1 << 8;
};

**napi\_ref APIs**

Sample code of **napi\_get\_reference\_value** and **napi\_delete\_reference**:

/\*
 \* API declaration index.d.ts
 \* const triggerDFXGetRef: (samePtr: boolean) => void;
 \*/
napi\_value TriggerDFXGetRef(napi\_env env, napi\_callback\_info cbinfo)
{
    CallbackInfo info(env, cbinfo);
    bool same = true;
    STRICT\_NAPI\_CALL(napi\_get\_value\_bool(env, info\[0\], &same));
    std::thread(\[\](bool same) {
        EngineProxy localEnv;
        napi\_value obj = nullptr;
        STRICT\_NAPI\_CALL(napi\_create\_object(localEnv, &obj));
        napi\_ref ref = nullptr;
        // napi\_create\_reference creates a strong reference for the JS object. You need to use napi\_delete\_reference to destroy the reference. Otherwise, the JS object cannot be reclaimed, causing memory leaks.
        napi\_create\_reference(localEnv, obj, 1, &ref);
        if (!localEnv.Recreate(same)) {
            if (ref != nullptr) {
                napi\_delete\_reference(localEnv, ref);
            }
            return;
        }
        napi\_value result = nullptr;
        napi\_get\_reference\_value(localEnv, ref, &result);
        if (ref != nullptr) {
            napi\_delete\_reference(localEnv, ref);
        }
    }, same).detach();
    return nullptr;
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXDelRef: () => void;
 \*/
napi\_value TriggerDFXDelRef(napi\_env, napi\_callback\_info info)
{
    std::thread(\[\]() {
        EngineProxy localEnv;
        napi\_value obj = nullptr;
        STRICT\_NAPI\_CALL(napi\_create\_object(localEnv, &obj));
        napi\_ref ref = nullptr;
        // Call napi\_delete\_reference to destroy the reference to avoid memory leaks.
        napi\_create\_reference(localEnv, obj, 1, &ref);
        if (!localEnv.RecreateSame()) {
            if (ref != nullptr) {
                napi\_delete\_reference(localEnv, ref);
            }
            return;
        };
        if (ref != nullptr) {
            napi\_delete\_reference(localEnv, ref);
        }
    }).detach();
    return nullptr;
}

**napi\_async\_work APIs**

Sample code of **napi\_queue\_async\_work**, **napi\_queue\_async\_work\_with\_qos**, and **napi\_cancel\_async\_work**:

/\*
 \* The macro EXPAND\_ASYNC\_WORK\_CASE provides the following variables for op:
 \* @variable napi\_env localEnv
 \* @variable napi\_async\_work work
 \*/
#define EXPAND\_ASYNC\_WORK\_CASE(name, op)                                           \\
napi\_value name(napi\_env env, napi\_callback\_info cbinfo)                           \\
{                                                                                  \\
    CallbackInfo info(env, cbinfo);                                                \\
    bool same = true;                                                              \\
    STRICT\_NAPI\_CALL(napi\_get\_value\_bool(env, info\[0\], &same));                    \\
    std::thread(\[\](bool same) {                                                    \\
        EngineProxy localEnv;                                                      \\
        napi\_async\_work work = nullptr;                                            \\
        {                                                                          \\
            napi\_value taskName = nullptr;                                         \\
            napi\_create\_string\_utf8(localEnv, #name, NAPI\_AUTO\_LENGTH, &taskName); \\
            /\* Do not use an empty execute callback to create napi\_async\_work. \*/                    \\
            /\* Memory leak may occur here, which is only for DFX maintenance and debugging. \*/                            \\
            napi\_create\_async\_work(localEnv, nullptr, taskName,                    \\
                \[\](napi\_env, void\*) {}, \[\](napi\_env, napi\_status, void\* ) {},      \\
                nullptr, &work);                                                   \\
            if (!localEnv.Recreate(same)) {                                        \\
                if (work != nullptr) {                                             \\
                    napi\_delete\_async\_work(localEnv, work);                        \\
                }                                                                  \\
                return;                                                            \\
            }                                                                      \\
        }                                                                          \\
        (op);                                                                      \\
        if (work != nullptr) {                                                     \\
            napi\_delete\_async\_work(localEnv, work);                                \\
        }                                                                          \\
    }, same).detach();                                                             \\
    return nullptr;                                                                \\
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXQueueWork: (samePtr: boolean) => void;
 \* const triggerDFXQueueWorkWithQos: (samePtr: boolean) => void;
 \* const triggerDFXCancelWork: (samePtr: boolean) => void;
 \*/
EXPAND\_ASYNC\_WORK\_CASE(TriggerDFXQueueWork,
    napi\_queue\_async\_work(localEnv, work))
EXPAND\_ASYNC\_WORK\_CASE(TriggerDFXQueueWorkWithQos,
    napi\_queue\_async\_work\_with\_qos(localEnv, work, napi\_qos\_default))
EXPAND\_ASYNC\_WORK\_CASE(TriggerDFXCancelWork,
    napi\_cancel\_async\_work(localEnv, work))

#undef EXPAND\_ASYNC\_WORK\_CASE

**napi\_threadsafe\_function APIs**

Sample code of **napi\_call\_threadsafe\_function** and **napi\_release\_threadsafe\_function**:

/\*
 \* The macro EXPAND\_THREADSAFE\_FUNCTION\_CASE provides the following variables for op:
 \* @variable napi\_env localEnv
 \* @variable napi\_threadsafe\_function tsfn
 \*/
#define EXPAND\_THREADSAFE\_FUNCTION\_CASE(name, op)                                       \\
    napi\_value name(napi\_env, napi\_callback\_info info) {                                \\
        std::thread(\[\]() {                                                              \\
            EngineProxy localEnv;                                                       \\
            napi\_threadsafe\_function tsfn = nullptr;                                    \\
            {                                                                           \\
                napi\_value taskName = nullptr;                                          \\
                napi\_create\_string\_utf8(localEnv, "Test", NAPI\_AUTO\_LENGTH, &taskName); \\
                // napi\_create\_threadsafe\_function creates a thread-safe function.      \\
                // After the task is complete, call napi\_release\_threadsafe\_function to release it.
                napi\_create\_threadsafe\_function(                                        \\
                    localEnv, nullptr, nullptr, taskName, 0, 1, nullptr,                \\
                    \[\](napi\_env, void \*, void \*) {}, nullptr,                           \\
                    \[\](napi\_env, napi\_value, void \*, void \*) {}, &tsfn);                \\
                if (status != napi\_ok) {                                                \\
                    OH\_INFO\_ERROR(LOG\_APP,"napi\_create\_threadsafe\_function failed");    \\
                    return nullptr;                                                     \\
                }                                                                       \\
                if (!localEnv.RecreateSame()) {                                         \\
                    return;                                                             \\
                };                                                                      \\
            }                                                                           \\
            (op);                                                                       \\
        }).detach();                                                                    \\
        return nullptr;                                                                 \\
    }

/\*
 \* API declaration index.d.ts
 \* const triggerDFXTsfnCall: () => void;
 \* const triggerDFXTsfnRelease: () => void;
 \*/
EXPAND\_THREADSAFE\_FUNCTION\_CASE(TriggerDFXTsfnCall,
    napi\_call\_threadsafe\_function(tsfn, nullptr, napi\_tsfn\_nonblocking))
EXPAND\_THREADSAFE\_FUNCTION\_CASE(TriggerDFXTsfnRelease,
    napi\_release\_threadsafe\_function(tsfn, napi\_tsfn\_release))

#undef EXPAND\_THREADSAFE\_FUNCTION\_CASE

#### Cross-Thread Calls

## Logs

Most Node-API interfaces are not thread-safe. Additional measures are used to locate the errors caused by improper use of Node-API interfaces.

Unless otherwise specified, the maintenance and debugging measures used in this topic will interrupt the process once the Ark runtime multi-thread check is enabled.

**Log**

current napi interface cannot run in multi-thread, thread id: <env tid>, current thread id: <current tid>

The following APIs may trigger this type of error:

1.  napi\_add\_env\_cleanup\_hook\*
2.  napi\_remove\_env\_cleanup\_hook\*
3.  napi\_add\_async\_cleanup\_hook
4.  napi\_set\_instance\_data
5.  napi\_get\_instance\_data

When the triggering conditions are met in the debugging process, the APIs with an asterisk (\*) can print the ERROR log with call stack information instead of interrupting the process.

## Example

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/wFdhG-uMQtm8iLmiX-LKlg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062132Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8048D925B21171B82B06EFAD9906574107A8D17C86CC7CE079FD4D946F76E227)

The following code is intended only to create exception scenarios and trigger DFX error logs. Do not apply it to your code before you fully understand its purpose.

**env\_cleanup\_hook APIs**

Sample code of **napi\_add\_env\_cleanup\_hook** and **napi\_remove\_env\_cleanup\_hook**:

static void EnvCleanUpCallback(void \*arg) {
    char\* data = reinterpret\_cast<char \*>(arg);
    delete data;
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXClnAddXT: () => void;
 \*/
napi\_value TriggerDFXClnAddXT(napi\_env env, napi\_callback\_info info)
{
    char\* data = new char;
    CHECK\_NOT\_NULL(data);
    \*data = '\\0';
    std::thread(\[\](napi\_env env, char\* data) {
        napi\_add\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    }, env, data).join();
    napi\_remove\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    delete data;
    return nullptr;
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXClnAddMT: () => void;
 \*/
napi\_value TriggerDFXClnAddMT(napi\_env env, napi\_callback\_info info)
{
    char\* data = new char;
    CHECK\_NOT\_NULL(data);
    \*data = '\\0';
    napi\_add\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    napi\_add\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    napi\_remove\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    delete data;
    return nullptr;
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXClnRmXT: () => void;
 \*/
napi\_value TriggerDFXClnRmXT(napi\_env env, napi\_callback\_info info)
{
    char\* data = new char;
    CHECK\_NOT\_NULL(data);
    \*data = '\\0';
    napi\_add\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    std::thread(\[\](napi\_env env, char\* data) {
        napi\_remove\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
        delete data;
    }, env, data).join();
    return nullptr;
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXClnRmMT: () => void;
 \*/
napi\_value TriggerDFXClnRmMT(napi\_env env, napi\_callback\_info info)
{
    char\* data = new char;
    CHECK\_NOT\_NULL(data);
    \*data = '\\0';
    napi\_add\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    napi\_remove\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    // Ensure consistency in parameters used for registering and deregistering cleanup hooks. It is more important than the errors caused by repeated deregistration.
    napi\_remove\_env\_cleanup\_hook(env, EnvCleanUpCallback, reinterpret\_cast<void \*>(data));
    delete data;
    return nullptr;
}

**async\_cleanup\_hook APIs**

Sample code of **napi\_add\_async\_cleanup\_hook**:

static void AsyncCleanupCallback(napi\_async\_cleanup\_hook\_handle handle, void \*)
{
    napi\_remove\_async\_cleanup\_hook(handle);
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXAsyncAddXT: () => void;
 \*/
napi\_value TriggerDFXAsyncAddXT(napi\_env env, napi\_callback\_info info)
{
    std::thread(\[\](napi\_env env) {
        napi\_add\_async\_cleanup\_hook(env, AsyncCleanupCallback, nullptr, nullptr);
    }, env).join();
    return nullptr;
}

**instance\_data APIs**

Sample code of **napi\_set\_instance\_data** and **napi\_get\_instance\_data**:

/\*
 \* API declaration index.d.ts
 \* const triggerDFXInsSetXT: () => void;
 \*/
napi\_value TriggerDFXInsSetXT(napi\_env env, napi\_callback\_info info)
{
    std::thread(\[\](napi\_env env) {
        napi\_set\_instance\_data(env, nullptr, \[\](napi\_env, void \*, void \*) {}, nullptr);
    }, env).join();
    return nullptr;
}

/\*
 \* API declaration index.d.ts
 \* const triggerDFXInsGetXT: () => void;
 \*/
napi\_value TriggerDFXInsGetXT(napi\_env env, napi\_callback\_info info)
{
    std::thread(\[\](napi\_env env) {
        void \*data = nullptr;
        napi\_get\_instance\_data(env, &data);
    }, env).join();
    return nullptr;
}
