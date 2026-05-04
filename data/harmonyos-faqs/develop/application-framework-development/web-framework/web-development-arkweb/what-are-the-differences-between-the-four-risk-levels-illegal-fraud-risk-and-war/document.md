# What are the differences between the four risk levels illegal, fraud, risk, and warning when using the Web component to access a page? Does the risk levels can be customized?

-   **THREAT\_ILLEGAL** and **THREAT\_FRAUD** indicate that the access is forbidden and the **Continue** button is unavailable.
-   **THREAT\_RISK** indicates that the access is forbidden, but the **Continue** button is available.
-   **THREAT\_WARNING** indicates that the Web kernel does not intercept the request, displays a warning message, and there is no **Continue** button.

Currently, the risk-based access control cannot be customized, and no related callback is provided.

**Reference**

[ThreatType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-basic-components-web-e#threattype11)
