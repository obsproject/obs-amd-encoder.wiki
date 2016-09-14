# What is this?
This is a plugin for OBS Studio that enables almost fully native hardware encoding instead of passing things off to Media Foundation Transform which is known to have issues with some certain settings. The plugin is based on the new AMF SDK and thus will work with any future driver releases.

# Installing and Prerequisites

You need the following to be installed before being able to use this:

* [Visual Studio 2015 Redistributables](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
* [Latest AMD Driver](http://support.amd.com/en-us/download)

The Installer should be capable of finding your OBS Studio directory, in the event that it doesn't you need to install this plugin to the root of your OBS Studio installation (Ex: *C:\Program Files (x86)\obs-studio*).

# Troubleshooting

If you're having issues, the first step is to check the log file. If it doesn't show any obvious error messages, try one of the following frequently asked questions.

## Frequently Asked Questions

### Q: I can't find the Encoder!
You need to select "Advanced" as the Output Mode for it to show up. If it still doesn't show up, see the Installation part of this wiki.

### Q: There are two encoders called the same, what do I do?!
Select the one that is called "H264 Encoder (AMD Advanced Media Framework)".

### Q: My Video is blocky or has a low framerate!
The first step is to increase the bitrate or lower the QP values. Additionally make sure that you enter the values in the correct format, advanced interface needs bits/s while simple interface needs kbit/s. Occasionally increasing the GOP Size can help with this.

### Q: My colors look dark or weird!
The encoder expects a certain input for the video, namely that Color Range is set to Partial and that Color Space is 601 for resolutions at or below 1280x720 and 709 for resolutions above that. This should normally be done automatically, but for some reason OBS currently doesn't accept the override.

## Reporting Issues
Before reporting an Issue, please [read this first](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Reporting-Issues). You will not get help unless you include all necessary information listed on that page.

# Contributing
If you wish to contribute to the code, see the main README.md file and the one under #ThirdParty.