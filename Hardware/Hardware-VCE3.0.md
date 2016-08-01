The third Generation of the Video Coding Engine. Added High-Quality Scaling and h265/HEVC (waiting for SDK update) support.

Found in the following devices:

* GPUS: [R9 285](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE3.0#r9-285-vce-30), R9 380, R9 380X, R9 Fury, R9 Nano, R9 Fury X, Radeon Pro Duo, R9 295X (only VCE upgraded), R9 M390X, R9 M395X, R9 M485X, FirePro W7100, FirePro S7100X, FirePro S7150, FirePro S7150 X2, R9 Fury, R9 Fury X, R9 Nano, Pro Duo, FirePro S9300, W7170M
* APUS: None?

# Hardware Limits

Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

## R9 285 (3rd Generation GCN)

### AVC

* Hardware Accelerated
* Maximum Bitrate: 1000000000 bits (1000000 kbit, 1000 mbit, 1gbit)
* Maximum Stream Count: 16

#### Input:

* Width Range: 64 to 4096
* Height Range: 64 to 2160
* Supports Interlaced: No
* Vertical Buffer Alignement: 32
* Surface Formats: NV12 (Native), YUV420P, YV12, BRGA, RGBA, ARGB
* Memory Types: DirectX11 (Native), OpenCL, OpenGL, Host

#### Output:

* Width Range: 64 to 4096
* Height Range: 64 to 4096
* Supports Interlaced: No
* Vertical Buffer Alignement: 32
* Surface Formats: NV12 (Native)
* Memory Types: DirectX11 (Native), OpenCL, OpenGL, Host

### SVC (Scalable Profiles)

* Hardware Accelerated
* Maximum Bitrate: 1000000000 bits (1000000 kbit, 1000 mbit, 1gbit)
* Maximum Stream Count: 16

#### Input:

* Width Range: 64 to 1920
* Height Range: 64 to 1920
* Supports Interlaced: No
* Vertical Buffer Alignement: 32
* Surface Formats: NV12 (Native), YUV420P, YV12, BRGA, RGBA, ARGB
* Memory Types: DirectX11 (Native), OpenCL, OpenGL, Host

#### Output:

* Width Range: 64 to 1920
* Height Range: 64 to 1920
* Supports Interlaced: No
* Vertical Buffer Alignement: 32
* Surface Formats: NV12 (Native)
* Memory Types: DirectX11 (Native), OpenCL, OpenGL, Host