AMD has release many cards over the years and that also means that there have been many iterations of the same technology to end up at something better and faster. For quick access, all currently known cards have been listed here.

# GCN / VCE Support

## [VCE 1.0](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE1.0)
The first generation Video Coding Engine which supported YUV 4:2:0 for I & P Frames and Scalable Profiles for SVC Temporal encoding.  
Should be capable of 60 FPS at 1920x1080.

* GPUS: R5 240, R7 240, R7 250, R7 250E, R7 250X, R7 265, R9 270, R9 270X, R9 280, R9 280X, R5 330, R5 340, R7 340, R7 350, R7 370, R7 370X, HD7700, HD7800, HD 7900, HD 8570 to HD 8990, HD 7700M to HD 7970M, HD 8000, RX M2xx, R5 M330 to R9 380, R9 M390, FirePro 1st Generation
* APUS: Piledriver based, Trinity (AX - 5xxx), Richland(Ax 6xxxx)

## [VCE 2.0](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE2.0)
Second generation of the Video Coding Engine which added support for B-Frames in YUV 4:2:0 encoding and YUV 4:4:4 support for I-Frames.  
Should be capable of up to 87 fps at 1920x1080.

* GPUS: R7 260, R7 260X, R9 290, R9 290X, R9 295X2, R7 360, R9 390, R9 390X, HD 7790, HD 8770, R9 M280X, R9 295X (VCE Version 3.0), R9 M280X, R9 M385, R9 M285X, R9 M470, R9 M470X, FirePro 2nd Generation
* APUS: Steamroller-Kaveri (AX - 7xxx), Steamroller-Godavai (AX 7xxx), Jaguar-Kabini, Jaguar-Temash, Puma-Beema, Puma-Mullins

## [VCE 3.0](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE3.0)
This generation added support for 4K encoding at up to 90 FPS (measured) and enabled High-Quality scaling for different input and output sizes. Additionally a sub generation exists, which is used in Pirate Island cards.  
Should be capable of 60 FPS at 4K, 120 FPS at 1440p & 1080p.

* GPUS: R9 285, R9 380, R9 380X, R9 Fury, R9 Nano, R9 Fury X, Radeon Pro Duo, R9 295X (only VCE upgraded), R9 M390X, R9 M395X, R9 M485X, FirePro W7100, FirePro S7100X, FirePro S7150, FirePro S7150 X2, R9 Fury, R9 Fury X, R9 Nano, Pro Duo, FirePro S9300, W7170M
* APUS: None

## [VCE 3.4](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE3.4)
VCE 3.4 adds HDR encoding (Rec. 2020 through 10-bit integer or 16-bit floats) and H.265/HEVC.  
Should be capable of 60 FPS at 4K & 1440p, 120 FPS at 1080p, HEVC 60 FPS at 4K, HEVC 120 FPS at 1440p & 1080p.

* GPUS: RX 460, RX 470, RX 480
* APUS: None

# Sources

1. /u/AMD_Robert talking about limits. - https://www.reddit.com/r/Amd/comments/4y10gr/today_we_released_a_new_version_of_the_amd_media/d6kkje0
2. Log files uploaded by users.
3. Wikipedia - https://en.wikipedia.org/wiki/List_of_AMD_graphics_processing_units
4. Wikipedia - https://en.wikipedia.org/wiki/Video_Coding_Engine