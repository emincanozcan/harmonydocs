# CryptoExtensionAbility Extension Capability Overview

**CryptoExtensionAbility** is a derived class of [ExtensionAbility](../../../../../../application-framework/ability-kit/stage-model-development/stage-model-application-components/extensionability-component/document.md) in the stage model.

**CryptoExtensionAbility** provides the API definitions required for external key management extension capabilities for driver vendors, including APIs for resource opening or closing, PIN code authentication, signing and signature verification, and certificate export.

**CryptoExtensionAbility** can isolate the implementation differences of underlying hardware (Ukey driver) vendors.

If a third-party driver HAP needs to define its external key management extension capabilities, the following steps are required:

First, the HAP inherits **CryptoExtensionAbility** and implements the related APIs. Then, it registers the capabilities using the Provider registration API. Finally, HUKS and certificate management open the key management extension capabilities for applications.

#### Core Capability Implementation

**CryptoExtensionAbility** provides the following capabilities:

1.  Device management: A single **ExtensionAbility** can connect to multiple Ukey devices, and the maximum number of Ukey devices is 10.
2.  Handle management: Application-based handle resource management is supported for the same Ukey resource (for example, the keys in a container).
    -   Multiple HarmonyOS applications can access the same Ukey key resource. For example, after HarmonyOS application 1 opens container A, HarmonyOS application 2 can also open container A.
    -   Multiple HarmonyOS applications can perform operations on the same Ukey key resource. For example, after HarmonyOS application 1 performs private key signing on container A, HarmonyOS application 2 can also perform private key signing on container A after verifying the PIN. The two applications do not affect each other.
3.  Key session management: Three-segment key management is supported. A single signature verification requires the cooperation of three functions [onInitSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoextensionability#cryptoextensionabilityoninitsession), [onUpdateSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoextensionability#cryptoextensionabilityonupdatesession), and [onFinishSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoextensionability#cryptoextensionabilityonfinishsession) in three steps, and session management and key session status caching also need to be supported.
    -   **init**: Initializes the key session and returns the session handle information.
    -   **update**: Passes group data, performs cryptographic operations on the group data, updates the key session information, and returns the intermediate data (if any).
    -   **finish**: Passes the last group of data, returns the key, ends the key session, and returns the final result.
4.  Authentication state management: Application-based authentication state management is supported. For application A in the same UKey, after HarmonyOS application 1 verifies the PIN of application A, HarmonyOS application 2 needs to verify the PIN again if it wants to access application A.
5.  Certificate query: Enumeration of all certificates and query of certificates in a single container based on certificate type are supported.
