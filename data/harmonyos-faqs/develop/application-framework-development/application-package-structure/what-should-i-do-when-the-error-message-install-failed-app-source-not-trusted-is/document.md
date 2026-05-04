# What should I do when the error message "INSTALL\_FAILED\_APP\_SOURCE\_NOT\_TRUSTED" is displayed while the hdc command is used to install a release HAP package on the device?

**Symptom**

When the hdc command is used to install a release HAP package on the mobile phone, the error message "INSTALL\_FAILED\_APP\_SOURCE\_NOT\_TRUSTED" is displayed.

**Solution**

The signing certificate issued by AppGallery Connect is intended only for application distribution and release, not for local installation. In addition, the signature center only issues profiles for pre-installed applications, and these profiles do not support local debugging or installation.

**Reference**

[Debugging Overview](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-debug-device)
