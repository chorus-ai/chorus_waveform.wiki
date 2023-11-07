**Work in progress**

Based on CCDEF format, specifically [data format](https://conduitlab.github.io/ccdef/format.html) and [groups](https://conduitlab.github.io/ccdef/groups.html).
## Root Group Structure
We will follow CCDEF for the continuous monitoring data. The root group '/' contains two subgroups, "/Numerics" and "/Waveforms".
* No mapping- signal name standards
* No clinical - in OMOp
* typical root metadata: ***
## Waveform/numeric structure
* contain channels
* Waveforms: periodic signals > 50 Hz
* Numerics: periodic signals < 50 Hz
* typical channelgroup metadata: ***
## Channel Group Structure
* Each channel is either subgroup of WF or Num
* Channels have standard names