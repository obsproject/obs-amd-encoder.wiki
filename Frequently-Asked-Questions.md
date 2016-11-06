Ever wondered if the question you bugged someone with has already been answered? Wonder no longer! This page is the page for questions that have been asked over and over again!

## Index

* [Do I need to install this plugin?](#q-do-i-need-to-install-this-plugin)
* [How do I use this plugin?](#q-how-do-i-use-this-plugin)
* [I'm using Advanced Output Mode, which one do I select?](#q-im-using-advanced-output-mode-which-one-do-i-select)
* [There are too many options!](#q-there-are-too-many-options)
* [My colors look dark or weird!](#q-my-colors-look-dark-or-weird)
* [How do I make it look like x264?](#q-how-do-i-make-it-look-like-x264)
* [My video is blocky!](#q-my-video-is-blocky)
* [I'm getting low framerate or frame drops!](#q-im-getting-low-framerate-or-frame-drops)
* [How do I use the latest AMF Runtime without upgrading my Drivers?](#q-how-do-i-use-the-latest-amf-runtime-without-upgrading-my-drivers)<br>[I don't have a discrete GPU, how do I use this?](#q-how-do-i-use-the-latest-amf-runtime-without-upgrading-my-drivers)
* [My recorded file only works up until 20:50!](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Frequently-Asked-Questions#q-my-recorded-file-only-works-up-until-2050)
* [Why does Constant Bitrate not work?](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Frequently-Asked-Questions#q-why-does-constant-bitrate-not-work)
* [My recording or stream is made of green blocks!](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Frequently-Asked-Questions#q-my-recording-or-stream-is-made-of-green-blocks)
* [Explain the options to me!](https://github.com/Xaymar/obs-studio_amf-encoder-plugin/wiki/Frequently-Asked-Questions#q-what-do-all-the-options-do)
* [OpenCL doesn't work!](https://github.com/Xaymar/obs-studio_amf-encoder-plugin/wiki/Frequently-Asked-Questions#q-opencl-does-not-work)

# Questions & Answers

* [Q&A for Basic Stuff]()
* [Q&A for Problems & Solutions]()
* [Q&A for Other Stuff]()

## Basics
* [Why does this plugin exist?]()
* [What does this allow me to do?]()
* [Do I need to manually install this plugin?]()
* [Is this free? Can I use this in commercial environments?]()
* [I have the plugin, how do I use it now?]()
* [Is this free? Can I use this in commercial environments?]()
* [Is this free? Can I use this in commercial environments?]()

### Q: Why does this plugin exist?
This plugin exists because the default Media Foundation implementation had massively varying results, often underperforming on systems or outright refusing to work.

### Q: What does this allow me to do?
It allows you to use the dedicated hardware inside AMD APUs and GPUs for encoding your H.264 (AVC/SVC) and H.265 (HEVC) streams with next to no impact on the system.

### Q: Do I need to manually install this plugin?
Definitely not, OBS Studio 0.16.* and up always contain a plugin version fairly recent. There are times when the plugin version here is newer than the one in OBS, but usually things should work. If they don't, then yes you need to manually install this plugin.

### Q: Is this free? Can I use this in commercial environments?
Yes, it is completely free as it is licensed under the [X11/MIT License](https://github.com/Xaymar/obs-studio_amf-encoder-plugin/blob/master/LICENSE). You are free to modify and redistribute the software to others including commercial partners.  
If you use this plugin for anything commercial, [send me a message](mailto://info@xaymar.com). I really want to see what you're using it for.

### Q: I have the plugin, how do I use it now?
It's integrated with both Output Modes in OBS Studio. In simple mode select 'Hardware (AMD)', in advanced mode select 'H264 Encoder (AMD Advanced Media Framework)'. After you have done that, setting it up should be rather quick and easy.

### Q: There's too many options, what do they all do?
Good that you asked, since starting with 1.4 you can now hover over the option itself to learn more about it in a tooltip. On versions before 1.4, this [wiki page](https://github.com/Xaymar/obs-studio_amf-encoder-plugin/wiki/Configuration) might be of help.

## Problems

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

### Q: What do all the Options do?
You can find an explanation about all currently known options [here](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Configuration) or by reading the tooltip that appears by hovering over the option in the settings for a second.

### Q: OpenCL does not work!
OpenCL relies on your systems opencl.dll, which can exist multiple times if you have a multi-GPU system (example: Intel CPU with dedicated AMD GPU).  
**Solution:** Uninstall any other GPU-Driver installed in your system so that only the critical ones remain. Ideally you will only have AMD GPU-Drivers installed.

# This didn't help!
Then continue on with [the Troubleshooting guide](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Troubleshooting)!