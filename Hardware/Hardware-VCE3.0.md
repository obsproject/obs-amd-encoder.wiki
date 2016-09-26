The third Generation of the Video Coding Engine, which added High-Quality Scaling. Also includes VCE 3.1 (Pirate Islands GPU family).

Found in the following devices:

* GPUS: [R9 285](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Hardware-VCE3.0#r9-285-3rd-generation-gcn), [R9 380](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Hardware-VCE3.0#r9-380-3rd-generation-gcn), R9 380X, [R9 Fury](https://github.com/Xaymar/OBS-AMD-Advanced-Media-Framework/wiki/Hardware-VCE3.0#r9-fury-3rd-generation-gcn), R9 Nano, R9 Fury X, Radeon Pro Duo, R9 295X (only VCE upgraded), R9 M390X, R9 M395X, R9 M485X, FirePro W7100, FirePro S7100X, FirePro S7150, FirePro S7150 X2, R9 Fury, R9 Fury X, R9 Nano, Pro Duo, FirePro S9300, W7170M
* APUS: None?

# Hardware Limits

Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

## R9 285 (3rd Generation GCN)

```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        52 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 

Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```

## R9 380 (3rd Generation GCN)

```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        52 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 

Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```

## R9 Fury (3rd Generation GCN)
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        52 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```