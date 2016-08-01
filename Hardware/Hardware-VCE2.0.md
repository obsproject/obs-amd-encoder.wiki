The second Generation of the Video Coding Engine. Added support for B-Frames in I420 and basic YUV444 support (I-Frames only).

Found in the following devices:

* GPUS: R7 260, R7 260X, R9 290, R9 290X, R9 295X2, R7 360, [R9 390](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE2.0#r9-390-vce-20), R9 390X, HD 7790, HD 8770, R9 M280X, R9 295X (VCE Version 3.0), R9 M280X, R9 M385, R9 M285X, R9 M470, R9 M470X, FirePro 2nd Generation
* APUS: Steamroller-Kaveri (AX - 7xxx), Steamroller-Godavai (AX 7xxx), Jaguar-Kabini, Jaguar-Temash, Puma-Beema, Puma-Mullins

# Hardware Limits

Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

## R9 390 (2nd Generation GCN)

### AVC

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