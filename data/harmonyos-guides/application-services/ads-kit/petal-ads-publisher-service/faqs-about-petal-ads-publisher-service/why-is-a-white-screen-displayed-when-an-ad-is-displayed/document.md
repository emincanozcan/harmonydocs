# Why Is a White Screen Displayed When an Ad Is Displayed?

If a white screen is displayed during ad display, the possible cause is that the ad style does not match the UI format. Banner ads are displayed using [AutoAdComponent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-autoadcomponent); native ads, splash ads, and roll ads are displayed using [AdComponent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-adcomponent); rewarded ads and interstitial ads are displayed using [showAd](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-advertising#showad).

Recommended troubleshooting procedure:

1.  Obtain and record the ad data returned when the ad is requested.
2.  Check whether the input data for ad display and the returned data of the ad request are the same.
3.  Check whether the requested ad type matches the display component being used.
