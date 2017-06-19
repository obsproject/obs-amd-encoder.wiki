This plugin for [Open Broadcaster Software Studio](https://obsproject.com/) integrates the AMD encoder (Video Coding Engine) seamlessly and has been included in the software since version 0.16.2, replacing the old Media Foundation based one.

It is based on [AMDs Advanced Media Framework](https://github.com/GPUOpen-LibrariesAndSDKs/AMF) which gives us extremely fast access to the Hardware encoder. Due to this the plugin is easily capable of encoding at 3840x2160 (4K) with 90 FPS or more<sup>1</sup>.

## Requirements & Prerequisites
In order to use the Encoder the following must be present and installed:

* A supported [AMD Graphics Processing Unit or Accelerated Processing Unit](Hardware-Support).
* The latest [AMD Driver](https://support.amd.com/en-us/download), including optional drivers. (Currently: 17.6.1)
* [Open Broadcaster Software Studio](https://obsproject.com/) (**not Classic**).
* The [Visual Studio 2015 Redistributables](https://www.microsoft.com/en-us/download/details.aspx?id=48145).

# Guides


## [Frequently Asked Questions (FAQ)](Frequently-Asked-Questions)
There are a lot of questions that are repeated to no end and this is where they are gathered so that we can just point the user there. If your question is really simple, you will very likely find it in here.

## [Troubleshooting](Guide%3A-Troubleshooting)
If you are having issues with the encoder or OBS Studio while using the encoder, this is your first stop. It will tell you *exactly* what you need to do in order to get the basics out of the way. If you read it through to the end and actually follow the steps, the Frequently Asked Questions, and the instructions on how to submit an Issue you will significantly reduce the time it takes for us to help you.

#### Footnotes

<sup>1</sup> Encoding at 3840x2160 90 FPS requires Hardware capable of both encoding and handling the data stream. It was tested on an ASUS Strix OC 2 CuCore R9 285 combined with an FX-6350 overclocked to 5.4 Ghz.