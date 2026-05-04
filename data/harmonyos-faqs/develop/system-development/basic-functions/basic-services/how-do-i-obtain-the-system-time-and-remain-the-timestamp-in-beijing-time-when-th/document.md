# How do I obtain the system time and remain the timestamp in Beijing time when the time zone is switched?

Use [systemDateTime.getTime()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-date-time#systemdatetimegettime10) to obtain the time elapsed since the Unix epoch. The **getTime** method obtains the Unix timestamp, which is irrelevant to the time zone. Therefore, the return timestamp is the same regardless of the time zone.
