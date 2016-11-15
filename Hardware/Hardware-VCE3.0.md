Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

* GPUS: [R9 285](#r9-285), [R9 380](#r9-380), R9 380X, [R9 Fury](#r9-fury), R9 Nano, R9 Fury X, Radeon Pro Duo, R9 295X, R9 M390X, R9 M395X, R9 M485X, FirePro W7100, FirePro S7100X, FirePro S7150, FirePro S7150 X2, R9 Fury, R9 Fury X, R9 Nano, Pro Duo, FirePro S9300, W7170M
* APUS: None

## Framerate Limits
|           |   Speed | Balanced | Quality |
|:---------:|--------:|---------:|--------:|
| 3840x2160 |  46 FPS |   35 FPS |  27 FPS |
| 1920x1080 | 159 FPS |  130 FPS |  95 FPS |
|  1280x720 | 327 FPS |  268 FPS | 199 FPS |
|  720x480  | 621 FPS |  572 FPS | 450 FPS |

(Test above was done with PCI-E2.0 x4 mode, better results can be expected on PCI-E2.0 x16 mode)

# Devices
## R9 285
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        52 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 
```
```
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```

## R9 380
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        52 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 
```
```
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```

## R9 Fury
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        52 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 
```
```
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```