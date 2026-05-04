# Why does the setting of Interval to 1 not take effect in the indoor continuous positioning scenario?

The network location is returned because there is no GNSS signal indoors. The system restricts the scanning interval to 20 seconds because WLAN scanning consumes a significant amount of power. Therefore, even if interval is set to **1**, the location can be obtained only once every 20 seconds indoors.
