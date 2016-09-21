The second Generation of the Video Coding Engine. Added support for B-Frames in I420 and basic YUV444 support (I-Frames only).

Found in the following devices:

* GPUS: R7 260, R7 260X, R9 290, R9 290X, R9 295X2, [R7 360](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Hardware-VCE2.0#r7-360-2nd-generation-gcn), [R9 390](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Hardware-VCE2.0#r9-390-vce-20), R9 390X, HD 7790, HD 8770, R9 M280X, R9 295X (VCE Version 3.0), R9 M280X, R9 M385, R9 M285X, R9 M470, R9 M470X, FirePro 2nd Generation
* APUS: Steamroller-Kaveri (AX - 7xxx), Steamroller-Godavai (AX 7xxx), Jaguar-Kabini, Jaguar-Temash, Puma-Beema, Puma-Mullins

# Hardware Limits

Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

## R7 360 (2nd Generation GCN)
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        51 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 

Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```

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