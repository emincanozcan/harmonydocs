# Overview of ArkGuard for Source Code Obfuscation

ArkGuard is a source code obfuscation tool that converts variable, function, class, and file names into short, meaningless identifiers. This makes it harder to deduce code purposes through inspection. Additionally, the shortened names in obfuscated code help reduce package size.

This section describes how to use ArkGuard for source code obfuscation. It aims to assist you in efficiently applying obfuscation to your source code, thereby increasing its complexity and making reverse engineering more challenging.

-   [ArkGuard Principles and Capabilities for Source Code Obfuscation](../arkguard-principles-and-capabilities-for-source-code-obfuscation/document.md): describes the scope of obfuscation capabilities, obfuscation process, usage of obfuscation options and retention options, strategies for merging obfuscation rules, and the earliest API versions where obfuscation features are available.
    
-   [Using ArkGuard for Source Code Obfuscation](../using-arkguard-for-source-code-obfuscation/document.md): offers step-by-step instructions on enabling source code obfuscation, setting custom obfuscation rules, and viewing obfuscation effects. It also explains how to perform stack trace deobfuscation in case of errors.
    
-   [Package-specific Source Code Obfuscation Recommendations](../package-specific-source-code-obfuscation-recommendations/document.md): provides tailored obfuscation strategies for different package types, such as HAP, HAR, and HSP.
    
-   [Common Issues with ArkGuard in Source Code Obfuscation](../common-issues-with-arkguard-in-source-code-obfuscation/document.md): summarizes common abnormal scenarios encountered during code obfuscation, along with troubleshooting methods and solutions for typical error cases. It aims to help you quickly identify and resolve problems that arise during code obfuscation.
