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

# Hardware Support
Not all AMD cards have the Video Coding Engine and not all cards have the same one. 

## [Video Coding Engine 1.0](Hardware-VCE1.0)
The first version of the Video Coding Engine that has been released to the public. It supports H264 Advanced Video Coding and Scalable Video Coding encoding, the YUV 4:2:0 (I420, NV12) color format and has I- and P-Frames.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| [HD 7730](Hardware-VCE1.0#hd-7730) | [HD 7750](Hardware-VCE1.0#hd-7750) | HD 7770 | HD 7850 |
| [HD 7870](Hardware-VCE1.0#hd-7870) | HD 7870 XT | [HD 7950](Hardware-VCE1.0#hd-7950) | HD 7950 Boost |
| HD 7970 | [HD 7970 Ghz Edition](Hardware-VCE1.0#hd-7970-ghz-edition) | HD 7990 | HD 8570 |
| HD 8670 | HD 8730 | HD 8760 | HD 8870 |
| HD 8950 | HD 8970 | HD 8990 | R5 240 |
| R7 240 | R7 250 | R7 250E | R7 250X |
| R7 265 | R9 270 | [R9 270X](Hardware-VCE1.0#r9-270x) | R9 280 |
| R9 280X | R5 330 | R5 340 | R7 340 |
| R7 350 | R7 370 | R9 370 | R9 370X |
| R5 M330 | R5 M335 | R7 M360 | R9 M365X |
| R9 M370X | R9 M375 | R9 M375X | R9 M380 |
| R9 M390 | R9 M390X | R9 M395 | R5 430 |
| R5 435 | R7 430 | R7 435 | R7 450 |

Accelerated Processing Units supported: Piledriver, Trinity, Richland

## [Video Coding Engine 2.0](Hardware-VCE2.0)
The second version of the Video Coding Engine added B-Frames support and nothing else. It is identical in speed to most cards of the first version.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| HD 7790 | HD 8770 | R7 260 | [R7 260X](Hardware-VCE2.0#r7-260x) |
| [R9 290](Hardware-VCE2.0#r9-290) | [R9 290X](Hardware-VCE2.0#r9-290x) | R9 295X2 | R7 360 |
| R9 360 | [R9 390](Hardware-VCE2.0#r9-390) | R9 390X | R9 M385 |
| R9 M385X | R7 455 |  |  |

Accelerated Processing Units supported: Steamroller-Kaveri, Steamroller-Godavai, Jaguar-Kabini, Jaguar-Temash, Puma-Beema, Puma-Mullins

## [Video Coding Engine 3.0](Hardware-VCE3.0)
The first version that supported up to 4096x2160 encoding at reasonable speed and offered all the features of version 2.0 and 1.0. 

| Dedicated Cards |  |  |  |
|---|---|---|---|
| [R9 285](Hardware-VCE3.0#r9-285) | [R9 380](Hardware-VCE3.0#r9-380) | R9 380X | R9 M395X |

## [Video Coding Engine 3.1](Hardware-VCE3.1)
An iteration of the 3.0 version which has identical features, but lower maximum throughput. It is unknown why AMD chose to do this, however it was most likely to reduce the cost of the GPU.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| R9 Fury | [R9 Fury X](Hardware-VCE3.0#r9-fury-x) | [R9 Nano](Hardware-VCE3.0#r9-nano) | Pro Duo |

## [Video Coding Engine 3.4](Hardware-VCE3.4)
Version 3.4 added support for H265/HEVC encoding at the cost of reduced throughput in H264/AVC and H264/SVC encoding and also losing the ability to encode B-Frames.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| [RX 460](Hardware-VCE3.4#rx-460) | [RX 470](Hardware-VCE3.4#rx-470) | [RX 480](Hardware-VCE3.4#rx-480) |  |

## [Video Coding Engine 4.0](Hardware-VCE4.0)
This version is supposedly used in the upcoming Vega graphics cards, not much is known about them. Supposedly the first generation to support "Radeon Virtualized Encoding" (in Radeon Pro cards apparently) and massively faster. All this is unconfirmed as the cards have not been released yet.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| RX Vega | RX Vega FE |  |  |

### Other Information
If you have a GPU or APU with VCE support and it is not yet listed here or there are no limits for it known, you can [run the test yourself](https://github.com/Xaymar/obs-studio_amf-encoder-plugin/releases/download/1.9.9.6/AMFSpeedTest.zip)! Once you have run the test, create an issue and it will be added to the wiki.

#### Footnotes

<sup>1</sup> Encoding at 3840x2160 90 FPS requires Hardware capable of both encoding and handling the data stream. It was tested on an ASUS Strix OC 2 CuCore R9 285 combined with an FX-6350 overclocked to 5.4 Ghz.