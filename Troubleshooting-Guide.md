Having issues now, are we? Well, you came to the right page! This page will guide you through the steps needed to be taken seriously by any user of this plugin! Let's get started.

## Step 1: Is your Hardware even supported?
You can't use this with an Nvidia GPU or a Intel CPU alone. You need to have a supported device in your system and have the latest AMD driver installed. If your hardware is in the following page, it is supported: [Hardware Support](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Hardware,-GCN-and-VCE-Limits)

## Step 2: Upgrade your Drivers, upgrade your OBS, upgrade the Plugin!
Many issues can be fixed by simply upgrading to the latest version:

* [Visual Studio 2015 Redistributables](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
* [AMD Driver Updates](https://support.amd.com/en-us/download) ([Solution for non-discrete GPUs](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Frequently-Asked-Questions#q-how-do-i-use-the-latest-amf-runtime-without-upgrading-my-drivers))
* [OBS Studio Download](https://obsproject.com/download#mp)
* [Plugin Updates](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/releases)

And yes, it is okay to install plugin updates over the normal obs install. Just make sure to remove the plugin first before installing a new OBS version or you might end up without the plugin! 

## Step 3: Look through the FAQ
Often people have asked things many times before you, or encountered the same issue. These cases are documented in the FAQ!  
[Read the FAQ](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Frequently-Asked-Questions)

## Step 4: Are you using the Presets or Simple encoder?
If you are using the Encoder called [Advanced], you will not receive support unless it's a crash or a bug. Nobody will hold your hand for that interface - it is for people who need to touch all options after all, so you kinda brought this on yourself.

## Step 5: Look through the Issue Tracker
Someone else might have already encountered the same issue as you and had it answered. That usually ends up in the FAQ but there are some Issues that are too specific for that.  
[View all Issues in the Issue Tracker](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/issues?utf8=%E2%9C%93&q=is%3Aissue)

## Step 6: Verify your configuration!
A lot of issues stem from incorrect configurations, so make sure that it doesn't break the guidelines shown on the [Configuration](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Configuration) page.

## Finally: Report an Issue
So you actually made it down here, either by skipping all of the above (like many people before you) or by actually having an issue that isn't yet fixed by one of the above. And here I thought I could get away with less work.  
Ah well, here is what I'll need from you:

* Full System Specifications (Motherboard, CPU, GPU, RAM, HDD, etc.) (You can generate this with the free [Speccy](https://www.piriform.com/speccy) tool)
* Currently Installed OBS Version
* Currently Installed Plugin Version
* Currently installed AMD Driver (if beta/preview version, include full download name)
* Log Files for each Video included in the Issue with Debug Tracing active
* Full Description of the Issue

If you do include Videos, make sure it is the raw file uploaded to [MediaFire](http://mediafire.com), [Mega](http://mega.co.nz) or another free hoster. YouTube, Twitch, HitBox and similar VoDs are usually recompressed and remuxed, so they do not reflect the original output by the plugin.

Once you have all of that, [click this link](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/issues/new) and start writing your Description, include links to the log and recording and don't forget your full system specifications.