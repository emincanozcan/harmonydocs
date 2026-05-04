# Introduction

#### Overview

24-hour power-consuming component usage statistics events are used to collect power consumption statistics of an application within a day, including the usage duration and detailed power consumption information in the foreground and background. The application power consumption data is collected and reported at 00:00 every day.

For details about how to use the HiAppEvent APIs to subscribe to 24-hour power-consuming component usage statistics events, see the following topic. Currently, only the ArkTS APIs are provided.

-   [Event Subscription (ArkTS)](../event-subscription-arkts/document.md)

#### Event Detection Principles

Based on the power consumption maintenance and debugging statistics service (**XPower**) of the **hiview** process, the 24-hour power-consuming component usage statistics is implemented as follows:

1.  Component power consumption modeling: Build the power consumption model of the components based on the power consumption features of different components (such as the screen, Wi-Fi, audio, Bluetooth, modem, and CPU). For example, the power consumption of the screen is related to the screen brightness, refresh frame rate, and display content.
2.  During device running, XPower collects the status data of the power consumption features of the components in real time and estimates their power consumption based on the component power consumption model.
3.  The power consumption of a component is subject to the applications that use the component. When multiple applications use a component, XPower allocates the power consumption of the component to these applications, but the allocation may not be even.
4.  At 00:00 every day, XPower collects statistics on the power consumption of all components of an application within 24 hours and reports the statistics to the application through this event.

#### params

The **params** attribute in the 24-hour power-consuming component usage statistics event information is described as follows.

| 
**Name**

 | 

**Type**

 | 

**Description**

 |
| :-- | :-- | :-- |
| 

time

 | 

number

 | 

Event timestamp, in milliseconds.

 |
| 

bundle\_version

 | 

string

 | 

Bundle version.

 |
| 

bundle\_name

 | 

string

 | 

Bundle name.

 |
| 

begin\_time

 | 

number

 | 

Collection start time, in milliseconds.

 |
| 

end\_time

 | 

number

 | 

Collection end time, in milliseconds.

 |
| 

foreground\_usage

 | 

Array<number>

 | 

Foreground usage duration per hour, in milliseconds.

 |
| 

background\_usage

 | 

Array<number>

 | 

Background usage duration per hour, in milliseconds.

 |
| 

cpu\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the CPU component per hour, in mAs.

 |
| 

cpu\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the CPU component per hour, in mAs.

 |
| 

gpu\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the GPU component per hour, in mAs.

 |
| 

gpu\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the GPU component per hour, in mAs.

 |
| 

ddr\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the DDR component per hour, in mAs.

 |
| 

ddr\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the DDR component per hour, in mAs.

 |
| 

display\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the display component per hour, in mAs.

 |
| 

display\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the display component per hour, in mAs.

 |
| 

audio\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the audio component per hour, in mAs.

 |
| 

audio\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the audio component per hour, in mAs.

 |
| 

modem\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the modem component per hour, in mAs.

 |
| 

modem\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the modem component per hour, in mAs.

 |
| 

rom\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the ROM component per hour, in mAs.

 |
| 

rom\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the ROM component per hour, in mAs.

 |
| 

wifi\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of the Wi-Fi component per hour, in mAs.

 |
| 

wifi\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of the Wi-Fi component per hour, in mAs.

 |
| 

others\_foreground\_energy

 | 

Array<number>

 | 

Estimated foreground power consumption of other components per hour, in mAs.

 |
| 

others\_background\_energy

 | 

Array<number>

 | 

Estimated background power consumption of other components per hour, in mAs.

 |
