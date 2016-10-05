Ever wondered if the question you bugged someone with has already been answered? Wonder no longer! This page is the page for answer that have been asked over and over again!

### Q: Do I need to install this plugin?
If you are on a version before OBS 0.16.0, yes. If you are on a version after OBS 0.16.0, you only need to do that if you wish to receive the latest fixes. They will always be included eventually in a OBS Studio update or Hotfix.

### Q: How do I use this plugin?
The Plugin is available in both *Output Modes*. Simple calls it 'Hardware (AMD)' while Advanced has two additional selections for you: 'H264 Encoder (AMD Advanced Media Framework)' for those wanting to just get going and 'H264 Encoder \[Advanced\] (AMD Advanced Media Framework)' for those who can't keep their fingers off every option available. Generally it is recommended to start with Simple Output Mode, but if that doesn't work for you use the Encoder called 'H264 Encoder (AMD Advanced Media Framework)'.

### Q: I'm using Advanced Output Mode, which one do I select?
That depends on if you want support or full control:

* 'H264 Encoder (AMD Advanced Media Framework)' will get you support but is limited in control since it is aimed at people who just want to get started with hardware encoding.
* 'H264 Encoder \[Advanced\] (AMD Advanced Media Framework)' will not get you support but offers a much larger customization - some of those might actually hurt your GPU if you aren't careful. Don't say I didn't warn you.

### Q: There are too many options!
If there are too many options for you, you probably checked "Show Advanced Options" and/or "Show Expert Options". These options are not meant to be touched unless you know what you're doing - and let's be honest here, 99% of you don't.

### Q: My colors look dark or weird!
You might have set 'YUV Color Range' to 'Full' or 'YUV Color Space' to something the plugin does not expect, normally this should be automatically overridden by the encoder. VCE requires the 'Partial' color range and the color space depends on the resolution: 1280x720 and below require '601' while resolutions larger than that require '709' color space.

### Q: How do I make it look like x264?
Simple, you don't. It is not possible to get identical results, but you will get good results by increasing the target bitrate by 500kbit/s over what you would use for x264.

### Q: My video is blocky!
If you are using the Advanced Output Mode, you may need to lower the Minimum QP and lower the Maximum QP. These two parameters are used to define how compressed a block can be at maximum - which is what occasionally can cause blockyness.

### Q: I'm getting low framerate or frame drops!
This is usually caused by the encoder not keeping up, but there is no go-to solution. You will have to try one or more of the following:

* Change 'Memory Type' (Expert) to 'Host'.
* Change 'Compute Type' (Expert) to 'Disabled'.
* Change 'Surface Format' (Expert) to 'NV12' and also do this in OBSs Advanced Settings.
* Disable B-Picture Reference.
* Reduce Resolution and Framerate (you might be hitting the limits of your motherboard).
* Lower the Quality Preset to 'Balanced' or 'Speed' (warning, massive quality difference).

### Q: How do I use the latest AMF Runtime without upgrading my Drivers?
AKA: I don't have a GPU/APU supported by the latest driver!

Fear not, a solution exists:

1. Download the [latest Driver Package](https://support.amd.com/en-us/download)
2. Extract it using an \Archive Manager like WinRar or 7-Zip
3. The files you need are called amfrt32.dll and amfrt64.dll, you will find them in the extracted directory under /Packages/Drivers/Display/WT6A_INF/B307117. (The final directory may vary, 'B307117' is the one for 16.9.2)
4. Copy amfrt32.dll to \<obs-studio installation folder\>/bin/32bit/.
5. Copy amfrt64.dll to \<obs-studio installation folder\>/bin/64bit/.
6. Start OBS Studio and verify that it worked, the log should have something like "\[AMF Encoder\] \<Plugin::AMD::AMF::AMF\> Runtime is on Version 1.3.0.5" at the top.

Note that if you want to receive future updates through the driver themselves, you'll have to undo this.

### Q: My recorded file only works up until 20:50!
This Issue has been fixed completely in 1.3.2.3, please follow the Troubleshooting Guide properly.

### Q: Why does Constant Bitrate not work?
Some Cards experience this problem on Driver versions before 16.9.2. Please upgrade your drivers or follow the guide on how to use a newer AMF runtime on an older driver.

### Q: My recording or stream is made of green blocks!
Check 'Show Expert Parameters' and set 'CABAC' (exact name may vary) to 'Default'. RTMP/FLV does not support CABAC-type compression.

### Q: How do I enable the \[Advanced\] Interface?
Starting with 1.3.2.4, the plugin hides the \[Advanced\] interface by default to avoid situations in which the user is ~~too stupid to read the FAQ~~ incorrectly using the more complex interface over the simpler one.  
In order to enable it, you must create a file called 'enable-advanced-encoder.vce' inside the %appdata%\obs-studio directory (and make sure that [this](http://cdn.xaymar.com/private/2016/10/explorer_2016-10-05_02-45-35.png) is unchecked).

# This didn't help!
Then continue on with [the Troubleshooting guide](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Troubleshooting)!