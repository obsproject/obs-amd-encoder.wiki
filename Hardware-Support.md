The plugin requires that your AMD GPU or APU has support for the Video Coding Engine (at least Version 1.0) in addition to always requiring the latest (not the recommended) driver. For convenience all supported GPUs and APUs are listed here.

# [Video Coding Engine 1.0](Hardware-VCE1.0)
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

# [Video Coding Engine 2.0](Hardware-VCE2.0)
The second version of the Video Coding Engine added B-Frames support and nothing else. It is identical in speed to most cards of the first version.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| HD 7790 | HD 8770 | R7 260 | [R7 260X](Hardware-VCE2.0#r7-260x) |
| [R9 290](Hardware-VCE2.0#r9-290) | [R9 290X](Hardware-VCE2.0#r9-290x) | R9 295X2 | R7 360 |
| R9 360 | [R9 390](Hardware-VCE2.0#r9-390) | R9 390X | R9 M385 |
| R9 M385X | R7 455 |  |  |

Accelerated Processing Units supported: Steamroller-Kaveri, Steamroller-Godavai, Jaguar-Kabini, Jaguar-Temash, Puma-Beema, Puma-Mullins

# [Video Coding Engine 3.0](Hardware-VCE3.0)
The first version that supported up to 4096x2160 encoding at reasonable speed and offered all the features of version 2.0 and 1.0. 

| Dedicated Cards |  |  |  |
|---|---|---|---|
| [R9 285](Hardware-VCE3.0#r9-285) | [R9 380](Hardware-VCE3.0#r9-380) | R9 380X | R9 M395X |

## Video Coding Engine 3.1
An iteration of the 3.0 version which has identical features, but lower maximum throughput. It is unknown why AMD chose to do this, however it was most likely to reduce the cost of the GPU.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| R9 Fury | [R9 Fury X](Hardware-VCE3.0#r9-fury-x) | [R9 Nano](Hardware-VCE3.0#r9-nano) | Pro Duo |

Accelerated Processing Units supported: Carrizo, Bristol Ridge, Toronto

# [Video Coding Engine 3.4](Hardware-VCE3.4)
Version 3.4 added support for H265/HEVC encoding at the cost of reduced throughput in H264/AVC and H264/SVC encoding and also losing the ability to encode B-Frames.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| [RX 460](Hardware-VCE3.4#rx-460) | [RX 470](Hardware-VCE3.4#rx-470) | [RX 480](Hardware-VCE3.4#rx-480) |  |

# Video Coding Engine 4.0
This version is supposedly used in the upcoming Vega graphics cards, not much is known about them. Supposedly the first generation to support "Radeon Virtualized Encoding" (in Radeon Pro cards apparently) and massively faster. All this is unconfirmed as the cards have not been released yet.

| Dedicated Cards |  |  |  |
|---|---|---|---|
| RX Vega |  |  |  |

# Other Information
If you have a GPU or APU with VCE support and it is not yet listed here or there are no limits for it known, you can [run the test yourself](https://github.com/Xaymar/obs-studio_amf-encoder-plugin/releases/download/1.9.9.6/AMFSpeedTest.zip)! Once you have run the test, create an issue and it will be added to the wiki.

# Sources
- [/u/AMD_Robert talking about limits](https://www.reddit.com/r/Amd/comments/4y10gr/today_we_released_a_new_version_of_the_amd_media/d6kkje0)
- Wikipedia - https://en.wikipedia.org/wiki/List_of_AMD_graphics_processing_units
- Wikipedia - https://en.wikipedia.org/wiki/Video_Coding_Engine
- Wikipedia - https://en.wikipedia.org/wiki/Graphics_Core_Next
- Wikipedia - https://en.wikipedia.org/wiki/AMD_Radeon_400_series
- Wikipedia - https://en.wikipedia.org/wiki/AMD_Radeon_300_series
- Wikipedia - https://en.wikipedia.org/wiki/AMD_Radeon_200_series
- Wikipedia - https://en.wikipedia.org/wiki/Radeon_HD_8000_Series
- Wikipedia - https://en.wikipedia.org/wiki/Radeon_HD_7000_Series
- Github Issues