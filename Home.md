# What is this?
This is a plugin for OBS Studio that enables almost fully native hardware encoding instead of passing things off to Media Foundation Transform which is known to have issues with some certain settings. The plugin is based on the new AMF SDK and thus will work with any future driver releases.

# Installing and Prerequisites

You need the following to be installed before being able to use this:

* [Visual Studio 2015 Redistributables](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
* [Latest AMD Driver](http://support.amd.com/en-us/download)
* [OBS Studio Download](https://obsproject.com/download#mp)

The Installer should be capable of finding your OBS Studio directory, in the event that it doesn't you need to install this plugin to the root of your OBS Studio installation (Ex: *C:\Program Files (x86)\obs-studio*).

# [Troubleshooting](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Troubleshooting-Guide)

The first step to a solution is to follow all the steps outlined in the [Troubleshooting Guide](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Troubleshooting-Guide). It was written for the exact purpose of reducing support tickets in cases where the answer is already known.

# Contributing
If you wish to contribute to the code, see the main README.md file and the one under #ThirdParty.