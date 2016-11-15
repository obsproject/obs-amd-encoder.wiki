Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

* GPUS: R7 260, R7 260X, R9 290, R9 290X, R9 295X2, [R7 360](#r7-360), R9 390, R9 390X, HD 7790, HD 8770, R9 M280X, R9 295X (VCE Version 3.0), R9 M280X, R9 M385, R9 M285X, R9 M470, R9 M470X, FirePro 2nd Generation
* APUS: Steamroller-Kaveri (AX - 7xxx), Steamroller-Godavai (AX 7xxx), Jaguar-Kabini, Jaguar-Temash, Puma-Beema, Puma-Mullins

## Framerate Limits
|           |   Speed | Balanced | Quality |
|:---------:|--------:|---------:|--------:|
| 3840x2160 |    -    |     -    |    -    |
| 1920x1080 |  84 FPS |   79 FPS |  68 FPS |
|  1280x720 | 185 FPS |  175 FPS | 152 FPS |
|  720x480  | 446 FPS |  426 FPS | 375 FPS |

# Devices
## R7 360
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance # 
 AVC | Hardware |   100000000 |       16 |         100 |        51 |     Yes |    1 -   16 |       1 |  No |          1 
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1 
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0 
```
```
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```